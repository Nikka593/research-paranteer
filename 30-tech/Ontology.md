---
tags: #技術 #核心
関連: [[Foundry]], [[Gotham]], [[AIP]], [[データ統合アーキテクチャ]]
最終更新: 2026-04-18
---

# Ontology (オントロジー)

Palantirの技術的・思想的核心。単なるスキーマではなく、組織の「業務世界」をデジタル表現に写像する枠組み。Foundry/Gotham/AIP はすべて Ontology上に構築される。

## 定義

Palantirの Ontology は、組織の意思決定と業務遂行にとって意味のある実体・関係・行為を統合的に表現するモデル層。

構成要素:
- **Objects (オブジェクト)**: 実体 (顧客、機器、患者、契約、フライト、人物)
- **Links (リンク)**: 関係 (所有、使用、治療、配送、所属)
- **Properties (プロパティ)**: 属性 (名前、日時、位置、金額)
- **Actions (アクション)**: 業務操作 (承認、出荷、転記、発注、診断)
- **Functions (ファンクション)**: 再利用可能なロジック
- **Events (イベント)**: 時間発生型のObject

## 理論的位置づけ

### 哲学的Ontologyとの関係
哲学でいう ontology (存在論) は「何が存在するか」の理論。Palantirの Ontologyは、**組織にとって意味ある存在者を計算的に定義する**という意味で哲学的ontology に近い (偶然ではなく意識的選択)。
Karpの博論『Aggression in der Lebenswelt』の Lebenswelt (生活世界) 概念と直接対応する。[[Karp博士論文]]

### 情報科学のOntologyとの差異
| 項目 | OWL/RDF系 | Palantir Ontology |
|---|---|---|
| 主目的 | 意味論的検索・推論 | 業務決定と行為の統合 |
| 動的性 | 比較的静的 | 動的 (Actionが状態を書き換える) |
| 権限 | 外付け | 埋め込み |
| スケール | 中規模 | 超大規模 (数十億オブジェクト) |
| 意思決定統合 | 弱い | 中核 |

## アーキテクチャ (Palantir公開情報)

Ontologyは以下の3層:

### (1) Language
Object/Link/Property/Action/Function を定義するスキーマ言語。TypeScript類似のOntology SDKで記述。

### (2) Engine
- **Read Engine**: 高並列クエリ、リアルタイム購読、materialization
- **Write Engine**: ACIDトランザクション、バッチ更新、CDC (Change Data Capture)、ストリーミング

### (3) Toolchain
- Code Repositories (バージョン管理)
- Lineage (データ系譜)
- Evals (評価)
- Access Control
- Automations

## Palantir内部での位置

Ontologyは「Foundry の一機能」ではなく、Palantirプロダクト群 (Gotham・Foundry・AIP) の **共通基盤**。
- Gothamの諜報分析は Ontology上のグラフ解析
- Foundryの業務アプリは Ontology Action経由
- AIPのLLMは Ontology境界内でのみ動作 ([[AIP]] 参照)

## 戦略的意義

### (1) Moats (堀) の源泉
一度 Ontologyに顧客業務をモデル化してもらうと、移行コストが極大。Databricks/Snowflake が技術的には代替しえても、業務モデル再構築が必要で実質ロックインされる。

### (2) AI時代の決定打
LLM (AIP) が Ontology境界内で動くことで、hallucination抑制・権限制御・監査可能性が技術的に担保される。これがAIP急成長の源。

### (3) FDE との相互補強
[[Forward-Deployed-Engineer]] が顧客業務を直接モデル化することで、Ontologyの「意味的忠実度」が他社製品より格段に高い。

## 批判

- **移行コストの倫理**: 極端なロックインが顧客の自由を損なうとの批判 (独占の副作用)。
- **ブラックボックス化**: Ontology内部ロジックの透明性は顧客しか持たず、外部監査が難しい (特に政府調達で問題)。
- **スケール限界**: 超大規模組織でのパフォーマンス・ガバナンス課題。

## 事例

- **Airbus Skywise**: 航空機全機体の運用を Ontologyで統一
- **BP 油田**: 坑井・ポンプ・パイプラインの Ontology
- **英NHS FDP**: 患者・医療機器・薬剤の Ontology
- **米IRS**: 納税者・申告書・執行ケースの Ontology

## 核心的な哲学的含意

Ontologyが意図するのは、組織の「生活世界 (Lebenswelt)」をデジタル化することで、そこに介入する主体 (operator) に主権的決定力を与えることである。この構造は Schmittの決定主義 ([[Carl-Schmitt影響]]) と整合し、Palantirの設計者が意図的に哲学的語彙を選んでいることを示す。

## 出典

- Palantir 公式ドキュメント `palantir.com/docs/foundry/ontology/overview`.
- Palantir 公式ドキュメント `palantir.com/docs/foundry/architecture-center/ontology-system`.
- Palantir Blog "The Ontology Pipeline" 系記事.
- Husserl『Cartesian Meditations』(1931), Habermas『Theorie des kommunikativen Handelns』(1981) — Lebenswelt 概念.
- "A Brief Analysis of Palantir Gotham Dynamic Ontology" (学術).
