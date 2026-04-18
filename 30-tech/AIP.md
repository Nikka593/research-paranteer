---
tags: #技術 #プロダクト #核心
関連: [[Foundry]], [[Gotham]], [[Ontology]], [[LLM統合戦略]], [[Forward-Deployed-Engineer]]
最終更新: 2026-04-18
---

# AIP (Artificial Intelligence Platform)

Palantirの生成AI統合プラットフォーム。2023年4月ローンチ。LLM を Ontology の中で統制することで、企業・政府が安全に実用展開できる AI エージェント基盤を提供する。Palantirの 2023-2026 爆発的成長の原動力。

## 核心思想 — "LLMを檻に入れる"

AIPの独自性は、LLM (OpenAI, Anthropic, Google, Llama, 独自モデル等) を **[[Ontology]] の kernel 境界の内側に閉じ込める** アーキテクチャにある。

### 問題意識
- 汎用LLMは hallucination・根拠不明瞭・制御不能
- 企業データへの直接アクセスは セキュリティ・コンプライアンス的に不可
- 業務オペレーションへの反映は厳格な権限制御が必要

### Palantirの解法
1. LLMは**Object・Action・Function**のみを通じて Ontology に触れる
2. アクセス制御・監査ログは Foundry の既存機構に統合
3. 出力は人間レビューまたは所定の Actionに限定
4. Evals (評価) フレームワークで精度・安全性を継続監視

このパターンを Palantirは "k-LLM paradigm" あるいは "kernel boundary" と呼ぶ。

## 主要コンポーネント

### 1. Logic / Function
LLMを呼び出す単位。プロンプト・モデル選択・入力・出力スキーマを定義。

### 2. Agents (エージェント)
複数のFunctionと Action を組み合わせた自律的ワークフロー。例: 「製造ラインで異常検知 → 原因候補特定 → 技術者にSlack通知 → 予備部品発注」。

### 3. Chat / Threads
対話型UI。Ontologyへのクエリを自然言語で。権限のない情報は見えない。

### 4. Evals
評価フレームワーク。プロンプト変更・モデル変更時の精度・安全性・コストを自動評価。

### 5. AIP Assist
Foundry の開発UI内にAIアシスタント。パイプライン作成・コード生成・オントロジーモデリング支援。

### 6. AIP for Defense (Gotham向け)
機密環境・戦場エッジでのAIPデプロイ。Lavender・Gospel ([[IDFとガザ]]) 類似機能。

## 対応LLM

- OpenAI (GPT-4, GPT-4o, GPT-5系)
- Anthropic Claude (4.x 含む)
- Google Gemini
- Meta Llama 3/4
- Mistral
- 顧客独自モデル (fine-tuned, on-premise)
- 機密環境用: GovCloud 展開された LLM

Palantirは自社でベースLLMを作らない「モデル非依存」戦略。これが差別化の一つ。

## AIP Bootcamp

営業・採用モデルとして確立した5日間プログラム。

### プロセス
1. Day 1: 顧客の業務の FDE 観察・課題特定
2. Day 2-3: Ontologyモデリングと データ接続
3. Day 3-4: AIPエージェント実装
4. Day 5: 本番相当UIで動く成果物のデモ、ROI試算

### 効果
- 商用契約化率が50%超 (ベンチマーク値)
- 顧客側のAI部門立ち上げを不要にする
- Land-Expand の land 部分を最大化

## 代表的ユースケース

- **製造**: 工程異常検出、メンテナンス最適化、歩留まり改善
- **金融**: コンプライアンス自動化、ローン審査支援
- **医療**: 臨床試験患者マッチング、保険請求レビュー
- **小売**: 需要予測、店舗オペレーション
- **防衛**: 目標検出、作戦計画支援 ([[IDFとガザ]], Ukraine)
- **政府**: 税務不正検知、移民執行 ([[ICE契約]])

## 競合との比較

| プレイヤー | 強み | 弱み |
|---|---|---|
| Palantir AIP | Ontology + FDE + 統合深度 | ベンダーロックイン・高コスト |
| Microsoft Copilot | MS製品連携・スケール | 業界特化度低い |
| Databricks Mosaic | MLインフラ深い | 業務オペ統合弱い |
| Snowflake Cortex | DWH統合 | エージェント設計浅い |
| Anthropic MCP系 | モデル柔軟性 | エンタープライズ実装は第三者頼み |

## 批判

- **デモと本番のギャップ**: Bootcampで5日で動くデモが実運用でそのまま回るかは別問題。
- **Ontology要件のハードル**: Ontologyの初期設計が不十分だと AIPの有効性が大きく下がる。
- **価格**: 商用顧客の年間契約が数百万〜数千万ドルと高額。
- **軍事応用の倫理**: AIP for Defense の戦場判断への介入。UN特別報告官が指摘 → [[IDFとガザ]]

## 戦略的意義

AIPはPalantirを 「20年培ったOntology資産」を武器に AI時代に再ポジションさせた。これにより:

1. 20年のデータ統合の先行投資が一気に収益化
2. 「動くAI」 の唯一の大規模実装プレイヤーとして認知
3. 商用市場で Google/Microsoft と対等な存在に

## 現在 (2026-04)

AIPは Palantirの商用売上の大半を説明する。FY2026ガイダンス (総売上 $7.18-7.20B、米商用 +115%) は AIP の実装進捗に強く依存。AIPConは半年ごとに開催、顧客事例の大量発表が継続。

## 出典

- Palantir AIP公式ドキュメント (palantir.com/docs/foundry/aip/overview).
- Palantir 10-K FY2024, FY2025.
- AIPCon 1-7 講演録.
- Pragmatic Engineer "Forward Deployed Engineers" (2024).
- Lokad "Review of Palantir.com" AIP section.
