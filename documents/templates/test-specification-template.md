# テスト仕様書テンプレート

> このテンプレートは「ユーザー認証機能」を例に、テスト仕様書の標準的な記載方法を示します。
> 各機能のテスト設計時は、このテンプレートに従って`features/[機能名]/test-specification.md`を作成してください。

---

# ユーザー認証機能 テスト仕様書

## 1. 機能概要

### 機能名
ユーザー認証機能

### テスト対象の仕様書
[ユーザー認証機能仕様書](../authentication/specification.md)

### テスト範囲（スコープ）

#### 対象範囲
- Google OAuth 2.0認証（OpenID Connect + PKCE）
- JWTトークン発行・検証
- リフレッシュトークンによる自動更新
- ロールベースアクセス制御（RBAC）
- iron-sessionによるトークン管理

#### 対象外
- Google One Tap統合（別テスト仕様書で管理）
- リフレッシュトークンローテーション（Phase 2機能）
- 多要素認証（Phase 2機能）

---

## 2. テスト観点

### 2.1 機能要件テスト

仕様書の「機能要件」セクション（AUTH-001〜AUTH-008）を直接テストケース化。

| 要件ID | 要件名 | テスト観点 |
|--------|--------|----------|
| AUTH-001 | Googleアカウント認証 | OIDCプロトコル準拠、PKCE対応、スコープ取得 |
| AUTH-002 | JWTトークン管理 | トークン発行、有効期限設定、リフレッシュトークン発行 |
| AUTH-003 | セッション管理 | トークン検証、自動更新、ログアウト |
| AUTH-004 | ロールベースアクセス制御 | ロール検証、権限チェック、403エラー |
| AUTH-007 | セキュリティ要件 | HTTPS通信、HttpOnly Cookie、CSRF対策 |
| AUTH-008 | パフォーマンス要件 | 認証処理3秒以内、トークン検証100ms以内 |

### 2.2 API仕様テスト

仕様書の「API設計」セクションの各エンドポイントを検証。

| エンドポイント | テスト観点 |
|--------------|----------|
| `GET /api/v1/auth/google` | リダイレクト先URL生成、PKCE code_challenge設定 |
| `GET /api/v1/auth/google/callback` | 認証コード検証、トークン発行、ユーザー登録/更新 |
| `POST /api/v1/auth/refresh` | リフレッシュトークン検証、新トークン発行 |
| `POST /api/v1/auth/logout` | トークン無効化、セッション削除 |
| `GET /api/v1/auth/me` | 認証済みユーザー情報取得 |

### 2.3 データモデルテスト

仕様書の「データモデル」セクションのエンティティ制約を検証。

| エンティティ | テスト観点 |
|------------|----------|
| User | 必須項目（email, name, googleId）、ユニーク制約（email, googleId）、デフォルト値（role=GUEST） |

### 2.4 エラーハンドリングテスト

仕様書の「エラーハンドリング設計」セクションの全エラーコードを検証。

| エラーコード | HTTPステータス | テストケース |
|------------|--------------|------------|
| AUTH_GOOGLE_OAUTH_FAILED | 500 | Google OAuth認証失敗 |
| AUTH_TOKEN_INVALID | 401 | 不正なJWTトークン |
| AUTH_TOKEN_EXPIRED | 401 | 期限切れトークン |
| AUTH_REFRESH_TOKEN_INVALID | 401 | 不正なリフレッシュトークン |
| AUTH_PERMISSION_DENIED | 403 | 権限不足 |
| AUTH_USER_NOT_FOUND | 404 | ユーザーが存在しない |

### 2.5 セキュリティテスト

| 項目 | テスト観点 |
|------|----------|
| PKCE対応 | code_verifierとcode_challengeの検証 |
| CSRF対策 | stateパラメータの検証 |
| トークン保護 | HttpOnly Cookie設定、Secure属性 |
| XSS対策 | 出力エスケープ、CSP設定 |

---

## 3. テストケース一覧

### 3.1 Google OAuth認証（AUTH-001）

#### TC-AUTH-001-01: Google OAuth認証開始（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-001-01 |
| **テスト観点** | OAuth認証フローの開始 |
| **優先度** | High |
| **前提条件（Given）** | - ユーザーが未認証状態<br>- ブラウザでアプリケーションにアクセス |
| **実行操作（When）** | `GET /api/v1/auth/google` にアクセス |
| **期待結果（Then）** | - HTTPステータス: 302 Found<br>- Locationヘッダー: `https://accounts.google.com/o/oauth2/v2/auth?...`<br>- URLパラメータに`code_challenge`が含まれる（PKCE）<br>- URLパラメータに`state`が含まれる（CSRF対策） |

#### TC-AUTH-001-02: Google OAuth コールバック（正常系・新規ユーザー）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-001-02 |
| **テスト観点** | 新規ユーザー登録 |
| **優先度** | High |
| **前提条件（Given）** | - Google OAuth認証が成功<br>- `authorization_code`を取得済み<br>- ユーザーがDB未登録 |
| **実行操作（When）** | `GET /api/v1/auth/google/callback?code={authorization_code}&state={state}` |
| **期待結果（Then）** | - HTTPステータス: 200 OK<br>- レスポンスボディ: `UserResponse`と`TokenResponse`を含むJSON<br>- DB: 新規ユーザーが`role=GUEST`で登録される<br>- iron-session: アクセストークンとリフレッシュトークンが暗号化Cookieに保存される |

#### TC-AUTH-001-03: Google OAuth コールバック（正常系・既存ユーザー）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-001-03 |
| **テスト観点** | 既存ユーザーのログイン |
| **優先度** | High |
| **前提条件（Given）** | - Google OAuth認証が成功<br>- ユーザーが既にDB登録済み |
| **実行操作（When）** | `GET /api/v1/auth/google/callback?code={authorization_code}&state={state}` |
| **期待結果（Then）** | - HTTPステータス: 200 OK<br>- レスポンスボディ: 既存ユーザー情報とトークン<br>- DB: `last_login_at`が更新される<br>- ユーザー情報（email, name）が最新情報で更新される |

#### TC-AUTH-001-04: Google OAuth認証失敗（異常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-001-04 |
| **テスト観点** | OAuth認証エラー処理 |
| **優先度** | High |
| **前提条件（Given）** | - Google OAuth認証が失敗（ユーザーが認証を拒否） |
| **実行操作（When）** | `GET /api/v1/auth/google/callback?error=access_denied` |
| **期待結果（Then）** | - HTTPステータス: 500 Internal Server Error<br>- エラーコード: `AUTH_GOOGLE_OAUTH_FAILED`<br>- エラーメッセージ: "Google認証に失敗しました" |

#### TC-AUTH-001-05: stateパラメータ不一致（セキュリティ）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-001-05 |
| **テスト観点** | CSRF対策の検証 |
| **優先度** | High |
| **前提条件（Given）** | - 攻撃者が不正な`state`パラメータを送信 |
| **実行操作（When）** | `GET /api/v1/auth/google/callback?code=xxx&state=invalid_state` |
| **期待結果（Then）** | - HTTPステータス: 400 Bad Request<br>- エラーメッセージ: "Invalid state parameter" |

### 3.2 JWTトークン管理（AUTH-002）

#### TC-AUTH-002-01: JWTトークン発行（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-002-01 |
| **テスト観点** | アクセストークンとリフレッシュトークンの発行 |
| **優先度** | High |
| **前提条件（Given）** | - Google OAuth認証成功<br>- ユーザー情報取得済み |
| **実行操作（When）** | `authService.generateTokens(userId)` を実行 |
| **期待結果（Then）** | - アクセストークン: 有効期限15分のJWT<br>- リフレッシュトークン: 有効期限7日間のJWT<br>- トークンペイロード: `userId`, `role`, `exp`, `iat`を含む |

#### TC-AUTH-002-02: JWTトークン検証（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-002-02 |
| **テスト観点** | 有効なトークンの検証成功 |
| **優先度** | High |
| **前提条件（Given）** | - 有効なアクセストークンが発行済み |
| **実行操作（When）** | `jwtUtil.validateToken(accessToken)` を実行 |
| **期待結果（Then）** | - 検証結果: true<br>- 抽出されたユーザーID: トークン発行時のuserIdと一致 |

#### TC-AUTH-002-03: JWTトークン検証失敗（異常系・期限切れ）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-002-03 |
| **テスト観点** | 期限切れトークンの検証失敗 |
| **優先度** | High |
| **前提条件（Given）** | - 有効期限切れのアクセストークン |
| **実行操作（When）** | `jwtUtil.validateToken(expiredToken)` を実行 |
| **期待結果（Then）** | - 検証結果: false<br>- 例外: `ExpiredJwtException` |

#### TC-AUTH-002-04: JWTトークン検証失敗（異常系・不正な署名）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-002-04 |
| **テスト観点** | 改ざんされたトークンの検証失敗 |
| **優先度** | High |
| **前提条件（Given）** | - 署名が改ざんされたトークン |
| **実行操作（When）** | `jwtUtil.validateToken(tamperedToken)` を実行 |
| **期待結果（Then）** | - 検証結果: false<br>- 例外: `SignatureException` |

### 3.3 リフレッシュトークン（AUTH-002）

#### TC-AUTH-003-01: トークンリフレッシュ（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-003-01 |
| **テスト観点** | 有効なリフレッシュトークンでの更新 |
| **優先度** | High |
| **前提条件（Given）** | - 有効なリフレッシュトークンをiron-sessionに保存済み<br>- アクセストークンが期限切れ |
| **実行操作（When）** | `POST /api/v1/auth/refresh` (Authorizationヘッダーにリフレッシュトークンを含む) |
| **期待結果（Then）** | - HTTPステータス: 200 OK<br>- レスポンス: 新しいアクセストークンとリフレッシュトークン<br>- トークン有効期限: 新たに15分と7日間に設定 |

#### TC-AUTH-003-02: トークンリフレッシュ失敗（異常系・期限切れ）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-003-02 |
| **テスト観点** | 期限切れリフレッシュトークンでの更新失敗 |
| **優先度** | High |
| **前提条件（Given）** | - リフレッシュトークンが期限切れ |
| **実行操作（When）** | `POST /api/v1/auth/refresh` |
| **期待結果（Then）** | - HTTPステータス: 401 Unauthorized<br>- エラーコード: `AUTH_REFRESH_TOKEN_EXPIRED`<br>- エラーメッセージ: "リフレッシュトークンの有効期限が切れています" |

#### TC-AUTH-003-03: トークンリフレッシュ失敗（異常系・トークンなし）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-003-03 |
| **テスト観点** | Authorizationヘッダーなしでの更新失敗 |
| **優先度** | High |
| **前提条件（Given）** | - リクエストにAuthorizationヘッダーがない |
| **実行操作（When）** | `POST /api/v1/auth/refresh` |
| **期待結果（Then）** | - HTTPステータス: 401 Unauthorized<br>- エラーコード: `AUTH_INVALID_TOKEN`<br>- エラーメッセージ: "認証トークンが無効です" |

### 3.4 ログアウト（AUTH-003）

#### TC-AUTH-004-01: ログアウト（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-004-01 |
| **テスト観点** | セッション削除 |
| **優先度** | High |
| **前提条件（Given）** | - ユーザーがログイン済み<br>- 有効なアクセストークンを保持 |
| **実行操作（When）** | `POST /api/v1/auth/logout` (Authorizationヘッダーにアクセストークンを含む) |
| **期待結果（Then）** | - HTTPステータス: 204 No Content<br>- iron-session: トークンが削除される<br>- 次回API呼び出し: 401エラーが返る |

### 3.5 ロールベースアクセス制御（AUTH-004）

#### TC-AUTH-005-01: GUEST役割でのアクセス制御（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-005-01 |
| **テスト観点** | GUEST役割でアクセス可能なエンドポイント |
| **優先度** | High |
| **前提条件（Given）** | - `role=GUEST`のユーザーでログイン済み |
| **実行操作（When）** | `GET /api/v1/auth/me` にアクセス |
| **期待結果（Then）** | - HTTPステータス: 200 OK<br>- レスポンス: ユーザー情報が返却される |

#### TC-AUTH-005-02: GUEST役割での管理API拒否（異常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-005-02 |
| **テスト観点** | GUEST役割でアクセス不可のエンドポイント |
| **優先度** | High |
| **前提条件（Given）** | - `role=GUEST`のユーザーでログイン済み |
| **実行操作（When）** | `GET /api/v1/admin/users` (ADMIN専用エンドポイント)にアクセス |
| **期待結果（Then）** | - HTTPステータス: 403 Forbidden<br>- エラーコード: `AUTH_PERMISSION_DENIED`<br>- エラーメッセージ: "権限がありません" |

#### TC-AUTH-005-03: USER役割でのアクセス制御（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-005-03 |
| **テスト観点** | USER役割で標準エンドポイントにアクセス |
| **優先度** | High |
| **前提条件（Given）** | - `role=USER`のユーザーでログイン済み |
| **実行操作（When）** | `GET /api/v1/content-plans` にアクセス |
| **期待結果（Then）** | - HTTPステータス: 200 OK<br>- レスポンス: 企画リストが返却される |

#### TC-AUTH-005-04: ADMIN役割での管理APIアクセス（正常系）

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-005-04 |
| **テスト観点** | ADMIN役割で管理APIにアクセス |
| **優先度** | High |
| **前提条件（Given）** | - `role=ADMIN`のユーザーでログイン済み |
| **実行操作（When）** | `GET /api/v1/admin/users` にアクセス |
| **期待結果（Then）** | - HTTPステータス: 200 OK<br>- レスポンス: ユーザー一覧が返却される |

### 3.6 パフォーマンステスト（AUTH-008）

#### TC-AUTH-006-01: 認証処理のパフォーマンス

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-006-01 |
| **テスト観点** | 認証処理の実行時間 |
| **優先度** | Medium |
| **前提条件（Given）** | - 通常のネットワーク環境 |
| **実行操作（When）** | `GET /api/v1/auth/google/callback` を実行 |
| **期待結果（Then）** | - 処理時間: 3秒以内 |

#### TC-AUTH-006-02: トークン検証のパフォーマンス

| 項目 | 内容 |
|------|------|
| **テストID** | TC-AUTH-006-02 |
| **テスト観点** | トークン検証の実行時間 |
| **優先度** | Medium |
| **前提条件（Given）** | - 有効なアクセストークン |
| **実行操作（When）** | `jwtUtil.validateToken(accessToken)` を100回連続実行 |
| **期待結果（Then）** | - 平均処理時間: 100ms以内 |

---

## 4. テストデータ設計

### 4.1 正常系データ

#### ユーザーデータ

| 項目 | 値 |
|------|---|
| googleId | `google-valid-user-123` |
| email | `test.user@example.com` |
| name | `テストユーザー` |
| role | `GUEST` (新規登録時のデフォルト) |

#### トークンデータ

| 項目 | 値 |
|------|---|
| アクセストークン有効期限 | 15分 (900秒) |
| リフレッシュトークン有効期限 | 7日間 (604800秒) |
| トークン署名アルゴリズム | HS256 |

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
| googleId | `google-guest-user-456` |
| email | `guest.user@example.com` |
| role | `GUEST` |

### 4.3 境界値データ

| データ種別 | 値 |
|----------|---|
| トークン有効期限ギリギリ | `exp`が現在時刻の1秒後 |
| トークン有効期限切れ直後 | `exp`が現在時刻の1秒前 |
| 最大長のemail | 255文字のメールアドレス |

---

## 5. モック方針

### 5.1 モック対象（外部依存）

| 対象 | モック方法 | 理由 |
|------|----------|------|
| Google OAuth API | MockRestTemplate/WireMock | 外部APIのため実際に呼び出さない |
| HTTP通信（RestTemplate） | @MockBean | 外部通信をテストで制御 |
| 現在時刻（Clock） | Clock.fixed() | テスト結果の再現性確保 |

### 5.2 モックしない対象（内部ロジック）

| 対象 | 実体テスト方法 | 理由 |
|------|--------------|------|
| JwtUtil | 実際のJWT生成・検証ロジックを実行 | 内部ロジックの実体検証 |
| UserService | 実際のビジネスロジックを実行 | 仕様要求の検証 |
| UserMapper/DB処理 | @SpringBootTest + TestContainers | 実際のDB処理で統合テスト |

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

## 6. 実装ガイドライン

### 6.1 バックエンドテストの実装例

#### 仕様ベーステストの良い例

```java
/**
 * 仕様書: AUTH-001 - Googleアカウント認証
 * 要件: 新規ユーザー登録時、roleはGUESTとして作成される
 */
@Test
void Google認証成功_新規ユーザー_GUEST役割で登録される() {
    // Given: Google OAuth成功レスポンス（モック）
    GoogleUserInfo googleUserInfo = new GoogleUserInfo(
        "google-123",
        "test@example.com",
        "Test User"
    );
    when(googleOAuthClient.exchangeCodeForUserInfo(anyString()))
        .thenReturn(googleUserInfo);

    // When: 認証処理実行（実際のDB処理）
    LoginResponse response = authService.authenticateWithGoogle("valid-code");

    // Then: 仕様通りの結果を検証
    assertNotNull(response.getUser());
    assertEquals("test@example.com", response.getUser().getEmail());
    assertEquals(UserRole.GUEST, response.getUser().getRole());  // ← 仕様の検証

    // DB確認（実体のあるテスト）
    User savedUser = userMapper.findByEmail("test@example.com");
    assertEquals(UserRole.GUEST, savedUser.getRole());
}
```

**ポイント**:
- ✅ **仕様検証**: 「新規ユーザーはGUEST役割」という仕様を直接テスト
- ✅ **実体のあるテスト**: 実際のDB処理が動作（TestContainers使用）
- ✅ **最小限のモック**: 外部API（Google OAuth）のみモック化

#### 実装依存テストの悪い例（修正前）

```java
// ❌ 悪い例: 実装詳細をテスト
@Test
void OIDCユーザー保存_新規ユーザー_roleがnullでDBのDEFAULTに依存() {
    // Mapperの内部実装を前提としたテスト
    when(userMapper.findByGoogleId(googleId)).thenReturn(null);

    User result = userService.saveOrUpdateOidcUser(googleId, email, name);

    // 実装詳細の検証（Java側でroleがnull）
    assertNull(savedUser.getRole());  // ← これは実装詳細
}
```

**問題点**:
- ❌ **実装依存**: 「Java側でroleをnullにしてDBのDEFAULT値に任せる」という実装詳細をテスト
- ❌ **仕様と乖離**: 仕様は「GUEST役割で登録」であり、実装方法は問わない
- ❌ **デグレリスク**: 実装変更（明示的にrole=GUEST設定）で仕様は満たすがテスト失敗

### 6.2 フロントエンドテストの実装例

#### ユーザー視点テストの良い例

```typescript
/**
 * 仕様書: ユーザーストーリー
 * As a 新規ユーザー, I want Googleアカウントで簡単にサインアップできる
 */
it('Googleでログインボタンをクリックすると、認証ポップアップが開く', async () => {
  // Arrange: コンポーネントを描画
  const user = userEvent.setup()
  render(<LoginPage />)

  // Act: ユーザーがボタンをクリック
  const loginButton = screen.getByRole('button', { name: /Googleでログイン/i })
  await user.click(loginButton)

  // Assert: ポップアップが開く（仕様の検証）
  expect(window.open).toHaveBeenCalledWith(
    'http://localhost:8080/api/v1/auth/google',
    'google-auth',
    expect.stringContaining('popup=1')
  )
})
```

**ポイント**:
- ✅ **ユーザー視点**: 「ボタンをクリックするとポップアップが開く」
- ✅ **振る舞いテスト**: 内部実装（useState等）には依存しない
- ✅ **実装詳細の排除**: data-testidではなくroleとテキストで要素特定

---

## 7. テスト実行ガイド

### 7.1 バックエンドテスト実行

#### 全テスト実行

```bash
cd backend
./gradlew test
```

#### 特定クラスのみ実行

```bash
./gradlew test --tests "*AuthServiceTest"
```

#### カバレッジレポート生成

```bash
./gradlew test jacocoTestReport
# レポート: build/reports/jacoco/test/html/index.html
```

### 7.2 フロントエンドテスト実行

#### 全テスト実行

```bash
cd frontend
pnpm test
```

#### 特定ファイルのみ実行

```bash
pnpm test usePopupAuth.test.ts
```

#### カバレッジレポート生成

```bash
pnpm test:coverage
# レポート: coverage/index.html
```

---

## 8. テストメンテナンスガイドライン

### 8.1 仕様変更時のテスト更新手順

1. **機能仕様書の更新**
   - `features/authentication/specification.md` を更新

2. **テスト仕様書の更新**
   - 本ドキュメントのテストケースを更新
   - 追加・変更・削除されたテストケースを明記

3. **テストコードの更新**
   - テスト仕様書に基づいてテストコードを修正

4. **テスト実行・確認**
   - 全テストが成功することを確認
   - カバレッジが基準値（80%）以上であることを確認

### 8.2 テストが失敗した場合の対応

1. **失敗原因の分類**
   - 仕様変更によるもの → テスト更新
   - プロダクトコードのバグ → バグ修正
   - テストコードのバグ → テスト修正

2. **仕様との整合性確認**
   - 機能仕様書を再確認
   - テスト仕様書と照合

3. **修正後の再テスト**
   - 関連するテストも実行
   - リグレッションテスト

---

## 9. 参考資料

### 9.1 プロジェクト内ドキュメント

- [ユーザー認証機能仕様書](../authentication/specification.md)
- [バックエンドコーディング規約](../../development/coding-rules/backend-rules.md)
- [フロントエンドコーディング規約](../../development/coding-rules/frontend-rules.md)

### 9.2 テスト設計の参考文献

- [Test-Driven Development: By Example - Kent Beck](https://www.amazon.com/dp/0321146530)
- [xUnit Test Patterns - Gerard Meszaros](https://www.amazon.com/dp/0131495054)
- [Testing Library Best Practices](https://testing-library.com/docs/queries/about/)

---

## 🤖 AI向けテンプレート使用ガイド

### このテンプレートの使い方

AIツール（ClaudeCode、Cursor）がテスト仕様書を作成する際の手順：

1. **機能仕様書を読む**: `features/[機能名]/specification.md` を参照
2. **テスト観点を抽出**: 機能要件、API仕様、データモデル、エラーハンドリング
3. **テストケース作成**: 正常系、異常系、境界値、セキュリティ
4. **テスト仕様書生成**: このテンプレートに従って `features/[機能名]/test-specification.md` を作成

### AI生成時のチェックリスト

- [ ] 機能仕様書の全要件（例: AUTH-001〜AUTH-008）がテストケース化されている
- [ ] 各APIエンドポイントの正常系・異常系テストが存在する
- [ ] エラーコード定義の全てがテストケース化されている
- [ ] 仕様ベーステスト（実装詳細ではなく要求事項を検証）になっている
- [ ] モック方針が明確（外部依存のみモック、内部ロジックは実体テスト）
- [ ] テストデータ設計が具体的（正常系、異常系、境界値）
- [ ] given-when-thenパターンで記述されている
- [ ] 優先度（High/Medium/Low）が設定されている

### 重要な注意事項

1. **仕様ベース**: プロダクトコードの実装ではなく、仕様書の要求事項をテスト
2. **実体のあるテスト**: モックは外部依存のみ、内部ロジックは実際に実行
3. **ユーザー視点**: フロントエンドは「ユーザーがこうすると、こうなる」視点
4. **テストの独立性**: テスト間の依存関係を作らない
5. **再現性**: 同じテストを実行すると同じ結果が得られる
