# 📋 面接評価AI レポートシステム

面接評価データをClaude AI（Anthropic API）が自動分析し、Discordにリッチな評価レポートを通知するシステムです。

## 機能

- Googleフォームで入力した面接評価データを自動取得
- Claude AI（claude-sonnet-4-6）が候補者を自動分析
- 推薦判定に応じて🟢🟡🔴で色分けしてDiscordに通知
- 総合評価・強み・懸念事項・推薦判定を自動生成

## 通知イメージ

```
📋 面接評価レポート　🟢 推薦する
👤 候補者名: 山田太郎
💼 応募職種: 人事マネージャー
📅 面接日: 2026/06/12

🤖 AI分析サマリー
1. 総合評価：平均4.2点 / 優秀な候補者
2. 主な強み：コミュニケーション力が高く...
3. 懸念事項：なし
4. 推薦判定：採用推薦。即戦力として...

通知日時: 2026/06/12 10:00
```

## システム構成

```
Googleフォーム（面接評価入力）
　↓
Google Sheets API（データ取得）
　↓
Anthropic API / Claude AI（候補者分析）
　↓
Discord Webhook（評価レポート通知）
```

## 必要環境

- Windows PC
- Python 3.x
- 以下のライブラリ

```
pip install gspread google-auth anthropic requests python-dotenv
```

## セットアップ

### 1. Googleフォームの準備
以下の項目を含む面接評価フォームを作成：
- 候補者名・応募職種・面接日・面接担当者名
- コミュニケーション力・志望動機の強さ・論理的思考力・即戦力度・カルチャーフィット（各1〜5点）
- 強みと感じた点・懸念点・総合コメント・採用推薦

### 2. Google Sheets API の設定
1. [Google Cloud Console](https://console.cloud.google.com) でプロジェクトを作成
2. Google Sheets API・Google Drive API を有効化
3. サービスアカウントを作成してJSON鍵ファイルをダウンロード
4. スプレッドシートをサービスアカウントのメールアドレスと共有（編集者権限）

### 3. Anthropic APIキーの取得
1. [Anthropic Console](https://console.anthropic.com) にアクセス
2. 「API Keys」→「Create Key」でキーを発行

### 4. Discord Webhook URLの取得
1. Discordで通知を受け取りたいチャンネルを右クリック
2. 「チャンネルの編集」→「連携サービス」→「ウェブフック」
3. 「新しいウェブフック」→「ウェブフックURLをコピー」

### 5. .envファイルの作成
`C:\Users\ユーザー名\` に `.env` ファイルを作成：

```
ANTHROPIC_API_KEY=sk-ant-api03-...
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
```

### 6. スクリプトの設定
`interview_notify.py` の以下を編集：

```python
SPREADSHEET_ID   = "スプレッドシートIDを貼り付け"
CREDENTIALS_FILE = r"C:\Users\ユーザー名\credentials.json"
```

### 7. 実行

```
python interview_notify.py
```

## 注意事項

| 項目 | 内容 |
|------|------|
| `.env` ファイル | APIキーが含まれるためGitHubに上げない（`.gitignore` で除外済み） |
| `credentials.json` | Google認証ファイル。絶対に外部に公開しない |
| Anthropic API | 使用量に応じて課金が発生します |

## 使用技術・サービス

| 技術・サービス | 用途 |
|----------------|------|
| Python 3.x | メインスクリプト |
| Anthropic API（claude-sonnet-4-6） | 候補者の自動分析 |
| gspread / google-auth | Google Sheets API操作 |
| requests | Discord Webhook通知 |
| python-dotenv | 環境変数管理 |
| Google Forms | 面接評価データ入力 |
| Google Sheets | データ蓄積 |
| Discord Webhook | 評価レポート通知 |
