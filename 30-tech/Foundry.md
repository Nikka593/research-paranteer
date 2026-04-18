---
tags: #技術 #プロダクト #核心
関連: [[Gotham]], [[AIP]], [[Ontology]], [[Apollo]], [[Forward-Deployed-Engineer]]
最終更新: 2026-04-18
---

# Foundry

Palantirの商用データ統合プラットフォーム。製造・金融・ヘルスケア・エネルギーなど非政府セクターの企業向け。政府行政 (医療・税務) にも展開。現在のPalantir売上拡大の主役。

## 成り立ち

- 起源は 2010年代前半の "Palantir Metropolis" (金融機関向けの民間版Gotham)。
- 2016年頃に Foundry として統合・商品化。
- JPMorgan関係悪化 (2018) で一時停滞するも、2020年代以降に AIP と組み合わせて再成長。

## 主要機能

### 1. データ統合・パイプライン
- 数千種のコネクタ (SAP, Oracle, Salesforce, Snowflake, S3, etc.)
- Transforms: Python/PySpark/SQL/Java の変換パイプラインをコードリポジトリで管理
- Git的バージョン管理 (データのコミット履歴)
- Incremental / Streaming 両対応

### 2. [[Ontology]]
- 業務対象 (注文、機器、工場、患者、患者カルテ、船便、etc.) を Object として定義
- Action (業務操作) を Object に結びつける
- 意思決定主体 + 機械 + データの統合表現

### 3. Workshop / Slate (アプリケーション構築)
- ノーコード / ローコードでオペレーション・アプリを構築
- "Action" を通じてバックエンドに書き戻し

### 4. Quiver / Contour
- エンドユーザ向けデータ探索ツール (BI 的)

### 5. ガバナンス・監査
- Fine-grained access control
- Data lineage の完全追跡
- PII・センシティブデータのマスキング

## 顧客例 (公表分)

### 製造
- **Airbus**: Skywise (航空機メンテナンス最適化)
- **BP / Shell / ExxonMobil**: 油田・精製プロセス最適化
- **Panasonic**: コネクテッドホーム
- **Stellantis**: 電気自動車開発
- **Ferrari**: F1エンジン・チーム運営

### ヘルスケア
- **AstraZeneca**: 臨床試験最適化
- **英国NHS**: Federated Data Platform → [[NHS契約論争]]
- **米HHS Protect** (COVID)
- **Tampa General Hospital, Mount Sinai** 等の大規模病院

### 金融
- **Fannie Mae**: 住宅金融リスク分析
- **Morgan Stanley, Credit Suisse** 等の機関投資家・銀行

### 小売・消費
- **Wendy's**: オペレーション最適化
- **Walgreens**: サプライチェーン
- **7-Eleven**, **Target** 等

### 公共
- **米IRS**: 税務執行
- **米Treasury**: 統合API層
- **各州政府** (Texas, NJ 等): 公衆衛生・交通

## Gotham との差異

| 項目 | Gotham | Foundry |
|---|---|---|
| 顧客 | 諜報・防衛 | 民間・行政 |
| 機密レベル | IL5/IL6/TS/SCI | 商用・FedRAMP Moderate/High |
| 導入形態 | 閉鎖環境・エッジ | マルチテナント・オンプレ両対応 |
| インターフェース | 分析ワークフロー中心 | 業務オペレーション中心 |
| プロセスとの関係 | 意思決定支援 | 業務自動化 |

2020年代の技術統合で、共通Ontologyと共通Apolloの上に両方が動くアーキテクチャに進化。

## 商業的成功の鍵

### (1) Ontology の垂直適合
競合 (Databricks, Snowflake) が水平インフラを売るのに対し、Palantirは業界別の業務モデルを Ontologyで提供。FDE ([[Forward-Deployed-Engineer]]) が顧客の業務を直接モデル化する。

### (2) AIP統合 (2023-)
同じ Ontology上で LLMエージェントを安全に動作させる AIP が、Foundry既存顧客の ROIを一気に押し上げた。

### (3) AIP Bootcamp
5日間の共同開発プログラムで「動くもの」を顧客の前で完成させる営業モデル。

## 批判

- **ベンダーロックイン**: Ontology と FDE の深さゆえ、乗り換えコストが極大。
- **プロプラエタリ性**: Apache/オープンソース的技術コミュニティから孤立。
- **粗利率**: FDE モデルはSaaS純粋型より原価率が高い (ただし2020年代に改善傾向)。

## 現在 (2026-04)

FY2025 米商用売上 $1.54B、前年比 +120% の急成長。顧客数954社、上位20社平均売上$93.9M。AIP効果でFoundry商用がPalantir全社売上の主牽引役。

## 出典

- Palantir Foundry公式ドキュメント (palantir.com/docs/foundry).
- Palantir 10-K FY2023, FY2024, FY2025.
- Lokad "Review of Palantir.com" (技術者向け評価).
- AIPCon 1-7 顧客登壇録 (YouTube).
- Everest Group "Palantir: Inside the category of one" (2024).
