---
tags: #技術
関連: [[AIP]], [[Ontology]], [[Foundry]]
最終更新: 2026-04-18
---

# LLM 統合戦略

PalantirのAIP ([[AIP]]) が採用する LLM 統合の技術的・戦略的アプローチ。Palantirは LLM本体を作らず、「LLM を業務に届けるインフラ」に徹する。

## 戦略的立場 — Model-agnostic

### 公式立場
Palantirは特定LLMベンダーに依存しない。顧客のユースケース・コスト・セキュリティ要件に応じて:
- OpenAI (GPT-4o, GPT-5系)
- Anthropic (Claude 4.x)
- Google (Gemini)
- Meta Llama 3/4
- Mistral
- 顧客独自fine-tuned モデル
- 機密環境向けオンプレ LLM (Llama等)
を選択可能。

### 背景
- Palantirが自社LLMを作れば巨大コスト+陳腐化リスク
- 顧客が望むのは「モデル選択の自由」
- Palantir固有の価値は Ontology と FDE、LLM精度では勝負しない

## 技術アーキテクチャ

### 1. Abstraction Layer
内部で統一インターフェース。モデル切替時にコード変更不要。

### 2. Prompt Templates & Versioning
プロンプトをコードとして管理。Git履歴、A/B比較、rollback可能。

### 3. Tool Calling (Function / Action)
LLMがOntologyのActionやFunctionを呼び出す形式。結果はOntology書き戻しまたはユーザ提示。

### 4. Guardrails
- Prompt injection 検出
- 出力フィルタ (PII, センシティブ情報)
- 権限コンテキストに応じた応答制限

### 5. Evals フレームワーク
評価データセット × 定量指標 (精度、コスト、レイテンシ、安全性) でモデル・プロンプト変更を継続評価。

### 6. Observability
トークン使用量、コスト、エラー率、latency を詳細モニタリング。

## Kernel Boundary パラダイム

AIP固有のアーキテクチャパターン:

```
[ Human or System Trigger ]
         ↓
[ LLM Function with Prompt Template ]
         ↓
[ Ontology boundary — permissions enforced ]
         ↓
[ Action / Object read/write ]
         ↓
[ Human review (if required) ]
         ↓
[ Side effects — order, notification, schedule, etc. ]
```

LLMは 直接にDBや外部APIに触れない。すべてがOntology Actionを通じて制御される。

## メリット

- Hallucination の業務影響を低減
- 権限・監査の一貫性
- モデル切替の容易性
- コスト最適化 (モデル選択を定期見直し)

## 制約

- Ontology設計の初期投資が大きい
- 一般的な生成AI (コピーライティング、画像生成) では AIP本来のメリットが薄い

## 競合との比較

### Microsoft Copilot
- Office製品深く統合、個人生産性に強い
- 業務自動化・意思決定統合は弱い

### Salesforce Einstein
- CRM特化
- 他業務との統合は弱い

### ServiceNow Now Assist
- IT/ITSM特化

### Databricks Mosaic / IBM watsonx
- ML実験・モデルチューニング強い
- 業務アプリ統合は Palantirより弱い

### OpenAI / Anthropic のエージェント API
- モデルベンダー直接
- エンタープライズ統合は第三者 (Palantir含む) 頼み

## 防衛用途 (AIP for Defense)

- 機密環境向けに同じアーキテクチャをデプロイ
- Maven Smart System で使用
- IDF / Ukraine での戦場エッジ実装
- UN報告書で Lavender / Gospel の基盤として指摘 → [[IDFとガザ]]

## 2026年の動向

- Anthropic MCP (Model Context Protocol) 対応強化
- エージェント間通信 (A2A) 標準化への参画
- マルチモーダル (画像・音声・動画) 取込拡大
- 機密環境向け小型LLMのfine-tuning支援

## 出典

- Palantir AIP Documentation (palantir.com/docs).
- Shyam Sankar 発言 (各カンファレンス).
- AIPCon 6, 7 テクニカルセッション.
- OpenAI / Anthropic のPalantir連携公表.
