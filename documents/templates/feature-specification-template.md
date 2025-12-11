# 📝 機能仕様書テンプレート

> このテンプレートは「ユーザー認証機能」を例に、機能仕様書の標準的な記載方法を示します。
> 各機能開発時は、このテンプレートに従って`features/[機能名]/specification.md`を作成してください。

---

# ユーザー認証機能仕様書

## 1. 機能概要

### 目的
[PROJECT_NAME]プラットフォームへの安全なアクセス制御を実現し、ユーザーごとの個別データ管理とセキュアな認証・認可の仕組みを提供する。

### ユーザーストーリー
- **As a** 新規ユーザー
  **I want** Googleアカウントで簡単にサインアップできる
  **So that** 既存のアカウントを活用して素早くサービスを利用開始できる

- **As a** 既存ユーザー
  **I want** セキュアにログインして自分のデータにアクセスできる
  **So that** 安心してサービスを利用できる

- **As a** 管理者
  **I want** ユーザーの権限を適切に管理できる
  **So that** サービスの安全性を保ちながら適切なアクセス制御ができる

### スコープ

#### 対象範囲
- Googleアカウントによる認証（OAuth 2.0）
- JWTトークンベースのセッション管理
- ロールベースアクセス制御（RBAC）
- リフレッシュトークンによる自動更新

#### 対象外
- メール/パスワード認証（Phase 2で検討）
- 多要素認証（MFA）（Phase 2で検討）
- ソーシャルログイン（Twitter、Facebook等）

## 2. 機能要件

### 必須要件（MVP）

#### AUTH-001: Googleアカウント認証
- Googleアカウントでのサインイン/サインアップを実装する
- OAuth 2.0プロトコルに準拠する
- ユーザーのメールアドレス、名前、プロフィール画像を取得する

#### AUTH-002: JWTトークン管理
- 認証成功後、JWTアクセストークンとリフレッシュトークンを発行する
- アクセストークンの有効期限は15分とする
- リフレッシュトークンの有効期限は7日間とする

#### AUTH-003: セッション管理
- トークンの有効性を検証するミドルウェアを実装する
- 有効期限切れ前に自動更新を行う
- ログアウト時にトークンを無効化する

#### AUTH-004: ロールベースアクセス制御
- ユーザーロール（USER、ADMIN）を定義する
- エンドポイントごとに必要な権限を設定する
- 権限不足の場合は403エラーを返す

### 追加要件（将来拡張）

#### AUTH-005: セキュリティ強化
- リフレッシュトークンのローテーション機能
- 同時ログインセッション数の制限
- 不審なアクセスの検知と通知

#### AUTH-006: ユーザビリティ向上
- 「ログイン状態を保持」オプション
- ソーシャルアカウント連携
- パスワードレス認証

### 制約事項（要件として記載）

#### AUTH-007: セキュリティ要件
- すべての認証通信はHTTPS経由で行う
- トークンはHttpOnly Cookieで管理する
- CSRF対策を実装する

#### AUTH-008: パフォーマンス要件
- 認証処理は3秒以内に完了する
- トークン検証は100ms以内に完了する

## 3. API設計

### エンドポイント一覧

| メソッド | パス | 説明 | 認証 |
|---------|------|------|------|
| GET | `/api/v1/auth/google` | Google OAuth認証開始 | 不要 |
| GET | `/api/v1/auth/google/callback` | Google OAuth コールバック | 不要 |
| POST | `/api/v1/auth/refresh` | トークンリフレッシュ | リフレッシュトークン |
| POST | `/api/v1/auth/logout` | ログアウト | 必要 |
| GET | `/api/v1/auth/me` | 現在のユーザー情報取得 | 必要 |

### リクエスト/レスポンス仕様

#### Google OAuth認証開始
```http
GET /api/v1/auth/google
```

**レスポンス**
```http
302 Found
Location: https://accounts.google.com/o/oauth2/v2/auth?client_id=...&redirect_uri=...
```

#### Google OAuth コールバック
```http
GET /api/v1/auth/google/callback?code={authorization_code}&state={state}
```

**成功レスポンス (200 OK)**
```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com",
    "name": "山田太郎",
    "picture": "https://example.com/avatar.jpg",
    "role": "USER",
    "createdAt": "2025-01-08T10:00:00Z"
  },
  "tokens": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 900
  }
}
```

#### トークンリフレッシュ
```http
POST /api/v1/auth/refresh
Content-Type: application/json

{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

**成功レスポンス (200 OK)**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expiresIn": 900
}
```

#### ログアウト
```http
POST /api/v1/auth/logout
Authorization: Bearer {access_token}
```

**成功レスポンス (204 No Content)**
```
（ボディなし）
```

#### 現在のユーザー情報取得
```http
GET /api/v1/auth/me
Authorization: Bearer {access_token}
```

**成功レスポンス (200 OK)**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "name": "山田太郎",
  "picture": "https://example.com/avatar.jpg",
  "role": "USER",
  "createdAt": "2025-01-08T10:00:00Z",
  "updatedAt": "2025-01-08T10:00:00Z"
}
```

## 4. データモデル

### エンティティ定義

#### User エンティティ

| 項目名 | 型 | 制約 | 説明 |
|--------|---|------|------|
| id | UUID | PK | ユーザーID |
| email | VARCHAR(255) | UNIQUE, NOT NULL | メールアドレス |
| name | VARCHAR(100) | NOT NULL | 表示名 |
| picture | VARCHAR(500) | - | プロフィール画像URL |
| role | VARCHAR(20) | NOT NULL, DEFAULT 'USER' | ユーザーロール（USER/ADMIN） |
| googleId | VARCHAR(255) | UNIQUE, NOT NULL | Google アカウントID |
| createdAt | TIMESTAMP | NOT NULL | 作成日時 |
| updatedAt | TIMESTAMP | NOT NULL | 更新日時 |
| deletedAt | TIMESTAMP | - | 削除日時（論理削除） |

#### RefreshToken エンティティ

| 項目名 | 型 | 制約 | 説明 |
|--------|---|------|------|
| id | UUID | PK | トークンID |
| userId | UUID | FK, NOT NULL | ユーザーID（users.id参照） |
| token | VARCHAR(500) | UNIQUE, NOT NULL | トークン値（ハッシュ化） |
| expiresAt | TIMESTAMP | NOT NULL | 有効期限 |
| createdAt | TIMESTAMP | NOT NULL | 作成日時 |
| revokedAt | TIMESTAMP | - | 無効化日時 |

### リレーション
- User : RefreshToken = 1 : N（一人のユーザーが複数のリフレッシュトークンを持つ可能性）

## 5. 処理フロー

### 認証シーケンス図

```plantuml
@startuml
actor User as U
participant "Frontend" as F
participant "Backend API" as B
participant "Google OAuth" as G
database "Database" as D

U -> F: ログインボタンクリック
F -> B: GET /api/v1/auth/google
B -> F: 302 Redirect to Google
F -> G: 認証画面表示
U -> G: Googleアカウントでログイン
G -> F: Redirect with code
F -> B: GET /api/v1/auth/google/callback?code=xxx
B -> G: Exchange code for tokens
G -> B: Return user info & tokens
B -> D: ユーザー情報を保存/更新
B -> D: リフレッシュトークンを保存
B -> F: Return JWT tokens & user info
F -> U: ログイン完了
@enduml
```

### トークンリフレッシュフロー

```plantuml
@startuml
actor User as U
participant "Frontend" as F
participant "Backend API" as B
database "Database" as D

F -> B: API呼び出し（期限切れトークン）
B -> F: 401 Unauthorized
F -> B: POST /api/v1/auth/refresh
B -> D: リフレッシュトークン検証
D -> B: トークン有効
B -> B: 新しいJWTトークン生成
B -> D: 新しいリフレッシュトークン保存
B -> F: Return new tokens
F -> B: API再呼び出し（新トークン）
B -> F: 200 OK with data
F -> U: 画面更新
@enduml
```

## 6. エラーハンドリング設計

### エラーコード定義

| エラーコード | HTTPステータス | メッセージ | 説明 |
|------------|--------------|-----------|------|
| AUTH_GOOGLE_OAUTH_FAILED | 500 | Google認証に失敗しました | OAuth認証プロセスでエラー |
| AUTH_TOKEN_INVALID | 401 | 認証トークンが無効です | JWTトークンの検証失敗 |
| AUTH_TOKEN_EXPIRED | 401 | 認証トークンの有効期限が切れています | JWTトークンの期限切れ |
| AUTH_REFRESH_TOKEN_INVALID | 401 | リフレッシュトークンが無効です | リフレッシュトークンの検証失敗 |
| AUTH_REFRESH_TOKEN_EXPIRED | 401 | リフレッシュトークンの有効期限が切れています | リフレッシュトークンの期限切れ |
| AUTH_PERMISSION_DENIED | 403 | 権限がありません | ロールベースアクセス制御で拒否 |
| AUTH_USER_NOT_FOUND | 404 | ユーザーが見つかりません | 指定されたユーザーが存在しない |
| AUTH_SESSION_LIMIT_EXCEEDED | 429 | 同時ログインセッション数の上限を超えています | セッション数制限 |

### エラーレスポンス形式

```json
{
  "error": {
    "code": "AUTH_TOKEN_EXPIRED",
    "message": "認証トークンの有効期限が切れています",
    "details": {
      "expiredAt": "2025-01-08T10:00:00Z"
    }
  },
  "timestamp": "2025-01-08T10:15:00Z"
}
```

## 7. テーブル設計

> **🚨 重要**: このセクションで定義するテーブルは、必ず[全体設計のデータベース設計](../architecture/database-design.md)にも反映すること
> 
> ### 全体設計への反映手順
> 1. 以下のDDLを[データベース設計](../architecture/database-design.md)の「テーブル定義（DDL）」セクションに追加
> 2. テーブル一覧セクションにテーブル概要を追加
> 3. 必要に応じて外部キー制約・インデックス設計セクションも更新

### usersテーブル

```sql
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email       VARCHAR(255) NOT NULL UNIQUE,
    name        VARCHAR(100) NOT NULL,
    picture     VARCHAR(500),
    role        VARCHAR(20) NOT NULL DEFAULT 'USER',
    google_id   VARCHAR(255) NOT NULL UNIQUE,
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at  TIMESTAMP,
    
    -- インデックス
    INDEX idx_users_email (email),
    INDEX idx_users_google_id (google_id),
    INDEX idx_users_deleted_at (deleted_at)
);

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_users_updated_at 
BEFORE UPDATE ON users
FOR EACH ROW
SET NEW.updated_at = CURRENT_TIMESTAMP;
```

### refresh_tokensテーブル

```sql
CREATE TABLE refresh_tokens (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL,
    token       VARCHAR(500) NOT NULL UNIQUE,
    expires_at  TIMESTAMP NOT NULL,
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    revoked_at  TIMESTAMP,
    
    -- 外部キー制約
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    
    -- インデックス
    INDEX idx_refresh_tokens_user_id (user_id),
    INDEX idx_refresh_tokens_token (token),
    INDEX idx_refresh_tokens_expires_at (expires_at),
    INDEX idx_refresh_tokens_revoked_at (revoked_at)
);
```

### user_sessionsテーブル（オプション：セッション管理用）

```sql
CREATE TABLE user_sessions (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL,
    ip_address  VARCHAR(45),
    user_agent  VARCHAR(500),
    last_activity TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at  TIMESTAMP NOT NULL,
    
    -- 外部キー制約
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    
    -- インデックス
    INDEX idx_user_sessions_user_id (user_id),
    INDEX idx_user_sessions_expires_at (expires_at)
);
```

## 8. ER図

> **🚨 重要**: このセクションで定義するER図は、必ず[全体設計のデータベース設計](../architecture/database-design.md)にも反映すること
>
> ### 全体設計への反映手順
> 1. 以下のER図を[データベース設計](../architecture/database-design.md)の「全体ER図」セクションに統合
> 2. 既存のエンティティとの関連を適切に設定
> 3. 全体の整合性を確認

```plantuml
@startuml
entity "users" as users {
  * id : UUID <<PK>>
  --
  * email : VARCHAR(255) <<UNIQUE>>
  * name : VARCHAR(100)
  picture : VARCHAR(500)
  * role : VARCHAR(20)
  * google_id : VARCHAR(255) <<UNIQUE>>
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

entity "refresh_tokens" as refresh_tokens {
  * id : UUID <<PK>>
  --
  * user_id : UUID <<FK>>
  * token : VARCHAR(500) <<UNIQUE>>
  * expires_at : TIMESTAMP
  * created_at : TIMESTAMP
  revoked_at : TIMESTAMP
}

entity "user_sessions" as user_sessions {
  * id : UUID <<PK>>
  --
  * user_id : UUID <<FK>>
  ip_address : VARCHAR(45)
  user_agent : VARCHAR(500)
  * last_activity : TIMESTAMP
  * created_at : TIMESTAMP
  * expires_at : TIMESTAMP
}

users ||--o{ refresh_tokens : "has"
users ||--o{ user_sessions : "has"
@enduml
```

---

## 🤖 AI向けテンプレート使用ガイド

### このテンプレートの使い方

AIツール（ClaudeCode、Cursor）が機能仕様書を作成する際の手順：

1. **参照**: このテンプレートを参照して、機能仕様書の構成を理解する
2. **生成**: テンプレートの各セクションに従って、対象機能の仕様を記載する
3. **保存**: `features/[機能名]/specification.md` として生成した仕様書を保存する
4. **規約準拠**: 以下のドキュメントの規約に準拠した内容を生成する
   - [開発ガイドライン](../development/development-policy.md)
   - [バックエンドコーディング規約](../development/coding-rules/backend-rules.md)
   - [エラーコード一覧](../development/error-codes.md)

### AI生成時のチェックリスト

仕様書生成時に以下の項目を確認：

- [ ] 機能概要が明確に記載されている
- [ ] ユーザーストーリーが具体的である
- [ ] API設計がRESTful原則に準拠している（`/api/v1/`プレフィックス使用）
- [ ] データモデルがテーブル形式で記載されている
- [ ] エラーコードが命名規則に従っている（`[機能]_[エラー種別]_[詳細]`）
- [ ] テーブル設計がsnake_caseで記載されている
- [ ] 必須カラム（id, created_at, updated_at, deleted_at）が含まれている
- [ ] ER図がPlantUML形式で記載されている
- [ ] 処理フローが図で可視化されている
- [ ] **テーブル定義・ER図を全体設計のデータベース設計にも反映することを明記している**

### 重要な注意事項

1. **エラーコード**: 新規エラーコードは必ず[エラーコード一覧](../development/error-codes.md)に追記する

2. **データベース設計の同期（最重要）**: 
   - テーブル定義・ER図は[全体設計のデータベース設計](../architecture/database-design.md)に**必ず反映する**
   - 反映漏れは設計の不整合を引き起こすため、作成時に即座に更新すること
   - 更新箇所：テーブル一覧、DDL、全体ER図、インデックス設計、外部キー制約

3. **バックエンド実装前提**: Java/Spring Bootでの実装を想定した設計にする

4. **データベース**: PostgreSQL 15を前提としたDDLを記載する

5. **制約事項**: 非機能要件ではなく、機能要件として明記する