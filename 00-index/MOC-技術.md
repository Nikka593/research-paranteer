---
tags: #MOC #技術
最終更新: 2026-04-18
---

# MOC: 技術

Palantirの技術プロダクト・アーキテクチャのハブ。

## 主要プロダクト

- [[Gotham]] — 政府・諜報・防衛向け、初代プロダクト (2008頃-)
- [[Foundry]] — 商用データ統合、2016-2018頃から主軸化
- [[AIP]] — Artificial Intelligence Platform、2023-、現在の成長ドライバ
- [[Apollo]] — 継続的デプロイ基盤、2020頃-

## 核心概念

- [[Ontology]] — Palantirの設計思想の中心。オブジェクト/リンク/アクションの三層
- [[データ統合アーキテクチャ]] — パイプライン・スキーマ進化・データ系譜
- [[セキュリティモデル]] — fine-grained ACL、IL6, FedRAMP, CJIS
- [[LLM統合戦略]] — AIP での LLM の「オントロジー内 action」化

## 技術的差別化の源

### Ontology駆動
単なるデータレイク/ウェアハウスではなく、業務モデルをコードとして表現。
→ Snowflake/Databricks との根本的差別化

### FDE実装モデル
技術プロダクトを「実装サービス」として配送。
→ [[Forward-Deployed-Engineer]]

### Kernel boundary for LLM
LLMの hallucination を Ontology の Action境界で制御。
→ [[AIP]] の根幹設計

### 継続的デプロイ (Apollo)
Airgap環境を含む多様なデプロイ先への統一デプロイ。
→ IL6 / SCIF / 戦場展開

## 関連技術領域

### 競合技術
- Snowflake (データウェアハウス)
- Databricks (ML/AIインフラ)
- Microsoft Fabric + Copilot
- ServiceNow (ワークフロー)
- → [[競合分析]]

### 標準・規格
- OWL/RDF (Palantir Ontology との比較)
- IL6 (DoD Impact Level 6)
- FedRAMP High
- CJIS (警察データ)
- HIPAA (医療)
- GDPR (欧州)

## 技術的論争

- ブラックボックス性 → [[透明性と監査可能性]]
- 技術的中立性 → [[大量監視問題]]
- ベンダーロックイン → Ontology 依存
- LLM の判断への介在 → [[LLM統合戦略]]
