---
tags: #README #MOC
最終更新: 2026-04-18
---

# Palantir 完全理解 ナレッジベース

Palantir Technologies を多角的に理解するためのObsidian風ナレッジベース。ビジネスモデル・技術・設立背景・思想的ルーツ・危険性・最新動向を網羅。2003年設立から2026年4月までを時系列で俯瞰。全文日本語。

## 読み方

### 全体像を掴みたい
1. まず [[90-synthesis/Palantirの特異性とは何か]] で総合像
2. [[90-synthesis/創業思想と現在のギャップ]] で歴史的変遷
3. [[90-synthesis/危険性の構造分析]] で論争の構造

### カテゴリ別ハブ (MOC: Map of Content)
- [[00-index/MOC-人物]] — Thiel, Karp, その他創業者・経営陣
- [[00-index/MOC-技術]] — Gotham, Foundry, AIP, Ontology
- [[00-index/MOC-思想]] — Girard, Strauss, Schmitt, Frankfurt学派
- [[00-index/MOC-事件と論争]] — ICE, IDF, NHS, 予測警察
- [[00-index/MOC-時系列]] — 2003-2026

### 時系列で読みたい
1. [[60-timeline/2003-2009-黎明期]]
2. [[60-timeline/2010-2015-拡大期]]
3. [[60-timeline/2016-2019-調整期]]
4. [[60-timeline/2020-2022-上場期]]
5. [[60-timeline/2023-2024-AIP期]]
6. [[60-timeline/2025-2026-現在]]
7. [[70-news/2026-Q1-最新動向]]

## ディレクトリ構造

```
/home/user/research-paranteer/
├── README.md                       # このファイル
├── 00-index/                       # カテゴリ横断ハブ
│   ├── MOC-人物.md
│   ├── MOC-技術.md
│   ├── MOC-思想.md
│   ├── MOC-事件と論争.md
│   └── MOC-時系列.md
├── 10-people/                      # 人物ノート
│   ├── Peter-Thiel.md
│   ├── Alex-Karp.md
│   ├── Joe-Lonsdale.md
│   ├── Stephen-Cohen.md
│   ├── Nathan-Gettings.md
│   ├── Shyam-Sankar.md
│   ├── Ryan-Taylor.md
│   └── Nicholas-Zamiska.md
├── 20-business/                    # ビジネスモデル
│   ├── ビジネスモデル概論.md
│   ├── 顧客セグメント.md
│   ├── Forward-Deployed-Engineer.md
│   ├── 契約構造とLand-Expand.md
│   ├── 財務指標.md
│   ├── 株式とDPO.md
│   └── 競合分析.md
├── 30-tech/                        # 技術
│   ├── Gotham.md
│   ├── Foundry.md
│   ├── AIP.md
│   ├── Apollo.md
│   ├── Ontology.md
│   ├── データ統合アーキテクチャ.md
│   ├── セキュリティモデル.md
│   └── LLM統合戦略.md
├── 40-philosophy/                  # 思想
│   ├── Thiel思想.md
│   ├── Thielと-Girard模倣理論.md
│   ├── Karp思想.md
│   ├── Karp博士論文.md
│   ├── The-Technological-Republic.md
│   ├── Leo-Strauss影響.md
│   ├── Carl-Schmitt影響.md
│   ├── テクノナショナリズム.md
│   ├── Hobbes的世界観.md
│   └── 名称由来-Palantír.md
├── 50-controversy/                 # 論争
│   ├── 大量監視問題.md
│   ├── ICE契約.md
│   ├── 予測的警察活動.md
│   ├── NHS契約論争.md
│   ├── IDFとガザ.md
│   ├── Ukraine支援の二面性.md
│   ├── 透明性と監査可能性.md
│   ├── 労働組合化の動き.md
│   └── 批判的論者まとめ.md
├── 60-timeline/                    # 時系列
│   ├── 2003-2009-黎明期.md
│   ├── 2010-2015-拡大期.md
│   ├── 2016-2019-調整期.md
│   ├── 2020-2022-上場期.md
│   ├── 2023-2024-AIP期.md
│   └── 2025-2026-現在.md
├── 70-news/                        # 最新動向
│   └── 2026-Q1-最新動向.md
├── 80-sources/                     # 出典管理
│   ├── 一次資料.md
│   ├── 書籍.md
│   ├── 論文と講演.md
│   ├── 主要ジャーナリズム.md
│   └── 引用規則.md
└── 90-synthesis/                   # 統合考察
    ├── Palantirの特異性とは何か.md
    ├── 創業思想と現在のギャップ.md
    └── 危険性の構造分析.md
```

## 鍵となる論点

### (1) Palantirは何者か
- "Big Tech" と "Defense Tech" の境界線上
- "監視資本主義" か "監視国家主義" か
- ソフトウェア企業か、コンサルか ([[Forward-Deployed-Engineer]] の経済学)

### (2) 創業者の思想的背景
- Thiel: [[Thielと-Girard模倣理論]] [[Leo-Strauss影響]] [[Carl-Schmitt影響]]
- Karp: Frankfurt学派出自 → [[Karp博士論文]] [[Karp思想]]
- 統合: [[The-Technological-Republic]] [[テクノナショナリズム]]

### (3) 技術的核心
- [[Ontology]] — オブジェクト/リンク/アクションの三層
- [[AIP]] — LLMを Ontology内 action として封じ込める
- [[Apollo]] — IL6〜戦場までの統一デプロイ

### (4) 論争の構造
- [[大量監視問題]] を中心に多軸で展開
- [[ICE契約]] [[IDFとガザ]] [[予測的警察活動]] [[NHS契約論争]]
- [[Ukraine支援の二面性]] — 倫理的一貫性の問い

### (5) 最新動向 (2026 Q1)
- DOGE経由の連邦政府横断統合
- US商用 +115% の爆発的成長
- EFF批判 vs Palantir反論
- → [[70-news/2026-Q1-最新動向]]

## 読解の前提

### 本ノート群の立場
- 批判的視点と企業側視点の両論併記を重視
- 一次資料 (SEC 提出書類、公式ブログ) と二次批判 (学術・NGO・ジャーナリズム) の両方を参照
- 思想的深度: Girard, Strauss, Schmitt, Frankfurt学派までの系譜を追う

### 引用規則
- 各ノート末尾の「## 出典」に統一
- → [[80-sources/引用規則]]

## 更新履歴

- 2026-04-18: 初版完成。2026 Q1までの情報を反映。
