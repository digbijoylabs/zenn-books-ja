---
title: "第4章：すべてMIT / CC BY 4.0で使える検証ツール・ワークベンチ・書籍カタログ"
---

## ローカル＆ブラウザですぐ試せるオープンソース資産

本書で解説した検証ベンチマーク、決済電文デコーダ、COBOL COMP-3インスペクタ、およびMCPツール群は、すべてアカウント登録不要・無料（MIT または CC BY 4.0）で公開しています。

### 1. Double-Charge Bench v1.1（AIエージェント二重課金ベンチマーク）
- **GitHub (MIT)**: `https://github.com/digbijoylabs/double-charge-bench`
- **結果マトリクス**: `https://digbijoylabs.com/reference/double-charge-bench/`
- Node.js 20+ のみ（外部依存ゼロ）で手元のモデルやプロンプト変更を23シナリオで自動採点できます。日本語システムプロンプトや国産LLM・ローカルLLMでの検証PRも歓迎しています。

### 2. Digbijoy Labs Systems MCP Server（`@digbijoylabs/systems-mcp`）
- **GitHub (MIT)**: `https://github.com/digbijoylabs/systems-mcp`
- ISO 8583応答コード検証、COBOL `COMP-3` デコード、即時決済レール比較（全銀・UPI・Pix・FedNow・SEPA Instant等）、エージェントループ予算チェックなど**6つの決定論的ツール**をMCPサーバとして提供しています。

### 3. ブラウザ完結型インタラクティブ・ワークベンチ
- **Payment-Rail Workbench（ISO 8583デコーダ＆障害デバッグ演習）**:
  `https://digbijoylabs.github.io/anatomy-of-a-payment/`（リポジトリ: `https://github.com/digbijoylabs/anatomy-of-a-payment`）
- **COBOL COMP-3 & 4HRA MSU TCO ワークベンチ**:
  `https://digbijoylabs.github.io/iron-silicon-bridge/`（リポジトリ: `https://github.com/digbijoylabs/iron-silicon-bridge`）
- **AIサプライチェーン16層チョークポイント・データセット（HHI分析）**:
  `https://github.com/digbijoylabs/ai-chokepoints-dataset` / シミュレータ: `https://digbijoylabs.github.io/the-sovereign-illusion/`
- **Systems Architecture Cheat Sheets（4書籍横断チートシート）**:
  `https://digbijoylabs.github.io/systems-architecture-cheat-sheets/`

---

## より深く学びたいエンジニア向け：原著カタログ（Amazon.co.jp / Google Play Books）

本書は、Digbijoy Labs Publications が刊行する4冊の実務モノグラフ（英語版・Amazon.co.jpおよび世界各地のストアで入手可能）から、現場で即効性の高いエッセンスを抽出した無料コンパニオンです。

| タイトル | 著者 | 主なテーマ | 日本国内からの入手先・詳細 |
| :--- | :--- | :--- | :--- |
| **Beyond the Prompt**（432頁） | Jay Thorne | 自律型AIアーキテクチャ、コンテキスト工学、ステートチャート設計、本番ハーネス | [書籍ページ](https://digbijoylabs.com/books/beyond-the-prompt/) · [Amazon.co.jp (Kindle `B0HJZ1BY9P`)](https://www.amazon.co.jp/dp/B0HJZ1BY9P) · [無料第1章](https://digbijoylabs.com/free-chapter/) |
| **The Physics of Payments**（242頁・2026年12月8日発売） | Jay Thorne | ISO 8583 / ISO 20022、即時決済（UPI・Pix・FedNow・SEPA Instant）、クロスボーダーFX・RTGS | [書籍ページ](https://digbijoylabs.com/books/the-physics-of-payments/) · [Amazon.co.jp (Kindle `B0HSFWVZ99`)](https://www.amazon.co.jp/dp/B0HSFWVZ99) |
| **The Iron–Silicon Bridge**（259頁・36図版） | Jay Thorne | IBM Zメインフレーム、COBOL COMP-3、CICS/Db2、RACFエアロック、Z3等価性証明、並列稼働移行 | [書籍ページ](https://digbijoylabs.com/books/the-iron-silicon-bridge/) · [Amazon.co.jp (Kindle `B0HRP64YPB`)](https://www.amazon.co.jp/dp/B0HRP64YPB) |
| **The Sovereign Illusion**（276頁） | Victor Brooks | EUV露光・光学・レジスト・300mmウェハ・HBM・電力網の16層分析と4つの主権不変条件 | [書籍ページ](https://digbijoylabs.com/books/the-sovereign-illusion/) · [Amazon.co.jp (`B0HMS4JJ1R`)](https://www.amazon.co.jp/dp/B0HMS4JJ1R) · [Google Play Books](https://play.google.com/store/books/details?id=H6AGY99ZKQF) |

---

## お問い合わせ・書評／大学講義用サンプルのご案内

大学講義（分散システム・FinTech・エンタープライズシステム・技術政策）での無償教材利用や、独立した立場からの書評用レビューコピーのご希望は、以下までご連絡ください。

- **ポータル（日本語サマリー含む11言語カタログ）**: `https://digbijoylabs.com/global/`
- **連絡先**: `contact@digbijoylabs.com`（Digbijoy Labs Publications）
