# 自治体DXインテリジェンス・システム (v6.1)

Google Apps Script (GAS)、Notion、OpenAI API、Google Slidesを統合し、自治体DXに関する情報の収集・分析・週次/月次レポート生成・スライド描画を自動化する自律型システムです。

## 主な機能

* **日次インテイク (`triggerDailyProcess`)**: Gmailアラートからニュースを抽出し、組織マスターに沿って課別に自動分類してNotionへ蓄積。
* **週次インテリジェンス (`triggerWeeklyReport`)**: 過去7日分の動向を要約・分析し、Google Slidesネイティブ描画によるサマリースライド付きで関係各課へメール配信。
* **月次ストラテジー (`triggerMonthlyReport`)**: 過去30日のマクロトレンドと「現場相談DB」のインサイトを統合し、次期の政策立案・予算化アイデア（3案）を提案。

## 技術仕様 & 堅牢性設計

* **排他制御**: `LockService` による二重起動・並行実行の防止（待機10秒）。
* **耐障害性**: `UrlFetchApp` 呼び出し時の指数バックオフ再試行（`fetchWithRetry`）。
* **構文修復**: LLM出力のフォーマット崩れを吸収するフォールバックパース（`safeJsonParse`）。
* **キャッシュ最適化**: `CacheService` によるDB問い合わせ頻度の抑制（1時間保持）。
* **ロギング**: Cloud Logging連携を前提とした構造化JSONロガー（`SystemLogger`）。

## セットアップ手順

### 1. スクリプトプロパティの設定

Google Apps Scriptの「プロジェクトの設定」>「スクリプト プロパティ」に以下を登録します。

| プロパティ名 | 必須 | 説明 |
| :--- | :---: | :--- |
| `OPENAI_API_KEY` | ◯ | OpenAI APIキー |
| `NOTION_API_KEY` | ◯ | Notionインテグレーションキー |
| `NOTION_DATABASE_ID` | ◯ | 日次ニュース蓄積用DB ID |
| `NOTION_WEEKLY_DB_ID` | ◯ | 週次/月次レポート保存用DB ID |
| `NOTION_DEPT_DB_ID` | ◯ | 課別定義マスターDB ID |
| `NOTION_DESTINATION_DB_ID` | - | 動的宛先管理DB ID |
| `NOTION_FLAT_DB_ID` | - | 現場相談記録DB ID |
| `RECIPIENTS_LIST` | - | 静的配信先メールアドレス（カンマ区切り） |
| `DRIVE_SLIDE_FOLDER_ID` | - | 自動生成スライドの保存先フォルダID |
| `OPENAI_MODEL_ANALYSIS` | - | 分析用モデル（デフォルト: `gpt-5.4`） |
| `OPENAI_MODEL_SLIDE` | - | スライド構成用モデル（デフォルト: `gpt-5.4-mini`） |

### 2. トリガーの配置

GASのトリガー設定画面から、以下の関数をスケジュール実行に設定します。

* `triggerDailyProcess`: 時間主導型（毎日指定時刻、または数時間おき）
* `triggerWeeklyReport`: 週主導型（毎週指定曜日）
* `triggerMonthlyReport`: 月主導型（毎月指定日）

## ライセンス
MIT License
