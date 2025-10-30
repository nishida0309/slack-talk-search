# Slack自然言語検索アプリ

Slackの会話履歴を自然言語で検索できるアプリケーションです。

## 機能

- 自然言語でSlackメッセージを検索
- OpenAI Embeddingによるセマンティック検索
- ChromaDBによる高速ベクトル検索
- Streamlitによるシンプルなウェブインターフェース

## ⚠️ 使用前の注意事項

### セキュリティ・プライバシー
- **Bot Tokenは秘密情報です** - GitHubなど公開リポジトリにコミットしないでください
- **メッセージ内容がOpenAI APIに送信されます** - 機密情報を含むチャンネルは対象外にしてください
- **組織のポリシーを確認してください** - 本番使用前に情報セキュリティ部門に相談することを推奨

### コスト
- OpenAI API使用料が発生します（従量課金）
- 参考: 1万メッセージで約$10（text-embedding-3-small使用時）
- **必ずOpenAI Platformで使用制限を設定してください**

### ワークスペース管理者の承認
- 組織のSlackワークスペースではAppインストールに管理者承認が必要な場合があります
- **まずは個人のテストワークスペースで試すことを推奨します**

詳細は [docs/slack-app-setup.md](docs/slack-app-setup.md) の注意点セクションを参照してください。

## クイックスタート

### 1. 環境構築

```bash
# Python 3.10以上が必要です
python --version

# 仮想環境の作成と有効化
python -m venv venv
source venv/bin/activate  # Windowsの場合: venv\Scripts\activate

# 依存ライブラリのインストール
pip install -r requirements.txt
```

### 2. Slack App設定

**詳細な手順は [docs/slack-app-setup.md](docs/slack-app-setup.md) を参照してください。**

簡易版:
1. [api.slack.com/apps](https://api.slack.com/apps) でSlack Appを作成
2. OAuth Scopesを追加：`channels:history`, `channels:read`
3. ワークスペースにインストールしてBot User OAuth Tokenを取得
4. [OpenAI Platform](https://platform.openai.com/api-keys) でAPI Keyを取得

### 3. 環境変数の設定

**セットアップヘルパーを使用（推奨）:**

```bash
# .env.exampleをコピー
cp .env.example .env

# エディタで.envを編集してトークンとAPI Keyを設定
# その後、セットアップヘルパーを実行
python scripts/setup_slack.py
```

セットアップヘルパーが以下をサポートします：
- ✅ 環境変数の検証
- ✅ 利用可能なチャンネル一覧の表示
- ✅ チャンネルID取得のヘルプ

**利用可能なチャンネル一覧を表示:**

```bash
python scripts/setup_slack.py --list-channels
```

**環境変数の検証のみ実行:**

```bash
python scripts/setup_slack.py --validate
```

### 4. データの取得とインデックス化

```bash
# Slackメッセージを取得してインデックス化
python scripts/index_messages.py
```

このスクリプトは以下を実行します：
1. 指定したチャンネルからメッセージを取得
2. OpenAI Embeddingでベクトル化
3. ChromaDBに保存

### 5. アプリの起動

```bash
streamlit run app.py
```

ブラウザで `http://localhost:8501` にアクセスしてください。

## プロジェクト構造

```
slack-app/
├── src/
│   ├── __init__.py
│   ├── config.py             # 設定・環境変数管理
│   ├── data_fetcher.py       # Slackデータ取得
│   ├── embedder.py           # ベクトル化処理
│   ├── vector_store.py       # ChromaDB操作
│   └── search.py             # 検索ロジック
├── scripts/
│   ├── setup_slack.py        # セットアップヘルパー
│   └── index_messages.py     # データインデックス化
├── docs/
│   └── slack-app-setup.md    # 詳細なセットアップガイド
├── app.py                    # Streamlitアプリ
├── .env                      # 環境変数（gitignore対象）
├── .env.example              # 環境変数のテンプレート
├── requirements.txt          # 依存ライブラリ
└── README.md
```

## 使い方

1. アプリを起動
2. 検索ボックスに自然言語で質問を入力
   - 例: "昨日の会議の議事録はどこ？"
   - 例: "プロジェクトの進捗について"
3. 検索結果から該当するメッセージを確認
4. "Slackで開く"ボタンでSlackの該当箇所にジャンプ

## トラブルシューティング

### 設定エラー

**エラー: "SLACK_BOT_TOKEN が設定されていません"**

```bash
# セットアップヘルパーで設定を検証
python scripts/setup_slack.py --validate
```

詳細は [docs/slack-app-setup.md](docs/slack-app-setup.md) のトラブルシューティングセクションを参照してください。

### ChromaDB初期化エラー

```bash
# ChromaDBディレクトリを削除して再作成
rm -rf chroma_db/
python scripts/index_messages.py
```

### 検索結果が0件

1. データがインデックス化されているか確認
   ```bash
   # データ数を確認
   python -c "from src.vector_store import VectorStore; print(VectorStore().get_collection_stats())"
   ```

2. `.env`の設定が正しいか確認
   ```bash
   python scripts/setup_slack.py --validate
   ```

3. Slack Bot Tokenの権限を確認
   - `channels:history` と `channels:read` が追加されているか

### よくある質問

**Q: どのくらいのコストがかかりますか？**

A: 主なコストはOpenAI APIの使用料金です：
- Embedding: $0.02 / 1M tokens（text-embedding-3-small）
- 1メッセージ平均50トークンとすると、1万メッセージで約$10

**Q: リアルタイムで新しいメッセージを検索できますか？**

A: 現在のMVPではバッチ処理のため、定期的に`index_messages.py`を実行する必要があります。

**Q: プライベートチャンネルやDMも検索できますか？**

A: MVPではパブリックチャンネルのみ対象です。拡張する場合は追加の権限設定が必要です。

## ライセンス

MIT License
# slack-talk-search
