# 自治体DXインテリジェンス・システム

> **現場の課題と外部情報を接続し、AIを活用して「情報収集 → 分析 → 政策立案・予算化」までを自動化する自治体向けインテリジェンス基盤**

Google Apps Script（GAS）、Notion、OpenAI API、Google Slidesを組み合わせ、自治体DXの現場で発生する情報収集・分析・共有・政策検討を一つのパイプラインとして自動化するシステムです。

単なるニュース要約ツールではなく、外部環境の変化（マクロ）と現場職員の課題（ミクロ）を接続し、政策・予算化の検討につなげる「知の循環」を目指しています。

## 現状と課題

自治体DXでは、以下のような課題があります。

- DX関連情報が大量に発生し、必要な情報を継続的に収集することが難しい
- 情報が各部署に分散し、庁内横断で共有されにくい
- 現場の課題と外部の技術・政策動向が接続されていない
- 情報収集が単発の調査で終わり、政策形成や予算化につながりにくい

本システムでは、これらを以下のパイプラインとして構造化しています。

**Daily Intake → Weekly Intelligence → Monthly Strategy**

さらに、現場職員から得られる相談・ペイン情報を組み合わせることで、

**外部情報 × 現場課題 → 政策・業務改善・予算化アイデア**

へと変換します。

## 主な機能

### 日次インテイク `triggerDailyProcess`

Gmail / Google Alertsから自治体DX関連情報を取得し、
組織マスターに基づいて主管部署を自動判定してNotionへ蓄積します。

- 外部ニュースの取得
- ノイズ除去
- 部署別分類
- URLバリデーション（出典明記）
- LLMによる情報構造化
- Notionへの自動登録

### 週次インテリジェンス `triggerWeeklyReport`

過去7日間の情報を横断的に分析し、
各部署にとっての導入意義・業務改善・予算化等の観点から
コンサルティングレポートを生成します。

- 過去7日間の情報集約
- LLMによる横断分析
- 部署別インサイト生成
- Google Slidesのネイティブ描画

### 月次ストラテジー `triggerMonthlyReport`

過去30日間の外部動向と、現場職員から収集した
相談・課題情報を統合し、政策立案・予算化につながる
アイデアを生成します。

- マクロトレンド分析
- 現場ペインとの統合
- 課題の構造化
- 政策・業務改善テーマの抽出
- 予算化アイデアの生成

## 技術仕様 & 堅牢性設計

### 排他制御

`LockService`

トリガーの重複実行を防止し、
二重登録やAPIの不要な消費を抑制します。

### 耐障害性

`fetchWithRetry`

外部APIの一時的な通信障害やレートリミットを想定し、
指数バックオフによる再試行を実装しています。

### LLM出力の構文修復

`safeJsonParse`

LLM出力に含まれるMarkdownコードブロックや
フォーマット揺らぎを吸収し、安全にJSONとして処理します。

### キャッシュ

`CacheService`

Notion等への問い合わせ結果を一定時間キャッシュし、
APIアクセス回数と実行リソースを削減します。

### 可観測性

`SystemLogger`

構造化JSONログを出力し、
障害発生時の原因特定・追跡を可能にします。

## Architecture

本システムは、GASをオーケストレーション層として、
Gmail / OpenAI API / Notion / Google Slidesを接続しています。

外部情報の取得から、構造化・分析・レポート生成・現場課題との統合までを、
日次・週次・月次の異なる時間軸で処理します。

```text
                    ┌─────────────────────┐
                    │ External Information │
                    │ Gmail / Google Alerts│
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Google Apps Script   │
                    │ Orchestration Layer  │
                    └──────────┬──────────┘
                               │
                 ┌─────────────┼─────────────┐
                 │             │             │
                 ▼             ▼             ▼
          Daily Intake   Weekly Report   Monthly Report
                 │             │             │
                 ▼             ▼             ▼
              ┌─────────────────────────────────┐
              │             OpenAI API            │
              │ Classification / Analysis /       │
              │ Structuring / Strategy Generation │
              └────────────────┬────────────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │       Notion        │
                    │ Knowledge / Reports │
                    │ / Field Insights    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Google Slides     │
                    │ Native Presentation │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Internal Sharing  │
                    │  / Decision Making  │
                    └─────────────────────┘
```
## Knowledge Circulation Loop

本システムでは、情報を単発で処理するのではなく、外部情報と現場情報を継続的に循環させることを重視しています。
下記の構造により、外部環境の変化 → 組織内の知識 → 現場の課題 → 戦略・政策という知識循環を継続的に回すことを目指しています。

```text
External Trends
      │
      ▼
Daily Intelligence
      │
      ▼
Weekly Synthesis
      │
      ├───────────────┐
      │               │
      ▼               ▼
Internal Sharing   Field Feedback
                      │
                      ▼
                Field Pain / Insight
                      │
                      ▼
                Monthly Strategy
                      │
                      ▼
             Policy / Budget Ideas
                      │
                      ▼
                New Actions
                      │
                      └──────────→ Field
```

## Security / Governance

自治体業務での利用を想定し、AIの生成能力だけでなく、情報管理・実行制御・追跡可能性を考慮して設計しています。

### Secrets Management
APIキーやデータベースIDなどの機密情報は、ソースコードへ直接記載せず、Google Apps ScriptのScript Propertiesから取得する構成としています。

```text
Source Code
     │
     ├── Business Logic
     └── No Secrets
     
Script Properties
     │
     ├── API Keys
     ├── Database IDs
     └── Configuration
```

### Execution Control

`LockService` による排他制御を実装し、時間主導型トリガーの重複実行による、

二重登録
APIの不要な消費
同一データの重複処理

を防止します。
