# FastAPI TODO アプリケーション

FastAPIとMySQLを使用したTODOアプリケーションです。Docker Composeで簡単に環境構築・起動できます。

## 技術スタック

- **バックエンド**: FastAPI 0.119.0
- **データベース**: MySQL 8.0
- **ORM**: SQLAlchemy 2.0
- **非同期DB接続**: aiomysql
- **パッケージ管理**: Poetry
- **コンテナ化**: Docker & Docker Compose
- **Python**: 3.9

## 機能

- ✅ タスクの作成・取得・更新・削除（CRUD操作）
- ✅ タスクの完了/未完了管理
- ✅ 自動生成されるSwagger UI（API ドキュメント）
- ✅ 非同期処理による高速なデータベース操作
- ✅ Docker Composeによる簡単な環境構築

## プロジェクト構造

```
fastapi_todo/
├── api/
│   ├── __init__.py
│   ├── main.py              # FastAPIアプリケーションのエントリーポイント
│   ├── routers/             # APIルーター
│   │   ├── tasks.py         # タスク関連のエンドポイント
│   │   └── done.py          # 完了フラグ関連のエンドポイント
│   ├── schemas/             # Pydanticスキーマ（リクエスト/レスポンスモデル）
│   │   ├── task.py
│   │   └── done.py
│   ├── models/              # SQLAlchemyモデル（データベーステーブル定義）
│   │   └── task.py
│   └── cruds/               # データベース操作ロジック
│       ├── task.py
│       └── done.py
├── docker-compose.yml       # Docker Compose設定
├── Dockerfile               # Dockerイメージ定義
├── pyproject.toml           # Poetry依存関係管理
└── README.md

```

## セットアップ

### 必要な環境

- Docker
- Docker Compose

### インストール手順

1. リポジトリをクローン

```bash
git clone https://github.com/cobosekun/fastapi_tutorial.git
cd fastapi_tutorial
```

2. Dockerコンテナをビルド・起動

```bash
docker compose up --build
```

初回起動時は依存関係のインストールに時間がかかる場合があります。

3. アプリケーションが起動したら、以下のURLにアクセス

- **API**: http://localhost:8000
- **Swagger UI（APIドキュメント）**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

## API エンドポイント

### タスク管理

#### タスク一覧取得
```
GET /tasks
```

#### タスク作成
```
POST /tasks
Content-Type: application/json

{
  "title": "新しいタスク"
}
```

#### タスク更新
```
PUT /tasks/{task_id}
Content-Type: application/json

{
  "title": "更新されたタスク"
}
```

#### タスク削除
```
DELETE /tasks/{task_id}
```

### 完了フラグ管理

#### タスクを完了にする
```
PUT /tasks/{task_id}/done
```

#### タスクを未完了にする
```
DELETE /tasks/{task_id}/done
```

### その他

#### ヘルスチェック
```
GET /hello
```

## 開発

### コンテナのログを確認

```bash
docker compose logs -f demo-app
```

### コンテナに入る

```bash
docker compose exec demo-app bash
```

### データベースに接続

```bash
docker compose exec db mysql -u root demo
```

ホストマシンからの接続:
```bash
mysql -h 127.0.0.1 -P 33306 -u root demo
```

### コンテナを停止

```bash
docker compose down
```

### コンテナとボリュームを削除（データベースの内容も削除）

```bash
docker compose down -v
```

### 依存関係の追加

`pyproject.toml`を編集後、以下のコマンドで反映：

```bash
docker compose down
rm poetry.lock
docker compose up --build
```

## データベース設定

- **ホスト**: localhost
- **ポート**: 33306（ホストマシンからアクセス時）/ 3306（コンテナ内）
- **ユーザー**: root
- **パスワード**: なし
- **データベース名**: demo

## トラブルシューティング

### コンテナが起動しない場合

1. 既存のコンテナを停止・削除
```bash
docker compose down -v
```

2. `.dockervenv`ディレクトリを削除
```bash
rm -rf .dockervenv
```

3. 再ビルド
```bash
docker compose up --build
```

### `poetry.lock`の不整合エラー

```bash
rm poetry.lock
docker compose up --build
```

### ポートが既に使用されている場合

`docker-compose.yml`のポート設定を変更してください：
- `8000:8000` → `8001:8000`
- `33306:3306` → `33307:3306`

## ライセンス

MIT

## 作者

Your Name

## 参考資料

- [FastAPI 公式ドキュメント](https://fastapi.tiangolo.com/)
- [SQLAlchemy ドキュメント](https://docs.sqlalchemy.org/)
- [Docker Compose ドキュメント](https://docs.docker.com/compose/)
- [Fast API入門](https://zenn.dev/sh0nk/books/537bb028709ab9)
