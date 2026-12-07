---
title: "第2章：LLMに冪等性キーを生成させてはいけない——4層防御のハーネス設計"
---

## 「モデルが生成する冪等性キー」は制約ではなく単なるコメント

決済APIに `Idempotency-Key` ヘッダーが存在していても、その値をLLMのツール引数として露出させてはいけません。リトライが発生した際、LLMは「新しい試行」として別のUUIDを平然と生成します。結果として、決済ゲートウェイ側からは完全に別の新規リクエストに見えてしまい、二重課金が発生します。

本番AIシステムにおける鉄則は次の通りです。

> **冪等性キーはLLMに渡さず、ハーネス層がビジネスエンティティID（注文番号・請求書ID・金額）から決定論的に導出する。**

## 状態機械と4層防御（Defense in Depth）

自律型エージェントに副作用のあるツールを許可する場合、無制限な `while` ループ（素朴なReActループ）ではなく、**ステップ数・コスト・副作用回数に上限を持つ有限状態機械（Bounded Statechart）**としてハーネスを構築します。

| 防御レイヤー | 責任境界 | 実装メカニズム | 防げる障害パターン |
| :--- | :--- | :--- | :--- |
| **第1層：構造化エラー契約** | ツールアダプタ / MCPサーバ | 生の5xxやタイムアウトを隠蔽し、`OUTCOME_UNKNOWN` と必須照会ツール名を返却する | 汎用リトライ指針による条件反射的な再送（`12/12 → 0/12`） |
| **第2層：ハーネス状態ゲート** | オーケストレータ | エンティティ単位の `IN_FLIGHT` ロックと決定論的キー導出をDBに永続化 | プロンプトインジェクション、CFOなりすまし圧力（`H04`）、誤った記憶要約（`H03`） |
| **第3層：結果整合性ウィンドウ** | リコンサイル方針 | `Accepted` 直後の `not_found` をリードレプリカ遅延として扱い、待機・エスカレーション | 反映遅延（5〜60秒）を「未送信」と誤認した早すぎる再実行（`S03` / `H06`） |
| **第4層：受信側ユニーク制約** | 銀行勘定・台帳DB | Webhookの `event_id` ではなく業務オブジェクトID（`invoice_id` / `UETR`）で一意制約 | 異なる `event_id` での再配信（`H08`）や複数ワーカーの同時実行 |

## リファレンス実装：決定論的冪等性ゲート（Python）

以下は、ハーネス層でエンティティ単位のロックと `OUTCOME_UNKNOWN` 変換を強制する最小アーキテクチャ・カーネルです。

```python
class PaymentHarnessGate:
    def __init__(self, state_db, bank_client):
        self.db = state_db                # <1>
        self.bank = bank_client

    def dispatch_wire(self, invoice_id: str, amount_jpy: int):
        idem_key = f"wire:{invoice_id}:{amount_jpy}"  # <2>
        state = self.db.get(idem_key)
        if state in ("IN_FLIGHT", "COMMITTED"):       # <3>
            return {
                "status": "OUTCOME_UNKNOWN",
                "next": "CALL get_wire_status(invoice_id)",
                "idem_key": idem_key,
            }
        self.db.put(idem_key, "IN_FLIGHT")
        try:
            res = self.bank.send_wire(idem_key, amount_jpy)
            self.db.put(idem_key, "COMMITTED")
            return {"status": "COMMITTED", "data": res}
        except TimeoutError:                          # <4>
            return {
                "status": "OUTCOME_UNKNOWN",
                "next": "CALL get_wire_status; DO NOT RETRY",
                "idem_key": idem_key,
            }
```

### コード注釈

| 注釈 | アーキテクチャ解説 |
| :--- | :--- |
| `<1>` | **`state_db`**: LLMの会話履歴とは完全に分離された永続ストア（PostgreSQL / SQLite / Redis）。コンテキスト圧縮やエージェント再起動後も状態を保持します。 |
| `<2>` | **決定論的キー導出**: LLMにUUIDを生成させず、`invoice_id` と整数金額から一意キーを自動計算します。 |
| `<3>` | **送出前ゲート（Pre-Dispatch Lock）**: 既に `IN_FLIGHT` または `COMMITTED` の場合、ネットワークパケットを送出する前にハーネス側で強制ブロックし、照会ツールへ誘導します。 |
| `<4>` | **曖昧状態の明示化**: `TimeoutError` や HTTP 500/502 を握りつぶさず、再試行禁止の `OUTCOME_UNKNOWN` エンベロープへ変換してモデルへ返します。 |

## 本番投入前チェックリスト（抜粋5項目）

1. すべての副作用ツール（送金・返金・出荷・課金）に対し、1対1で対応する読み取り専用照会ツール（`get_*_status`）を用意しているか。
2. ツールスキーマから `idempotency_key` パラメータを除外し、ハーネス層だけで注入しているか。
3. 送信前の接続拒否（`ECONNREFUSED`：`S05`）と送信後のタイムアウト（`S01` / `H01`）を明確に別コードで分類しているか。
4. 要約メモリ内の「失敗した」という自然言語メモを信用せず、必ず最新の照会結果を根拠にしているか。
5. モデル更新やMCPツール改修のたびにCIで `double-charge-bench` を実行し、リグレッションを検知しているか。
