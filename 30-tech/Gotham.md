---
tags: #技術 #プロダクト #核心
関連: [[Foundry]], [[AIP]], [[Ontology]], [[Forward-Deployed-Engineer]], [[2003-2009-黎明期]]
最終更新: 2026-04-18
---

# Gotham

Palantirの最初のプロダクト。諜報・防衛・警察などの政府顧客向けに設計された統合分析プラットフォーム。2008年頃に「Gotham」の名で製品化。現在も米IC (Intelligence Community)・DoD・同盟国軍の基幹ツール。

## 核となる機能

### 1. データ統合 (Data Fusion)
- 異種データソース (センサー、HUMINT、SIGINT、OSINT、金融、通信記録) を単一モデルに統合
- XML/JSON/CSV/DB/APIの全方位コネクタ
- 構造化・非構造化の両方

### 2. 動的オントロジー (Dynamic Ontology) → [[Ontology]]
- Object / Link / Event / Property の4層モデル
- 人・場所・組織・イベント・通信 が Object として表現
- 時空間属性をネイティブ扱い

### 3. 分析ワークフロー
- リンク解析 (ネットワーク可視化)
- 地理空間解析 (GIS)
- 時系列解析
- 統計解析
- コラボレーション (複数アナリストの共同編集)

### 4. セキュリティモデル
- 行・セル単位の Access Control
- Compartmentalization (区分管理) — 機密情報の部分開示
- FedRAMP High, IL5, IL6 対応
- Audit log の完全性

## ユースケース

### 米諜報機関
- テロリスト・ネットワーク解析
- HUMINT管理
- 対サイバー情報融合

### 米軍
- **DCGS-A後継 (2016勝訴後拡大)**: 陸軍の地上情報システム
- **TITAN**: 戦術ターゲティング
- **Maven Smart System**: OSINT・商業衛星・AI統合
- **NGC2**: 次世代C2 (Command & Control)

### 警察・法執行
- [[予測的警察活動]] の基盤 (LAPD, NOPD, シカゴPD等)
- [[ICE契約]] で移民執行
- FBI・DEA・ATF

### 同盟国
- 英国 (MI5, MI6, 軍情報)
- イスラエル (IDF, Shin Bet — 2024以降本格拡大)
- Ukraine (2022-, 戦場ターゲティング・HIMARS coordination)
- フランス・ドイツ (限定的)

## Gotham vs Foundry の関係

Gothamは諜報・軍事向けの「機密前提・閉鎖環境・区分管理厳格」版。Foundryは商用・政府行政向けの「オープン統合・マルチテナント可能」版。
2020年以降、両者の共通基盤は Ontology + Apollo で統合され、Palantir社内では「Gotham=Foundryの構成プロファイル」という整理。顧客向けには別商品として提供される。

## 技術的特徴 (公開情報)

- **クライアント**: 当初はDesktop Javaアプリ (Workspace) → 2015頃以降 Web化
- **インフラ**: クラウド (AWS GovCloud, Azure Government), オンプレ, タクティカルエッジ (戦場持込可能な軽量構成)
- **言語/ランタイム**: Java, Python, Kotlin, TypeScript
- **ストレージ**: 独自 + Cassandra, PostgreSQL, Elasticsearch
- **リアルタイム**: 2020年以降、センサー streaming 対応強化

## 批判・論争

- **ブラックボックス**: アルゴリズムの監査可能性が限定的。警察・移民執行での差別的結果リスク → [[予測的警察活動]], [[ICE契約]]
- **契約独占**: DCGS-A訴訟勝訴後、小規模競合 ({e.g. Rebellion Defense}) が参入困難
- **ガザ戦使用**: UN報告でLavender/Gospelとの関連が指摘 → [[IDFとガザ]]

## 現在の位置づけ (2026-04)

Palantir売上の最大柱は依然として Gotham系政府契約。FY2025 米政府売上 $2.15B のうち、約6-7割がGothamベースの諜報・防衛用途。
AIPが商用側の成長を牽引する一方、Gothamは「政府AI基盤」としての AIP取込を通じて進化中 (AIP for Defense)。

## 出典

- Palantir S-1 (2020) "Our Platforms" セクション.
- Palantir 10-K FY2024, FY2025.
- Scribd "A Brief Analysis of Palantir Gotham a Collaborative and Interactive Big Data Visualization Analysis Software Based on Dynamic Ontology" (学術要約).
- Palantir公式ブログ・技術ドキュメント.
- Austin Carr *Bloomberg Businessweek* (2018) — 警察・移民利用の解説.
- Defense News各種記事 (DCGS-A, TITAN, NGC2).
