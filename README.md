# 法務ローカルAIラボ（Legal Local AI Lab）

機密案件・契約書・社内相談を外部クラウドへ出さずに完結させる、**企業法務・金融インハウス向けのローカルAIエージェント基盤**と**一次資料データベース**を研究・OSS公開している個人ラボです。

- **Zenn（技術設計・実装深掘り）**: https://zenn.dev/pananado
- **note（実務視点・検証レポート）**: https://note.com/pananado

---

## 公開 OSS リポジトリ

| リポジトリ | 概要 | 主な技術 |
| :--- | :--- | :--- |
| [**local-legal-ai**](https://github.com/pananado-jpg/local-legal-ai) | 完全ローカル完結・法務AIエージェントハーネス。非AI決定論的関所（`CitationGate1`）＋原文ハイドレートで引用ハルシネーションを物理的に 0% へ抑え込む設計 | Google ADK, Unified MCP Gateway, Local LLM, Python |
| [**fsa-pubcom-db**](https://github.com/pananado-jpg/fsa-pubcom-db) | 金融庁パブリックコメント（全27事務年度・34,753 Q&A・原本文字収録率 99.81%）を LLM ゼロで決定論的に構造化＆検索するパイプライン＋金融法務シソーラス | Python, SQLite FTS5, PyMuPDF / pdfplumber, e-Gov API v2 |

---

## 設計ポリシー

1. **Local-First & Zero Leakage**: 案件テキストや機密文書を外部 LLM API に送信しない物理フェイルセーフを前提とする。
2. **Deterministic Verification**: 引用・頁番号・条文参照は LLM の記憶に任せず、非AIの決定論的コードと一次資料DBで機械検算する。
3. **Reproducible Primary Data**: 金融庁パブコメや法令データ等の一次資料を、誰でもローカルで再現・検証できるパイプラインとして整備する。

> **免責事項（Legal Disclaimer）**
> 当ラボが公開するソフトウェア・記事・データはすべて法務リサーチおよび技術検証の支援を目的としたものであり、法的助言（弁護士法72条に定める法律事務の提供）を行うものではありません。AI の出力は必ずドラフトとして扱い、最終確認・判断は一次資料原本に基づき有資格者または責任者が行ってください。
