# Go Portfolio

Go によるアプリケーション開発の練習・検証用リポジトリです。
（元 `portfolio` リポジトリの `golang/` を、履歴を保った状態で分離しました。AWS 構成は [`terraform`](https://github.com/r-fukuda-git/r-fukuda-terraform) に分離済みです。）

## リポジトリ構成

| パス | 内容 |
|------|------|
| `todo` | PostgreSQL 連携のタスク管理 Web アプリ（認証・HTML テンプレート・JSON API） |
| `bottleneck` | DB アクセスの比較用ミニ HTTP サーバー（クエリ方式とメモリ計測） |
| `cicd-demo` | CI/CD（`.github/workflows`）の動作確認用の最小 Go アプリ・テスト |
| `session_check` | `todo` アプリへの同時セッション生成による簡易負荷検証スクリプト |
| `healthcare` | 設計変更中の検証用スタブ（S3 → Bedrock 分析パイプラインを想定、未実装） |
| `templates` | コーディングパターンの個人メモ（関数・if 文） |

---

## 1. Todo Web アプリ（`todo`）

ブラウザ向けのタスク CRUD、サインアップ／ログイン（パスワードは bcrypt）、認証必須ルート、および `/api/tasks` の JSON API を提供する HTTP サーバーです。`docker-compose.yml` でアプリと PostgreSQL をまとめて起動できます。

### 技術スタック

- Go（モジュール名: `todo`）
- PostgreSQL（`github.com/lib/pq`）
- `github.com/joho/godotenv`、 `golang.org/x/crypto/bcrypt`
- Docker / Docker Compose

### 環境変数（`.env`）

アプリは `godotenv` で `.env` を読みます。Compose で動かす場合の例:

- `DB_HOST` … DB サービス名（Compose 内では `db`）
- `DB_PORT` … `5432`
- `DB_USER` / `DB_PASSWORD` … `docker-compose.yml` の `POSTGRES_*` と一致させる
- `DB_NAME` … 利用するデータベース名

初回スキーマ・サンプルデータは `init/init.sql` がコンテナ起動時に流れます。

### 実行例

リポジトリルートから:

```bash
cd todo
# .env を用意（上記変数を設定）
docker compose up --build
```

ブラウザではホストの **8082**（`8082:8080` のマッピング）にアクセスします。

ローカルで `go run` する場合は、PostgreSQL を別途起動し、同じ変数を設定したうえで `cmd` からビルド・実行してください（作業ディレクトリによってテンプレートパスが変わる点に注意）。

```bash
cd todo
go mod tidy
go run ./cmd/main.go ./cmd/models.go
```

補助パッケージ `local/` には、メモリ上のタスク一覧など、開発用のローカル実装が含まれます。

---

## 2. Bottleneck 検証（`bottleneck`）

`COUNT` 集計と、大量行をスキャンする方式を切り替えて比較する小さな HTTP サーバーです。ルートは `?type=old` で旧方式、省略時は新方式です。レイテンシログとメモリ使用量のログを出します。

### 実行例

PostgreSQL に `tasks` テーブル等がある前提で、Todo アプリと同様の DB 接続環境変数を `.env` に設定します。

```bash
cd bottleneck
go mod tidy
go run .
```

既定では `:8080` で待ち受けます（Todo アプリと同時起動する場合はポートの競合に注意）。

---

## CI/CD

`.github/workflows` は `dev` ブランチでのテスト・ビルド（`dev-ci.yml`）と、`main` ブランチでの ECR push・ECS デプロイ（`main-cd.yml`）を行います。対象の Go モジュールは `.github/ci-paths.env` の `GO_MODULE_PATH` で切り替えます（現状 `cicd-demo`）。デプロイ先の AWS 構成（ECS/ECR 等）は `terraform` リポジトリ側で管理しています。

---

## 今後の伸ばしどころ

- Todo アプリのテスト整備
- `healthcare` の設計確定・実装着手
