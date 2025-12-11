# ユーザー認証機能 テスト仕様書

## 1. 機能概要

### 機能名
ユーザー認証機能

### テスト対象の仕様書
[ユーザー認証機能仕様書](specification.md)

### テスト範囲（スコープ）

#### 対象範囲
- Google OAuth 2.0認証（OpenID Connect + PKCE）
- JWTトークン発行・検証
- リフレッシュトークンによる自動更新
- ロールベースアクセス制御（RBAC）
- iron-sessionによるトークン管理
- Google One Tap統合（2回目以降のログイン）

#### 対象外
- リフレッシュトークンローテーション（Phase 2機能）
- 多要素認証（Phase 2機能）
- トークンブラックリスト機能（Phase 2機能）

---

## 2. テスト観点

### 2.1 機能要件テスト

仕様書の「機能要件」セクション（AUTH-001〜AUTH-008）を直接テストケース化。

| 要件ID | 要件名 | テスト観点 |
|--------|--------|----------|
| AUTH-001 | Googleアカウント認証 | OIDCプロトコル準拠、PKCE対応、スコープ取得、ポップアップ方式、Google One Tap |
| AUTH-002 | JWTトークン管理 | トークン発行、有効期限設定、リフレッシュトークン発行、iron-session保存 |
| AUTH-003 | トークン検証とリフレッシュ | トークン検証、自動更新、ステートレス方式 |
| AUTH-004 | ロールベースアクセス制御 | ロール検証、権限チェック、403エラー |
| AUTH-007 | セキュリティ要件 | HTTPS通信、HttpOnly Cookie、CSRF対策、XSS対策、PKCE対応 |
| AUTH-008 | パフォーマンス要件 | 認証処理10秒以内、トークン検証100ms以内 |

### 2.2 API仕様テスト

仕様書の「API設計」セクションの各エンドポイントを検証。

| エンドポイント | テスト観点 |
|--------------|----------|
| `GET /api/v1/auth/google` | リダイレクト先URL生成、PKCE code_challenge設定 |
| `GET /oauth2/callback/google` | 認証コード検証、トークン発行、ユーザー登録/更新 |
| `POST /api/v1/auth/google/one-tap` | Google One Tap ID Token検証、JWTトークン発行 |
| `POST /api/v1/auth/refresh` | リフレッシュトークン検証、新トークン発行 |
| `GET /api/v1/auth/me` | 認証済みユーザー情報取得 |

### 2.3 データモデルテスト

仕様書の「データモデル」セクションのエンティティ制約を検証。

| エンティティ | テスト観点 |
|------------|----------|
| User | 必須項目（email, name, googleId）、ユニーク制約（email, google_id）、デフォルト値（role=USER） |
| OAuth2Token | 外部キー制約（user_id）、暗号化（refresh_token） |

### 2.4 エラーハンドリングテスト

仕様書の「エラーハンドリング設計」セクションの全エラーコードを検証。

| エラーコード | HTTPステータス | テストケース |
|------------|--------------|------------|
| AUTH_GOOGLE_OAUTH_FAILED | 500 | Google OAuth認証失敗 |
| AUTH_TOKEN_INVALID | 401 | 不正なJWTトークン |
| AUTH_TOKEN_EXPIRED | 401 | 期限切れトークン |
| AUTH_REFRESH_TOKEN_INVALID | 401 | 不正なリフレッシュトークン |
| AUTH_REFRESH_TOKEN_EXPIRED | 401 | 期限切れリフレッシュトークン |
| AUTH_PERMISSION_DENIED | 403 | 権限不足 |
| AUTH_USER_NOT_FOUND | 404 | ユーザーが存在しない |
| AUTH_LOGIN_ATTEMPT_LIMIT_EXCEEDED | 429 | ログイン試行回数超過 |

### 2.5 セキュリティテスト

| 項目 | テスト観点 |
|------|----------|
| PKCE対応 | code_verifierとcode_challengeの検証 |
| CSRF対策 | stateパラメータの検証 |
| トークン保護 | HttpOnly Cookie設定、Secure属性、SameSite=Lax |
| XSS対策 | 出力エスケープ、CSP設定 |
| postMessage検証 | Origin検証、targetOrigin指定 |
| iron-session暗号化 | Cookie改ざん検知、暗号化確認 |

---

## 3. テストケース一覧

### 3.1 初回ログイン（ポップアップ方式）（AUTH-001）

#### TC-AUTH-001-01: Google OAuth認証開始（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-001-01 |
| **テスト観点** | OAuth認証フローの開始 |
| **優先度** | High |
| **前提条件（Given）** | - ユーザーが未認証状態<br>- ブラウザでアプリケーションにアクセス |
| **実行操作（When）** | `GET /api/v1/auth/google` にアクセス |
| **期待結果（Then）** | - HTTPステータス: 302 Found<br>- Locationヘッダー: `https://accounts.google.com/o/oauth2/v2/auth?...`<br>- URLパラメータに`code_challenge`が含まれる（PKCE）<br>- URLパラメータに`state`が含まれる（CSRF対策）<br>- URLパラメータに`scope`が含まれる（YouTube API権限）|

#### TC-AUTH-001-02: Google OAuth コールバック（正常系・新規ユーザー）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-001-02 |
| **テスト観点** | 新規ユーザー登録 |
| **優先度** | High |
| **前提条件（Given）** | - Google OAuth認証が成功<br>- `authorization_code`を取得済み<br>- ユーザーがDB未登録 |
| **実行操作（When）** | `GET /oauth2/callback/google?code={authorization_code}&state={state}` |
| **期待結果（Then）** | - HTTPステータス: 302 Found<br>- Locationヘッダー: `http://localhost:3000/auth/callback#access_token=...&refresh_token=...`<br>- DB: 新規ユーザーが`role=USER`で登録される<br>- DB: google_idが保存される |

#### TC-AUTH-001-03: Google OAuth コールバック（正常系・既存ユーザー）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-001-03 |
| **テスト観点** | 既存ユーザーのログイン |
| **優先度** | High |
| **前提条件（Given）** | - Google OAuth認証が成功<br>- ユーザーが既にDB登録済み |
| **実行操作（When）** | `GET /oauth2/callback/google?code={authorization_code}&state={state}` |
| **期待結果（Then）** | - HTTPステータス: 302 Found<br>- Locationヘッダーにトークンが含まれる<br>- DB: ユーザー情報（email, name）が最新情報で更新される |

#### TC-AUTH-001-04: Google OAuth認証失敗（異常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-001-04 |
| **テスト観点** | OAuth認証エラー処理 |
| **優先度** | High |
| **前提条件（Given）** | - Google OAuth認証が失敗（ユーザーが認証を拒否） |
| **実行操作（When）** | `GET /oauth2/callback/google?error=access_denied` |
| **期待結果（Then）** | - HTTPステータス: 500 Internal Server Error<br>- エラーコード: `AUTH_GOOGLE_OAUTH_FAILED`<br>- エラーメッセージ: "Google認証に失敗しました" |

#### TC-AUTH-001-05: stateパラメータ不一致（セキュリティ）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-001-05 |
| **テスト観点** | CSRF対策の検証 |
| **優先度** | High |
| **前提条件（Given）** | - 攻撃者が不正な`state`パラメータを送信 |
| **実行操作（When）** | `GET /oauth2/callback/google?code=xxx&state=invalid_state` |
| **期待結果（Then）** | - HTTPステータス: 400 Bad Request<br>- エラーメッセージ: "Invalid state parameter" |

#### TC-AUTH-001-06: PKCE検証失敗（セキュリティ）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-001-06 |
| **テスト観点** | PKCE検証の確認 |
| **優先度** | High |
| **前提条件（Given）** | - 攻撃者が不正なcode_verifierを送信 |
| **実行操作（When）** | OAuth2コールバック時に不正なcode_verifierで検証 |
| **期待結果（Then）** | - HTTPステータス: 400 Bad Request<br>- エラーコード: `AUTH_PKCE_VERIFICATION_FAILED`<br>- エラーメッセージ: "PKCE検証に失敗しました" |

### 3.2 Google One Tap認証（2回目以降）（AUTH-001）

#### TC-AUTH-002-01: Google One Tap認証（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-002-01 |
| **テスト観点** | One Tap ID Token検証と JWT発行 |
| **優先度** | High |
| **前提条件（Given）** | - Google One TapからID Tokenを取得<br>- ユーザーがDB登録済み |
| **実行操作（When）** | `POST /api/v1/auth/google/one-tap` with `{idToken: "xxx"}` |
| **期待結果（Then）** | - HTTPステータス: 200 OK<br>- レスポンス: `{accessToken, refreshToken, expiresIn}`<br>- アクセストークンの有効期限: 15分<br>- リフレッシュトークンの有効期限: 30日 |

#### TC-AUTH-002-02: Google One Tap認証失敗（異常系・不正なID Token）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-002-02 |
| **テスト観点** | ID Token検証失敗 |
| **優先度** | High |
| **前提条件（Given）** | - 不正なID Tokenを送信 |
| **実行操作（When）** | `POST /api/v1/auth/google/one-tap` with `{idToken: "invalid"}` |
| **期待結果（Then）** | - HTTPステータス: 401 Unauthorized<br>- エラーコード: `AUTH_TOKEN_INVALID`<br>- エラーメッセージ: "認証トークンが無効です" |

### 3.3 JWTトークン管理（AUTH-002）

#### TC-AUTH-003-01: JWTトークン発行（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-003-01 |
| **テスト観点** | アクセストークンとリフレッシュトークンの発行 |
| **優先度** | High |
| **前提条件（Given）** | - Google OAuth認証成功<br>- ユーザー情報取得済み |
| **実行操作（When）** | `authService.generateTokens(userId)` を実行 |
| **期待結果（Then）** | - アクセストークン: 有効期限15分のJWT<br>- リフレッシュトークン: 有効期限30日のJWT<br>- トークンペイロード: `sub`, `email`, `name`, `role`, `exp`, `iat`を含む<br>- アルゴリズム: HS256 |

#### TC-AUTH-003-02: JWTトークン検証（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-003-02 |
| **テスト観点** | 有効なトークンの検証成功 |
| **優先度** | High |
| **前提条件（Given）** | - 有効なアクセストークンが発行済み |
| **実行操作（When）** | `jwtUtil.validateToken(accessToken)` を実行 |
| **期待結果（Then）** | - 検証結果: true<br>- 抽出されたユーザーID: トークン発行時のuserIdと一致<br>- ペイロードのrole: DBのroleと一致 |

#### TC-AUTH-003-03: JWTトークン検証失敗（異常系・期限切れ）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-003-03 |
| **テスト観点** | 期限切れトークンの検証失敗 |
| **優先度** | High |
| **前提条件（Given）** | - 有効期限切れのアクセストークン |
| **実行操作（When）** | `jwtUtil.validateToken(expiredToken)` を実行 |
| **期待結果（Then）** | - 検証結果: false<br>- 例外: `ExpiredJwtException` |

#### TC-AUTH-003-04: JWTトークン検証失敗（異常系・不正な署名）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-003-04 |
| **テスト観点** | 改ざんされたトークンの検証失敗 |
| **優先度** | High |
| **前提条件（Given）** | - 署名が改ざんされたトークン |
| **実行操作（When）** | `jwtUtil.validateToken(tamperedToken)` を実行 |
| **期待結果（Then）** | - 検証結果: false<br>- 例外: `SignatureException` |

### 3.4 リフレッシュトークン（AUTH-003）

#### TC-AUTH-004-01: トークンリフレッシュ（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-004-01 |
| **テスト観点** | 有効なリフレッシュトークンでの更新 |
| **優先度** | High |
| **前提条件（Given）** | - 有効なリフレッシュトークンをiron-sessionに保存済み<br>- アクセストークンが期限切れ |
| **実行操作（When）** | `POST /api/v1/auth/refresh` (Authorizationヘッダーにリフレッシュトークンを含む) |
| **期待結果（Then）** | - HTTPステータス: 200 OK<br>- レスポンス: 新しいアクセストークンとリフレッシュトークン<br>- トークン有効期限: 新たに15分と30日間に設定<br>- リフレッシュトークンがローテーション（新しいトークンが発行） |

#### TC-AUTH-004-02: トークンリフレッシュ失敗（異常系・期限切れ）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-004-02 |
| **テスト観点** | 期限切れリフレッシュトークンでの更新失敗 |
| **優先度** | High |
| **前提条件（Given）** | - リフレッシュトークンが期限切れ |
| **実行操作（When）** | `POST /api/v1/auth/refresh` |
| **期待結果（Then）** | - HTTPステータス: 401 Unauthorized<br>- エラーコード: `AUTH_REFRESH_TOKEN_EXPIRED`<br>- エラーメッセージ: "リフレッシュトークンの有効期限が切れています" |

#### TC-AUTH-004-03: トークンリフレッシュ失敗（異常系・トークンなし）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-004-03 |
| **テスト観点** | Authorizationヘッダーなしでの更新失敗 |
| **優先度** | High |
| **前提条件（Given）** | - リクエストにAuthorizationヘッダーがない |
| **実行操作（When）** | `POST /api/v1/auth/refresh` |
| **期待結果（Then）** | - HTTPステータス: 401 Unauthorized<br>- エラーコード: `AUTH_TOKEN_INVALID`<br>- エラーメッセージ: "認証トークンが無効です" |

### 3.5 ログアウト（AUTH-003）

#### TC-AUTH-005-01: ログアウト（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-005-01 |
| **テスト観点** | iron-sessionセッション削除 |
| **優先度** | High |
| **前提条件（Given）** | - ユーザーがログイン済み<br>- 有効なアクセストークンをiron-sessionに保持 |
| **実行操作（When）** | Server Action `logoutAction()` を実行 |
| **期待結果（Then）** | - iron-session: セッションが破棄される（session.destroy()）<br>- 次回API呼び出し: 401エラーが返る |

### 3.6 ロールベースアクセス制御（AUTH-004）

#### TC-AUTH-006-01: USER役割でのアクセス制御（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-006-01 |
| **テスト観点** | USER役割でアクセス可能なエンドポイント |
| **優先度** | High |
| **前提条件（Given）** | - `role=USER`のユーザーでログイン済み |
| **実行操作（When）** | `GET /api/v1/auth/me` にアクセス |
| **期待結果（Then）** | - HTTPステータス: 200 OK<br>- レスポンス: ユーザー情報が返却される |

#### TC-AUTH-006-02: USER役割での管理API拒否（異常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-006-02 |
| **テスト観点** | USER役割でアクセス不可のエンドポイント |
| **優先度** | High |
| **前提条件（Given）** | - `role=USER`のユーザーでログイン済み |
| **実行操作（When）** | `GET /api/v1/admin/users` (ADMIN専用エンドポイント)にアクセス |
| **期待結果（Then）** | - HTTPステータス: 403 Forbidden<br>- エラーコード: `AUTH_PERMISSION_DENIED`<br>- エラーメッセージ: "権限がありません" |

#### TC-AUTH-006-03: ADMIN役割での管理APIアクセス（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-006-03 |
| **テスト観点** | ADMIN役割で管理APIにアクセス |
| **優先度** | High |
| **前提条件（Given）** | - `role=ADMIN`のユーザーでログイン済み |
| **実行操作（When）** | `GET /api/v1/admin/users` にアクセス |
| **期待結果（Then）** | - HTTPステータス: 200 OK<br>- レスポンス: ユーザー一覧が返却される |

### 3.7 iron-sessionセキュリティ（AUTH-007）

#### TC-AUTH-007-01: iron-session Cookie属性（セキュリティ）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-007-01 |
| **テスト観点** | iron-session Cookieのセキュリティ属性確認 |
| **優先度** | High |
| **前提条件（Given）** | - ユーザーがログイン済み |
| **実行操作（When）** | Set-Cookieヘッダーを確認 |
| **期待結果（Then）** | - Cookie名: `[PROJECT_NAME_LOWER]_session`<br>- 属性: `HttpOnly` が設定されている<br>- 属性: `Secure` が設定されている（本番環境）<br>- 属性: `SameSite=Lax` が設定されている<br>- MaxAge: 2592000秒（30日間） |

#### TC-AUTH-007-02: iron-session Cookie改ざん検知（セキュリティ）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-007-02 |
| **テスト観点** | Cookie改ざんの自動検知 |
| **優先度** | High |
| **前提条件（Given）** | - 攻撃者がCookieの値を改ざん |
| **実行操作（When）** | 改ざんされたCookieでAPI呼び出し |
| **期待結果（Then）** | - iron-sessionが署名検証失敗を検知<br>- セッションが無効化される<br>- 401 Unauthorized エラーが返る |

### 3.8 パフォーマンステスト（AUTH-008）

#### TC-AUTH-008-01: 認証処理のパフォーマンス

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-008-01 |
| **テスト観点** | 認証処理の実行時間 |
| **優先度** | Medium |
| **前提条件（Given）** | - 通常のネットワーク環境 |
| **実行操作（When）** | `GET /oauth2/callback/google` を実行（Google OAuth除く） |
| **期待結果（Then）** | - 処理時間: 3秒以内（Google OAuth部分除く）<br>- Google OAuth含む全体: 10秒以内を目標 |

#### TC-AUTH-008-02: トークン検証のパフォーマンス

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-008-02 |
| **テスト観点** | トークン検証の実行時間 |
| **優先度** | Medium |
| **前提条件（Given）** | - 有効なアクセストークン |
| **実行操作（When）** | `jwtUtil.validateToken(accessToken)` を100回連続実行 |
| **期待結果（Then）** | - 平均処理時間: 100ms以内 |

### 3.9 ログイン試行制限（AUTH-007）

#### TC-AUTH-009-01: ログイン試行制限（レートリミット）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-009-01 |
| **テスト観点** | 短時間での大量ログイン試行を制限 |
| **優先度** | Medium |
| **前提条件（Given）** | - 同一IPから複数回ログイン試行 |
| **実行操作（When）** | 1分間に6回以上ログイン試行 |
| **期待結果（Then）** | - HTTPステータス: 429 Too Many Requests<br>- エラーコード: `AUTH_LOGIN_ATTEMPT_LIMIT_EXCEEDED`<br>- エラーメッセージ: "ログイン試行回数の上限を超えています" |

---

## 4. テストデータ設計

### 4.1 正常系データ

#### ユーザーデータ

| 項目 | 値 |
|------|---|
| googleId | `google-valid-user-123` |
| email | `test.user@example.com` |
| name | `テストユーザー` |
| role | `USER` (新規登録時のデフォルト) |

#### トークンデータ

| 項目 | 値 |
|------|---|
| アクセストークン有効期限 | 15分 (900秒) |
| リフレッシュトークン有効期限 | 30日間 (2592000秒) |
| トークン署名アルゴリズム | HS256 |

#### Google One Tap ID Token（サンプル）

| 項目 | 値 |
|------|---|
| sub | `google-valid-user-123` |
| email | `test.user@example.com` |
| name | `テストユーザー` |
| iss | `https://accounts.google.com` |
| aud | `{GOOGLE_CLIENT_ID}` |

### 4.2 異常系データ

#### 無効なトークン

| データ種別 | 値 |
|----------|---|
| 期限切れトークン | `exp`が現在時刻より過去のJWT |
| 不正な署名のトークン | 署名部分が改ざんされたJWT |
| 形式不正のトークン | `invalid.token.format` |

#### 権限不足ユーザー

| 項目 | 値 |
|------|---|
| googleId | `google-user-role-user` |
| email | `user@example.com` |
| role | `USER` |

#### 管理者ユーザー

| 項目 | 値 |
|------|---|
| googleId | `google-admin-user-001` |
| email | `admin@example.com` |
| role | `ADMIN` |

### 4.3 境界値データ

| データ種別 | 値 |
|----------|---|
| トークン有効期限ギリギリ | `exp`が現在時刻の1秒後 |
| トークン有効期限切れ直後 | `exp`が現在時刻の1秒前 |
| 最大長のemail | 255文字のメールアドレス |
| 最大長のname | 100文字の名前 |

---

## 5. モック方針

### 5.1 モック対象（外部依存）

| 対象 | モック方法 | 理由 |
|------|----------|------|
| Google OAuth API | MockRestTemplate/WireMock | 外部APIのため実際に呼び出さない |
| Google One Tap SDK | モックライブラリ | ブラウザ依存のSDKをテスト環境で再現 |
| HTTP通信（RestTemplate） | @MockBean | 外部通信をテストで制御 |
| 現在時刻（Clock） | Clock.fixed() | テスト結果の再現性確保 |

### 5.2 モックしない対象（内部ロジック）

| 対象 | 実体テスト方法 | 理由 |
|------|--------------|------|
| JwtUtil | 実際のJWT生成・検証ロジックを実行 | 内部ロジックの実体検証 |
| AuthService | 実際のビジネスロジックを実行 | 仕様要求の検証 |
| UserMapper/DB処理 | @SpringBootTest + TestContainers | 実際のDB処理で統合テスト |
| iron-session | 実際の暗号化処理を実行 | セキュリティ要件の検証 |

### 5.3 統合テストでの方針

#### バックエンド統合テスト

```java
@SpringBootTest
@Testcontainers  // PostgreSQLコンテナを自動起動
class AuthenticationIntegrationTest {

    @Container
    private static PostgreSQLContainer<?> postgres =
        new PostgreSQLContainer<>("postgres:15");

    @Autowired
    private AuthService authService;

    @Autowired
    private UserMapper userMapper;

    @Test
    void Google認証成功_新規ユーザー_DBに登録される() {
        // 実際のDB処理を伴う統合テスト
        // Google OAuthのみモック化
    }
}
```

#### フロントエンド統合テスト

```typescript
// MSWでAPIをモック
const server = setupServer(
  rest.get('/api/v1/auth/me', (req, res, ctx) => {
    return res(ctx.json({ id: 'xxx', email: 'test@example.com', role: 'USER' }))
  })
)

describe('Authentication Integration', () => {
  it('ログイン後、ユーザー情報を取得して表示', async () => {
    // ユーザーの振る舞いをテスト（API連携含む）
  })
})
```

---

## 6. カバレッジ目標

### 6.1 バックエンド

| レイヤー | 目標カバレッジ（命令） |
|---------|---------------------|
| Service層 | 90%以上 |
| Controller層 | 85%以上 |
| Util層 | 90%以上 |
| **全体** | **80%以上** |

### 6.2 フロントエンド

| レイヤー | 目標カバレッジ |
|---------|--------------|
| カスタムフック | 85%以上 |
| Server Action | 90%以上 |
| コンポーネント | 80%以上 |
| **全体** | **80%以上** |

---

## 7. 参考資料

### 7.1 プロジェクト内ドキュメント

- [ユーザー認証機能仕様書](specification.md)
- [バックエンドコーディング規約](../../development/coding-rules/backend-rules.md)
- [フロントエンドコーディング規約](../../development/coding-rules/frontend-rules.md)
- [エラーコード一覧](../../development/error-codes.md)

### 7.2 テスト設計の参考文献

- [Test-Driven Development: By Example - Kent Beck](https://www.amazon.com/dp/0321146530)
- [xUnit Test Patterns - Gerard Meszaros](https://www.amazon.com/dp/0131495054)
- [Testing Library Best Practices](https://testing-library.com/docs/queries/about/)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OAuth 2.1 / PKCE (RFC 7636)](https://datatracker.ietf.org/doc/html/rfc7636)
