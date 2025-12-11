# 📘 開発ガイドライン

[PROJECT_NAME] プロジェクトの開発方針、標準、プロセスを定義するドキュメントです。
すべての開発者はこのガイドラインに従って開発を進めてください。

## 🤖 1. AI 駆動開発の方針

### 1.1 基本原則

- **人間は手を動かさない**: コード開発とレビューは AI（ClaudeCode, Cursor）が主体
- **人間の役割**: 要件定義、設計判断、最終レビューに専念
- **ドキュメント駆動**: すべての開発はドキュメントを基準に実施

### 1.2 開発フロー

#### 🚨 重要: 作業開始前のブランチ確認

すべての開発・ドキュメント作成作業の前に、以下の手順を必ず実行してください：

1. **現在のブランチを確認**: `git branch --show-current`
2. **main ブランチの場合**: 必ず新しいブランチを作成してから作業開始
3. **main 以外のブランチの場合**: そのブランチで作業してよいか確認

**AI ツール（Claude Code、Cursor 等）への作業依頼時も、必ず main ブランチ以外で作業するよう指示してください。**

```mermaid
graph LR
    A[ブランチ確認] --> B[要件定義]
    B --> C[ドキュメント作成/更新]
    C --> D[AI開発実装]
    D --> E[PR作成]
    E --> F[AIレビュー]
    F --> G[人間レビュー]
    G --> H[マージ]
    G --> C
```

### 1.3 CLAUDE.md の役割

- ClaudeCode が初期に読み込む設定ファイル
- プロジェクト概要とドキュメント参照先を記載
- 詳細は documents ディレクトリに配置し、CLAUDE.md は参照のみ

### 1.4 ドキュメント更新ポリシー

- 機能追加・変更時は先にドキュメントを更新
- 実装はドキュメントに基づいて実施
- フィードバックはドキュメントに反映

## 📁 2. リポジトリ構造

### 2.1 モノレポ構成

```
[PROJECT_NAME]/
├── backend/          # Spring Bootバックエンド
├── frontend/         # Next.jsフロントエンド
├── documents/        # プロジェクトドキュメント
├── .claude/          # ClaudeCode設定
├── .github/          # GitHub Actions設定
├── docker-compose.yml
└── CLAUDE.md        # AI初期読み込みファイル
```

### 2.2 構成のメリット

- フロントエンド・バックエンドの一元管理
- 共通設定の共有が容易
- PR レビューで全体の整合性を確認可能
- デプロイの同期が取りやすい














## 🛠️ 開発コマンド

### ⚠️ 重要: CI環境と同じコマンドで検証する

**ローカルとCI環境でコマンドが異なると、ローカルで成功してもCIで失敗する問題が発生します。**
**プッシュ前は必ずCI環境と同じコマンドで検証してください。**

### バックエンド

| コマンド                               | 説明                                                   | CI環境 |
| -------------------------------------- | ------------------------------------------------------ | ------ |
| `./gradlew bootRun`                    | 開発サーバー起動                                       | -      |
| `./gradlew build`                      | ビルド                                                 | ✅     |
| `./gradlew test`                       | テスト実行                                             | ✅     |
| `./gradlew check`                      | Lint + テスト実行                                      | ✅     |
| `./gradlew testWithCoverage`           | テスト実行 + カバレッジレポート生成                    | -      |
| `./gradlew jacocoTestCoverageVerification` | カバレッジ閾値チェック                             | ✅     |
| `./gradlew fullCheck`                  | **Lint + テスト + カバレッジ（プッシュ前必須）**       | ✅     |
| `./gradlew checkstyleMain`             | Checkstyle実行（mainソース）                           | ✅     |
| `./gradlew checkstyleTest`             | Checkstyle実行（testソース）                           | ✅     |
| `./gradlew clean`                      | ビルドファイル削除                                     | -      |

### フロントエンド

| コマンド                | 説明                                   | CI環境 | 備考                                           |
| ----------------------- | -------------------------------------- | ------ | ---------------------------------------------- |
| `pnpm dev`              | 開発サーバー起動（ホットリロード対応） | -      |                                                |
| `pnpm build`            | 本番ビルド                             | ✅     | CIと同じ環境変数を設定                         |
| `pnpm start`            | 本番サーバー起動                       | -      |                                                |
| `pnpm lint`             | Next.js Lint 実行                      | -      |                                                |
| `pnpm run lint:check`   | **Biomeで厳密なlintチェック（必須）** | ✅     | **自動修正なし。CIと完全に同じ動作**           |
| `pnpm lint:fix`         | Biome で自動修正付きlint               | -      | 開発中のみ使用。プッシュ前は`lint:check`で確認 |
| `pnpm format`           | Biome でコードフォーマット             | -      |                                                |
| `pnpm test`             | Vitest でテスト実行（watch mode）      | -      |                                                |
| `pnpm run test:ci`      | **Vitest でテスト実行（必須）**        | ✅     | **watchなしで全テスト実行。CIと同じ**          |
| `pnpm test:ui`          | Vitest UI でテスト実行                 | -      |                                                |
| `pnpm test:coverage`    | カバレッジレポート生成                 | -      |                                                |

### 🚨 プッシュ前の必須チェックリスト

**以下のコマンドを実行してすべて成功することを確認してから`git push`してください：**

#### フロントエンド
```bash
cd frontend
pnpm install --frozen-lockfile  # 依存関係のインストール（CI環境と同じ）
pnpm run lint:check             # Lintチェック（自動修正なし）
pnpm run test:ci                # テスト実行（watch modeなし）
pnpm run build                  # ビルド確認
```

#### バックエンド
```bash
cd backend
./gradlew fullCheck             # Lint + テスト + カバレッジ（推奨）
# または個別に実行
./gradlew check                 # Lint + テスト実行
./gradlew jacocoTestCoverageVerification  # カバレッジ閾値チェック
./gradlew build -x test         # ビルド確認（テストスキップ）
```

### ローカルとCI環境の違いによる問題例

#### ❌ 問題のある開発フロー
```bash
# ローカルで自動修正付きlintを実行
pnpm lint:fix

# テストをwatch modeで実行
pnpm test

# プッシュ
git push

# → CIで失敗！
# - lint:checkで行が長すぎるとエラー
# - test:ciで予期しないエラー
```

#### ✅ 正しい開発フロー
```bash
# 開発中は自動修正を使用
pnpm lint:fix

# プッシュ前にCI環境と同じコマンドで検証
pnpm run lint:check  # 自動修正なしでチェック
pnpm run test:ci     # watch modeなしで全テスト実行
pnpm run build       # ビルド確認

# すべて成功したらプッシュ
git push
```

### Docker

| コマンド                 | 説明            |
| ------------------------ | --------------- |
| `docker-compose up -d`   | PostgreSQL 起動 |
| `docker-compose down`    | PostgreSQL 停止 |
| `docker-compose logs -f` | ログ確認        |

## 🔍 Lintツール

### バックエンド（Java）

プロジェクトでは以下のLintツールを導入しています：

#### 1. Checkstyle
- **目的**: Javaコーディング規約の自動チェック
- **設定**: `backend/config/checkstyle/checkstyle.xml`（Google Java Styleベース）
- **検出項目**:
  - 未使用インポート
  - インポート順序違反
  - 命名規則違反
  - ファイル末尾の改行なし
  - コーディングスタイル違反
  - 循環的複雑度（15まで）
  - 行の長さ（120文字まで）

#### 2. SpotBugs（設定調整中）
- **目的**: バイトコードレベルでの潜在的バグ検出
- **設定**: `backend/config/spotbugs/spotbugs-exclude.xml`
- **検出項目**:
  - null参照の可能性
  - リソースリーク
  - セキュリティ脆弱性
  - マルチスレッディング問題

#### 実行方法

```bash
cd backend

# すべてのLintとテストを実行（推奨）
./gradlew check

# Checkstyleのみ実行
./gradlew checkstyleMain checkstyleTest

# レポート確認
open build/reports/checkstyle/main.html
```

#### Lintエラー対応の優先順位

現在のコードベースで約2,400件のLintエラーが検出されています。
以下の優先順位で段階的に修正していく方針です：

1. **優先度高**（デグレーションリスクあり）
   - UnusedImports（未使用インポート）
   - AvoidStarImport（ワイルドカードインポート）
   - NewlineAtEndOfFile（ファイル末尾の改行）

2. **優先度中**（スタイル改善）
   - ImportOrder（インポート順序）
   - LineLength（行の長さ）
   - CyclomaticComplexity（複雑度）

3. **優先度低**（量が多い、別タスクで対応）
   - FinalLocalVariable（final修飾子）
   - RightCurly（中括弧スタイル）

### フロントエンド（TypeScript/React）

- **Biome**: TypeScript/JSXのLintとフォーマット
- **実行**: `pnpm run lint:check`（CI環境と同じ）
- **設定**: `frontend/biome.json`

### CI/CDでの自動チェック

GitHub ActionsのCI/CDパイプラインでは、PR作成時とmainブランチへのプッシュ時に自動的に以下が実行されます：

#### バックエンド
1. **Checkstyle** - コーディング規約チェック
2. **テスト** - 単体テスト実行
3. **ビルド** - JARファイル作成

#### フロントエンド
1. **Biome Lint** - TypeScript/JSXのLintチェック
2. **テスト** - Vitestでのテスト実行
3. **ビルド** - Next.jsビルド

**設定ファイル**: `.github/workflows/ci.yml`

**レポート確認**:
- CIが失敗した場合、GitHub ActionsのArtifactsから以下をダウンロード可能:
  - `checkstyle-reports` - Checkstyleレポート（HTML/XML）
  - `test-results` - テスト結果
  - `coverage-report` - カバレッジレポート

## 📝 開発ワークフロー

### 1. 機能開発の流れ

1. **現在のブランチを確認**（`git branch --show-current`）
2. **main ブランチの場合は新しいブランチを作成**（`git checkout -b feature/機能名`）
3. **GitHub CLI 認証の確認**（初回のみ）
   - `gh auth status` で project スコープがあることを確認
   - 設定方法は[前提条件](#前提条件)の GitHub CLI 設定を参照
4. **Issue を作成**（PR 作成前の必須要件）
   ```bash
   gh issue create --title "機能名" --body "詳細説明" --project "[PROJECT_NAME]"
   ```
   - GitHub CLI を使用して Issue とプロジェクト割り当てを同時実行
   - Issue 内容は PR の概要と同等の情報を記載
   - 作成された Issue 番号をブランチ名の末尾に含める（例：`feature/user-auth-123`）
5. 機能仕様書を確認（`documents/features/`）
6. フロントエンド/バックエンド同時開発
7. テストを書きながら実装
8. ローカルで動作確認
9. PR を作成（自動で Issue リンクが設定される）

### 2. ホットリロード

- **フロントエンド**: ファイル保存時に自動リロード
- **バックエンド**: Spring Boot DevTools で自動再起動

### 3. デバッグ

- **フロントエンド**: ブラウザの DevTools を使用
- **バックエンド**: IDE のデバッガーを使用（ポート 5005）

## 🌿 3. ブランチ戦略（GitHub Flow）

### 3.1 基本ルール

#### 🚨🚨🚨 作業前の必須確認フロー 🚨🚨🚨

> **⚠️ 重要: すべての作業（コード開発・ドキュメント作成）の前に必ず実行してください**

##### ✅ 必須チェックリスト

1. **現在のブランチを確認**

   ```bash
   git branch --show-current
   ```

2. **ブランチ判定と対応**

   - **❌ main ブランチの場合**: 直接作業は絶対禁止
     ```bash
     # 必ず新しいブランチを作成
     git checkout -b [ブランチタイプ]/[作業内容]-[Issue番号]
     ```
   - **✅ main 以外のブランチの場合**: 作業内容とブランチ名が一致しているか確認してから作業

3. **AI ツールへの指示（重要）**
   - **必ず最初にブランチ確認を指示する**
   - **main ブランチでの直接作業は絶対に避けるよう明示的に伝える**
   - **Issue 番号をブランチ名に含めることを確認する**

#### 基本方針

- **main**: 常にデプロイ可能な状態を維持（直接の変更は禁止）
- **feature branches**: 機能開発は必ずブランチを作成

### 3.2 ブランチ命名規則

#### 基本形式

```
[タイプ]/[作業内容]-[Issue番号]
```

#### タイプ一覧

- `feature/` - 新機能開発
- `fix/` - バグ修正
- `docs/` - ドキュメント更新
- `refactor/` - リファクタリング
- `test/` - テスト追加・修正

#### 重要なルール

- **Issue 番号必須**: ブランチ名に Issue 番号を含める（末尾推奨）
- **kebab-case**: ハイフン区切りの小文字で記述
- **自動リンク**: PR 作成時にブランチ名から Issue 番号を自動検出してリンク

### 3.3 PR 作成とレビュー

1. 意味のある単位でコミット
2. PR テンプレートに従って記載
3. GitHub Actions で AI レビュー自動実行
4. 人間による最終レビュー
5. main ブランチへマージ

## 4. API 設計原則（RESTful）

### 4.1 基本原則

- リソース中心の設計
- HTTP メソッドの適切な使用
- ステートレスな通信
- 統一されたインターフェース

### 4.2 エンドポイント命名規則

```
GET    /api/v1/resources          # リソース一覧取得
GET    /api/v1/resources/{id}     # 単一リソース取得
POST   /api/v1/resources          # リソース作成（新規のみ）
PUT    /api/v1/resources/{id}     # リソース全体更新
PATCH  /api/v1/resources/{id}     # リソース部分更新
DELETE /api/v1/resources/{id}     # リソース削除
```

**設計方針**:

- POST は新規作成専用（ID 指定不可）
- 更新は PUT（全体）または PATCH（部分）を使用
- HTTP メソッドの意味論的な正しさを保持

### 4.3 命名規則

- リソース名は**複数形**を使用（users, videos, channels）
- kebab-case を使用（youtube-channels）
- 動詞は使用しない（×/getUsers → ○/users）

### 4.4 レスポンス形式

- **形式**: JSON
- **Content-Type**: `application/json`
- 詳細な形式は各機能で定義

### 4.5 バージョニング

- URL パスにバージョンを含める（/api/v1/）
- 大きな変更時のみバージョンアップ
- 古いバージョンは一定期間サポート

## 5. 非同期・並列処理設計

### 5.1 基本方針

- **I/O bound処理**: 外部API呼び出し（YouTube API、Gemini API等）は非同期並列処理を活用
- **制御可能なスレッドプール**: `parallelStream()`は避け、カスタムエグゼキュータで制御
- **タイムアウト設定**: データ量に応じた動的タイムアウト計算
- **リトライ戦略**: Spring Retryによる自動リトライ（指数バックオフ）

### 5.2 YouTube API専用エグゼキュータ

**実装クラス**: `product.config.async.AsyncConfiguration`

**スレッドプール設定**:
- コアスレッド数: 4
- 最大スレッド数: 8
- キュー容量: 100
- スレッド名: `youtube-api-{N}`

**設定ファイル**: `application.yml` (`app.async.youtube-executor`)

### 5.3 タイムアウト設計

**動的タイムアウト計算式**:
```
タイムアウト秒数 = min(基本秒数 + (項目数 × 追加秒数/項目), 最大秒数)
```

**デフォルト値**:
- 基本タイムアウト: 10秒
- 追加タイムアウト: 0.1秒/項目
- 最大タイムアウト: 60秒

### 5.4 Spring Retry設定

**リトライ対象**: 外部API呼び出し失敗時
**最大試行回数**: 3回
**バックオフ戦略**: 指数バックオフ（初期1秒、係数2.0、最大10秒）

**アノテーション使用例**:
```java
@Retryable(
  maxAttempts = 3,
  backoff = @Backoff(delay = 1000, multiplier = 2.0, maxDelay = 10000)
)
public void callYouTubeApi() {
  // API呼び出し処理
}
```

## 6. データベース設計原則

### 6.1 基本方針

- 第 3 正規形を基本とし、パフォーマンスを考慮して適切に非正規化
- 将来の拡張性を考慮した設計
- 外部キー制約の適切な使用

### 6.2 命名規則

- テーブル名：複数形の snake_case（users, video_analytics）
- カラム名：snake_case（user_name, created_at）
- 主キー：`id`（UUID or BIGSERIAL）
- 外部キー：`[参照テーブル単数]_id`（user_id, channel_id）

### 6.3 必須カラム

```sql
id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
updated_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
deleted_at  TIMESTAMP  -- 論理削除用
```

### 6.4 Flyway マイグレーション管理

#### 基本ルール

- **マイグレーションファイル命名規則**: `V{連番}__{説明}.sql`
  - 例: `V001__initial_schema.sql`, `V002__add_token_index.sql`
- **連番は必ず昇順**: バージョン番号は連続している必要がある
- **一度実行されたマイグレーションは変更・削除禁止**

#### PR作成前の必須確認手順

🚨 **バージョン不整合を防ぐため、以下の手順を必ず実行してください**

1. **mainブランチの最新状態を取得**
   ```bash
   git pull origin main
   ```

2. **最新のマイグレーションバージョンを確認**
   ```bash
   ls backend/src/main/resources/db/migration/
   ```
   - 最後のファイル名から連番を確認（例: V009なら次はV010）

3. **自分のマイグレーションファイルのバージョン番号を確認**
   - 自分の番号 > mainの最新番号 であることを確認
   - 重複している場合は次のステップで修正

4. **バージョン番号が重複している場合は採番し直す**
   ```bash
   # 例: V005からV010に変更
   mv backend/src/main/resources/db/migration/V005__my_migration.sql \
      backend/src/main/resources/db/migration/V010__my_migration.sql

   git add .
   git commit -m "fix: FlywayマイグレーションバージョンをV010に変更（mainとの競合回避）"
   ```

#### マージ前の再確認

- PRマージ前に**再度mainの最新状態を確認**
- 他のPRが先にマージされていないかチェック
- マージ直前にバージョン重複が発見された場合は、再度番号を振り直す

#### 複数PR同時マージ時の注意

- 同時に複数のPRでマイグレーションファイルを追加する場合、**先にマージされたものが優先**
- 後からマージするPRは番号を振り直す必要がある
- マージ競合が発生しやすいため、レビュー速度を意識する

#### 禁止事項

- ❌ 既に実行済みのマイグレーションファイルを変更・削除
- ❌ mainブランチの確認なしにマイグレーションファイルを作成
- ❌ バージョン番号の欠番（V001, V002, V005のようにV003, V004が欠けている状態）

### 6.5 インデックス設計

- 主キー、外部キーには自動でインデックス
- WHERE 句で頻繁に使用するカラムにインデックス
- 複合インデックスは左端のカラムから使用頻度順

### 6.6 ID 設計

- **UUID**: 分散システム、外部公開 API で使用
- **連番 ID**: 内部参照、パフォーマンス重視の場合

## 7. エラーハンドリング設計

### 7.1 エラーコード命名規則

```
[機能]_[エラー種別]_[詳細]

例：
USER_VALIDATION_EMAIL_INVALID     # ユーザー機能・バリデーション・メール不正
USER_NOT_FOUND                    # ユーザー機能・未発見
AUTH_TOKEN_EXPIRED                # 認証機能・トークン期限切れ
PAYMENT_INSUFFICIENT_BALANCE      # 決済機能・残高不足
YOUTUBE_API_QUOTA_EXCEEDED        # YouTube API・クォータ超過
```

### エラーコード管理ルール

- **新規エラーコードを実装したら必ず[エラーコード一覧](error-codes.md)に追記する**
- エラーコードの重複を防ぐため、実装前に一覧を確認
- フロントエンド・バックエンド間でエラーコードを共有

### 7.2 エラーレスポンス形式

```json
{
  "error": {
    "code": "USER_VALIDATION_EMAIL_INVALID",
    "message": "メールアドレスの形式が正しくありません",
    "details": {
      "field": "email",
      "value": "invalid-email"
    }
  },
  "timestamp": "2025-01-08T10:00:00Z"
}
```

### 7.3 HTTP ステータスコードとの連携

- **200 OK**: 成功
- **201 Created**: リソース作成成功
- **204 No Content**: 削除成功
- **400 Bad Request**: バリデーションエラー、不正なリクエスト
- **401 Unauthorized**: 認証エラー
- **403 Forbidden**: 権限エラー
- **404 Not Found**: リソースが存在しない
- **409 Conflict**: 競合（重複登録など）
- **422 Unprocessable Entity**: ビジネスロジックエラー
- **500 Internal Server Error**: システムエラー
- **503 Service Unavailable**: 外部サービス連携エラー

エラーコードと HTTP ステータスコードを組み合わせることで、エラーの種類と詳細を明確に伝達

## 8. ログ設計

### 8.1 ログレベル

- **ERROR**: システムエラー、予期しない例外、サービス停止につながる問題
- **WARN**: 回復可能なエラー、非推奨機能の使用、リトライ処理
- **INFO**: 重要な業務イベント（ログイン、決済、データ更新）
- **DEBUG**: デバッグ情報、処理の詳細フロー（開発・ステージング環境）
- **TRACE**: 詳細なデバッグ情報、変数の値（開発環境のみ）

### 8.2 ログフォーマット（Datadog 用）

#### 基本フォーマット

```
timestamp=2025-01-08T10:00:00.123Z level=INFO service=[PROJECT_NAME_LOWER]-api env=production trace_id=550e8400 span_id=e29b41d4 user_id=user123 message="User login successful" duration_ms=150 method=POST path=/api/v1/auth/login status_code=200
```

#### Key-Value 形式の標準フィールド

- `timestamp`: ISO 8601 形式のタイムスタンプ
- `level`: ログレベル（ERROR/WARN/INFO/DEBUG/TRACE）
- `service`: サービス名（[PROJECT_NAME_LOWER]-api/[PROJECT_NAME_LOWER]-web）
- `env`: 環境（production/staging/development）
- `trace_id`: リクエスト全体のトレース ID
- `span_id`: 個別処理のスパン ID
- `user_id`: ユーザー識別子（ログイン時のみ）
- `message`: ログメッセージ
- `duration_ms`: 処理時間（ミリ秒）

### 8.3 Datadog 連携設計

#### APM 連携

```java
// バックエンド例（Spring Boot）
@RestController
@Slf4j
public class UserController {
    @PostMapping("/users")
    public User createUser(@RequestBody User user) {
        MDC.put("trace_id", getTraceId());
        MDC.put("user_id", user.getId());

        log.info("message=\"Creating user\" email={}", user.getEmail());
        // 処理

        log.info("message=\"User created\" duration_ms={}", duration);
        return user;
    }
}
```

#### カスタムメトリクス

- `api.request.count`: API リクエスト数
- `api.request.duration`: レスポンスタイム
- `api.error.rate`: エラー率
- `business.payment.amount`: 決済金額
- `youtube.api.quota.usage`: YouTube API クォータ使用量

### 7.4 YouTube API メトリクス収集（Micrometer + Prometheus）

本プロジェクトでは、YouTube API呼び出しのパフォーマンス監視とキャッシュ効率の可視化のため、
Micrometer + Prometheusによるメトリクス収集を実装しています。

**実装クラス**: `product.log.aspect.YouTubeApiMetricsAspect`

**収集メトリクス**:
- `youtube.api.execution.time` - API実行時間（Timer）
  - タグ: service, method, success, error_type
- `youtube.api.call.count` - API呼び出し回数（Counter）
  - タグ: service, method, success, error_type

**Actuatorエンドポイント**:
- `/actuator/prometheus` - Prometheusメトリクスエクスポート（管理者のみ）
- `/actuator/metrics/**` - メトリクス詳細（管理者のみ）
- `/actuator/health` - ヘルスチェック（公開）

**Grafana可視化**:
- メトリクスはPrometheusで収集され、Grafanaダッシュボードで可視化可能
- YouTube API呼び出し頻度、成功率、エラー傾向の分析に活用

**備考**:
- キャッシュヒット率計測機能（`youtube.api.cache`）は削除されました
- キャッシュ統計は Actuator の `/actuator/metrics/cache.gets` および `/actuator/metrics/cache.puts` を活用してください

### 7.5 ログ出力方針

#### 出力すべき情報

- API リクエスト/レスポンス（ボディは要約のみ）
- 認証・認可の成功/失敗
- データベースの CRUD 操作
- 外部 API 呼び出しと結果
- ビジネスロジックの重要な分岐
- エラーとスタックトレース（ERROR レベルのみ）

#### 出力してはいけない情報

- パスワード、API キー、トークン
- クレジットカード番号
- 個人情報（必要な場合はマスキング）
- リクエスト/レスポンスの完全なボディ

### 7.5 Datadog 設定

#### ログパイプライン

1. **パース処理**: Key-Value 形式を自動パース
2. **リマッピング**: 標準フィールドを Datadog の予約フィールドにマップ
3. **エンリッチメント**: GeoIP、User-Agent 解析
4. **フィルタリング**: 機密情報の除外

#### ファセット設定

- `@level`: ログレベルでフィルタ
- `@service`: サービス別に分類
- `@env`: 環境別に分類
- `@user_id`: ユーザー別の追跡
- `@error.code`: エラーコード別の集計
- `@duration_ms`: パフォーマンス分析

#### アラート設定

- ERROR レベルログの急増
- 特定エラーコードの頻発
- レスポンスタイム劣化
- 外部 API 連携エラー

### 7.6 ログ保持期間

- **本番環境**: 30 日間（Datadog に転送、以降はアーカイブ）
- **ステージング環境**: 14 日間
- **開発環境**: 7 日間

## 🧪 8. テスト戦略

### 8.1 テストピラミッド

```
     E2E Tests      (10%)
   /            \
  Integration     (20%)
 /   Tests        \
Unit Tests         (70%)
```

### 8.2 テストカバレッジ目標

#### バックエンド（JaCoCo）

- **命令カバレッジ**: 80%以上（必須）
- **分岐カバレッジ**: 75%以上（必須）
- **クラスカバレッジ**: 90%以上（必須）
- **Service層**: 90%以上（必須）

**除外対象**:
- エンティティクラス（`product.entity.*`）
- DTOクラス（`product.dto.*`）
- 設定クラス（`product.config.*`）
- メインメソッド（`Application.class`）

**カバレッジレポート確認方法**:
```bash
cd backend
./gradlew testWithCoverage        # テスト + レポート生成
open build/reports/jacoco/test/html/index.html  # HTMLレポート表示
./gradlew jacocoTestCoverageVerification  # 閾値チェック
```

#### フロントエンド（Vitest）

- **全体**: 70%以上（推奨）
- **主要コンポーネント**: 80%以上（推奨）
- **ビジネスロジック**: 90%以上（推奨）

**カバレッジレポート確認方法**:
```bash
cd frontend
pnpm run test:coverage
open coverage/index.html
```

### 8.2.1 テストカバレッジ管理

#### カバレッジレポートツール

**バックエンド**: JaCoCo
- **レポート形式**: HTML（ローカル確認用）、XML（CI用）
- **レポート生成**: `./gradlew testWithCoverage`
- **レポート場所**: `backend/build/reports/jacoco/test/html/index.html`

**フロントエンド**: Vitest Coverage (v8)
- **レポート形式**: HTML、JSON、Text
- **レポート生成**: `pnpm run test:coverage`
- **レポート場所**: `frontend/coverage/index.html`

#### カバレッジ閾値

**バックエンド（JaCoCo）**:
- **命令カバレッジ**: 80%以上（必須）
- **分岐カバレッジ**: 75%以上（必須）
- **クラスカバレッジ**: 90%以上（必須）
- **Service層**: 90%以上（最重要）

**除外対象**:
- `product.entity.*` - エンティティクラス
- `product.dto.*` - DTOクラス
- `product.config.*` - 設定クラス
- `Application.class` - メインメソッド

**フロントエンド（Vitest）**:
- **Lines**: 80%以上
- **Functions**: 80%以上
- **Branches**: 75%以上
- **Statements**: 80%以上

#### CI/CDでの自動チェック

**プッシュ時**:
- GitHub Actionsで自動的にカバレッジ閾値をチェック
- 閾値を下回る場合、CIビルドが失敗

**Artifactsダウンロード**:
- `checkstyle-reports` - Checkstyleレポート（HTML/XML）
- `test-results` - テスト結果
- `coverage-report` - カバレッジレポート

#### ローカル確認方法

**バックエンド**:
```bash
cd backend
./gradlew testWithCoverage
open build/reports/jacoco/test/html/index.html

# カバレッジ閾値チェック
./gradlew jacocoTestCoverageVerification

# フルチェック（Lint + テスト + カバレッジ）
./gradlew fullCheck
```

**フロントエンド**:
```bash
cd frontend
pnpm run test:coverage
open coverage/index.html

# CI環境と同じテスト実行
pnpm run test:ci
```

#### プッシュ前チェックリスト

**必須手順**（CIと同じコマンドで検証）:
```bash
# バックエンド
cd backend
./gradlew fullCheck  # Lint + テスト + カバレッジ

# フロントエンド
cd frontend
pnpm run lint:check  # Lint（自動修正なし）
pnpm run test:ci     # テスト（watch modeなし）
pnpm run test:coverage  # カバレッジ確認
pnpm run build       # ビルド確認
```

**カバレッジ閾値未達の対処**:
- テスト仕様書に基づき、不足しているテストケースを追加
- 仕様ベーステストの原則に従い、実装依存テストを避ける
- Phase 1-3で策定したテスト観点を参照

### 8.3 単体テスト

#### テストツールの選定理由

##### フロントエンド: Vitest + MSW

- **Vitest 採用理由**:

  - Vite ベースで高速な実行（Jest と比較して 2-3 倍高速）
  - Next.js/Vite プロジェクトとの親和性
  - Jest の API と互換性があり、移行コストが低い
  - TypeScript のネイティブサポート

- **MSW 採用理由**:
  - 実際の fetch/axios をネットワークレベルでインターセプト
  - API レスポンスの型安全性を保証
  - 開発サーバーとテスト環境で同じモック定義を共有可能
  - REST と GraphQL 両方に対応

##### MSW の実装例

```typescript
// mocks/handlers.ts
import { rest } from "msw";

export const handlers = [
  rest.get("/api/v1/users/:id", (req, res, ctx) => {
    return res(
      ctx.status(200),
      ctx.json({
        id: req.params.id,
        name: "テストユーザー",
        email: "test@example.com",
      })
    );
  }),
];

// テストファイル内での使用
import { server } from "@/mocks/server";
import { render, screen } from "@testing-library/react";
import { UserProfile } from "./UserProfile";

describe("UserProfile", () => {
  it("ユーザー情報を表示する", async () => {
    render(<UserProfile userId="123" />);

    // MSWがAPIコールを自動的にインターセプト
    expect(await screen.findByText("テストユーザー")).toBeInTheDocument();
  });
});
```

#### バックエンド（Java/Spring Boot）

- **テストクラス構成**: 1 クラス = 1 テストクラス（JUnit 5 標準）
- **命名規則**: `XxxTest.java`（対象クラス名 + Test）
- **テストメソッド命名**: 日本語で記述

```java
@Test
void ユーザー登録時にメールアドレスが重複している場合は例外を投げる() {
    // given
    User existingUser = new User("test@example.com");
    when(userRepository.findByEmail(anyString())).thenReturn(Optional.of(existingUser));

    // when & then
    assertThrows(DuplicateEmailException.class,
        () -> userService.createUser(new User("test@example.com")));
}
```

- **モック**: Mockito を使用して依存を排除
- **DB テスト**: `@MybatisTest`で Mapper 層をテスト
- **API テスト**: `@WebMvcTest`で Controller 層をテスト
- **カバー範囲**:
  - Service 層のビジネスロジック
  - Mapper 層のカスタム SQL
  - Controller 層のリクエスト/レスポンス
  - Utility クラスの全メソッド

#### フロントエンド（TypeScript/Next.js）

- **テストファイル構成**: コンポーネント単位
- **命名規則**: `Xxx.test.tsx`（対象コンポーネント名 + .test）または `Xxx.spec.tsx`
- **テストフレームワーク**: Vitest + Testing Library
  - **Vitest**: 高速な Vite ベースのテストランナー（Jest の API と互換性あり）
  - **Testing Library**: React Testing Library、user-event 等を含む
- **カバー範囲**:
  - コンポーネントのレンダリング
  - ユーザーインタラクション
  - カスタムフック
  - ユーティリティ関数
- **API モック**: MSW（Mock Service Worker）を使用
  - 実際のネットワークレイヤーでインターセプト
  - 開発環境とテスト環境で同じモック定義を共有
  - TypeScript による型安全なモック定義

### 8.4 結合テスト

- **フロント・バック連携**: 実際の API を呼び出してテスト
- **シナリオテスト**: 主要な業務フローを確認
- **外部 API 連携**: モック化して安定性を確保
- **テスト環境**: Docker で環境を統一

### 8.5 E2E テスト

- **テストフレームワーク**: Playwright or Cypress
- **対象シナリオ**:
  - ユーザー登録・ログイン
  - 主要機能の基本フロー
  - 決済プロセス
- **実行タイミング**: ステージング環境デプロイ後
- **注意点**: 実行時間を考慮して最小限に

### 8.6 テストデータ管理

- **Fixture**: 一貫性のあるテストデータを準備
- **データリセット**: テスト毎に初期状態に戻す
- **シードデータ**: 開発・テスト用の基本データを用意
- **本番データ**: 絶対に使用しない

## 🚀 9. デプロイメントパイプライン

### 9.1 環境構成

```
開発環境 (local) → ステージング環境 (staging) → 本番環境 (production)
```

- **インフラ**: Render（PaaS）を使用
- **環境分離**: 各環境で独立したリソース

### 9.2 CI/CD フロー（GitHub Actions）

#### PR 作成時

```yaml
1. コード品質チェック（Lint, Format）
2. 単体テスト実行
3. 結合テスト実行
4. カバレッジレポート生成
5. AIレビュー実行
```

#### main ブランチマージ時

```yaml
1. ビルド実行
2. ステージング環境へ自動デプロイ
3. E2Eテスト実行
4. 本番デプロイ承認待ち
5. 手動承認後、本番環境へデプロイ
```

### 9.3 環境変数管理

- **サンプルファイル**: `.env.example`をリポジトリに含める
- **実環境設定**: `.env`ファイル（Gitignore 対象）
- **機密情報**: GitHub Secrets で管理
- **Render 設定**: 環境変数は Render のダッシュボードで設定

#### .env.example

```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# API Keys
YOUTUBE_API_KEY=your_youtube_api_key
GEMINI_API_KEY=your_gemini_api_key
STRIPE_API_KEY=your_stripe_api_key

# Application
NODE_ENV=development
PORT=3000
```

### 9.4 監視設計（Render + Datadog）

#### Datadog 連携設定

- **APM エージェント**: アプリケーションに Datadog APM エージェントを組み込み
- **ログ転送**: Render のログを Datadog Log Management に転送
- **メトリクス収集**: カスタムメトリクスを Datadog に送信
- **環境変数**: `DD_API_KEY`, `DD_APP_KEY`, `DD_ENV`, `DD_SERVICE`

#### 監視項目

- **アプリケーションパフォーマンス**: Datadog APM でトレース
- **ログ分析**: Datadog Log Management で集計・分析
- **インフラメトリクス**: CPU、メモリ、ディスク I/O
- **ビジネスメトリクス**: 決済額、ユーザー数、API 使用量

#### アラート設定（Datadog Monitor）

- **エラー率**: 5 分間で 5%を超えた場合
- **レスポンスタイム**: p95 が 1 秒を超えた場合
- **外部 API 障害**: YouTube API、Stripe API の連続失敗
- **通知先**: Slack（#alerts チャンネル）、PagerDuty

### 9.5 デプロイ戦略

#### ステージング環境

- main ブランチへのマージで自動デプロイ
- 本番環境と同等の構成
- テストデータで動作確認

#### 本番環境

- 手動承認後にデプロイ
- ゼロダウンタイムデプロイ（Render の機能を活用）
- デプロイ後の動作確認必須

### 9.6 ロールバック戦略

- **Git リバート**: 問題のあるコミットを revert
- **再デプロイ**: Render で前のバージョンを再デプロイ
- **データベース**: マイグレーションは後方互換性を保つ
- **手順書**: ロールバック手順を文書化

### 9.7 災害復旧計画

- **バックアップ**: データベースの定期バックアップ
- **復旧手順**: 障害時の復旧手順書を準備
- **RTO/RPO**: 目標復旧時間と復旧ポイントを定義

## 🏷️ 10. マイルストーン管理と Issue 運用

### 10.1 マイルストーンシステム

#### Phase1（初期リリース）- マイルストーン 1

- **対象**: 初期リリースに必須の機能・修正
- **期限**: 2025 年 3 月 31 日
- **優先度**: 最高優先で対応
- **含まれる機能**: AI チャット、動画分析、サーバー費用試算、決済機能検討

#### Phase2（次期リリース）- マイルストーン 2

- **対象**: 初期リリース後に実装予定の機能
- **期限**: 2025 年 6 月 30 日
- **優先度**: バックログとして管理
- **含まれる機能**: チームアカウント、企画生成アップグレード、UGC 拡散機能

### 10.2 Issue 管理ルール

#### 必須設定

- **マイルストーン**: Phase1 または Phase2 を必ず設定
- **作業タイプラベル**: `feature`, `bug`, `task` のいずれかを設定
- **優先度ラベル**: `now`, `next`, `later` のいずれかを設定

#### マイルストーン + ラベル組み合わせ例

```
Phase1 + feature + now    # 初期リリースの新機能（最優先）
Phase1 + bug + now        # 初期リリースのバグ修正（緊急）
Phase2 + feature + later  # 次期リリースの機能（バックログ）
```

### 10.3 マイルストーン管理の利点

- **進捗の可視化**: マイルストーン別の完了率が自動計算
- **期限管理**: 各フェーズの期限が明確
- **GitHub Projects 連携**: プロジェクト管理との連携強化
- **完了判定**: マイルストーンクローズでフェーズ完了が明確

### 10.4 Issue 作成時の注意点

- マイルストーン分類を必ず検討し、適切に割り当て
- Phase1 は初期リリースへの影響を慎重に評価
- Phase2 はバックログとして管理し、定期的に見直し
- 期限を考慮した優先度設定を行う

## 📋 11. チェックリスト

### 作業開始時（最優先）

- [ ] 現在のブランチを確認（`git branch --show-current`）
- [ ] main ブランチの場合は新しいブランチを作成
- [ ] 作業内容とブランチ名が一致しているか確認

### Issue 作成時

- [ ] マイルストーン（Phase1 または Phase2）を設定
- [ ] 作業タイプラベルを設定
- [ ] 優先度ラベルを設定
- [ ] 初期リリースへの影響を評価
- [ ] 期限を考慮した適切なマイルストーン選択

### 機能開発時

- [ ] ドキュメント更新
- [ ] テストコード作成
- [ ] エラーハンドリング実装
- [ ] エラーコード一覧への追記（新規エラーコード実装時）
- [ ] ログ出力実装
- [ ] API 仕様書更新

### PR 作成時（プッシュ前）

- [ ] **CI環境と同じコマンドで検証済み（最重要）**:
  - [ ] フロントエンド: `pnpm run lint:check && pnpm run test:ci && pnpm run build`
  - [ ] バックエンド: `./gradlew fullCheck` または `./gradlew check && ./gradlew jacocoTestCoverageVerification`
- [ ] コミットメッセージが規約に準拠
- [ ] テストがすべてパス
- [ ] カバレッジ基準を満たす
- [ ] レビュー観点を記載
- [ ] **Flywayマイグレーションファイル追加時**:
  - [ ] `git pull origin main` で最新のmainを取得済み
  - [ ] `backend/src/main/resources/db/migration/` の最新バージョン番号を確認済み
  - [ ] 自分のマイグレーションファイルのバージョン番号が重複していないことを確認済み
  - [ ] 重複している場合は番号を採番し直してコミット済み

### マージ前確認

- [ ] **Flywayマイグレーションファイル追加時**:
  - [ ] PRマージ直前に再度mainの最新状態を確認
  - [ ] 他のPRが先にマージされてバージョン重複が発生していないかチェック
  - [ ] 重複が発見された場合は番号を振り直す

### デプロイ時

- [ ] 環境変数の確認
- [ ] データベースマイグレーション確認
- [ ] デプロイ後の動作確認
- [ ] ロールバック手順の確認

## 🤖 12. Gemini APIプロンプト管理

### 12.1 プロンプトの配置場所

Gemini APIのプロンプトは`backend/src/main/resources/prompts/`配下にテキストファイルとして管理します。

```
backend/src/main/resources/prompts/
├── comment-analysis-single.txt      # YouTube動画コメント分析（個別動画）
└── comment-analysis-aggregate.txt   # YouTube動画コメント分析（複数動画集約）
```

### 12.2 プロンプトの変更方法

1. プロンプトファイルを直接編集
   ```bash
   vim backend/src/main/resources/prompts/comment-analysis-single.txt
   ```

2. 変更をコミット
   ```bash
   git add backend/src/main/resources/prompts/
   git commit -m "docs: YouTube SEO分析プロンプトを改善 #xxx"
   ```

3. 再デプロイで反映（Render上で自動デプロイ）

### 12.3 プロンプトファイルのフォーマット

- **ファイル形式**: UTF-8エンコードのプレーンテキスト（.txt）
- **改行コード**: LF（Unix形式）
- **文字数制限**: Gemini APIの入力トークン制限に注意

### 12.4 実装例

```java
@Service
@RequiredArgsConstructor
public class GeminiService {
    private final PromptLoader promptLoader;

    private static final String PROMPT_FILE = "comment-analysis-single.txt";

    public void analyze() {
        String prompt = promptLoader.getPrompt(PROMPT_FILE);
        // プロンプトを使用してGemini APIを呼び出し
    }
}
```

### 12.5 注意事項

- プロンプトの変更は再デプロイが必要（Render上で動作）
- ファイルの直接編集は不可（Gitでバージョン管理）
- プロンプト変更時はテストを実施して動作確認を行う
