# バックエンドコーディング規約

[技術スタック](../../architecture/tech-stack.md#バックエンド)に基づいたバックエンド開発のコーディング規約です。

## 基本方針

- Google Java Style Guideに準拠（フォーマッターで自動適用）
- 可読性と保守性を最優先
- AIツール（ClaudeCode, Cursor）が理解しやすいコード構造

## 1. Java基本規約（Google Java Style Guide準拠）

### 1.1 フォーマット

#### 自動フォーマッター設定
```xml
<!-- build.gradle -->
plugins {
    id 'com.diffplug.spotless' version '6.25.0'
}

spotless {
    java {
        googleJavaFormat('1.19.2')
    }
}
```

#### 基本ルール
- インデント: **スペース2つ**
- 行の最大長: **100文字**
- 改行: LF（Unix形式）
- エンコーディング: UTF-8

### 1.2 命名規則

| 要素 | 規則 | 例 |
|---------|------------|---------|
| パッケージ | 小文字、ドット区切り | `product` |
| クラス | UpperCamelCase | `UserService`, `VideoAnalytics` |
| メソッド | lowerCamelCase | `getUserById`, `calculateEngagement` |
| 変数 | lowerCamelCase | `userName`, `videoCount` |
| 定数 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT` |

### 1.3 クラス設計の原則

- **単一責任の原則**: 1クラス = 1責任
- **依存性注入**: コンストラクタインジェクションを優先
- **不変性の活用**: DTOやEntityは可能な限りfinalを使用
- **ワイルドカードimport禁止**: `import java.util.*;` は使用しない

## 2. Spring Boot規約

### 2.1 パッケージ構成

```
product/
├── config/               # 設定クラス
│   └── mybatis/        # MyBatis設定
├── controller/          # REST APIコントローラー
│   └── [domain]/       # 各ドメインごとのコントローラー
├── domain/              # ドメインモデル（Enum、ValueObject等）
│   └── [domain]/       # 各ドメインごとのモデル
├── dto/                 # リクエスト/レスポンスDTO
│   ├── [domain]/       # 各ドメインごとのDTO
│   └── common/         # 共通DTO
├── entity/              # DBエンティティ（データベーステーブルのマッピング）
│   └── [domain]/       # 各ドメインごとのエンティティ
├── mapper/              # MyBatis Mapperインターフェース
│   └── [domain]/       # 各ドメインごとのMapper
├── service/             # ビジネスロジック
│   └── [domain]/       # 各ドメインごとのサービス
├── exception/           # カスタム例外
├── exceptionhandler/    # 例外ハンドラー
├── filter/              # サーブレットフィルター
├── log/                 # ログ関連
│   ├── annotation/     # ログアノテーション
│   └── aspect/         # ログAOP
├── util/                # ユーティリティクラス
└── constant/            # 定数クラス
```

※ [domain]は機能ドメインごとのディレクトリ（例：authentication、user、video、channel等）

### 2.2 コントローラー規約

#### 必須ルール
- **@RestController**と**@RequestMapping**を使用
- **@RequiredArgsConstructor**でDIを実装
- エンドポイントはRESTfulに設計（動詞を使わない）
- バリデーションは**@Valid**で実装

#### 禁止事項
- ビジネスロジックをControllerに記述しない
- 直接Repositoryを呼ばない
- OpenAPIアノテーションをコードに記述しない（YAMLで管理）

```java
@RestController
@RequestMapping("/api/v1/users")
@RequiredArgsConstructor
public class UserController {
    private final UserService userService;
    
    @GetMapping("/{id}")
    public ResponseEntity<UserResponse> getUser(@PathVariable UUID id) {
        return ResponseEntity.ok(userService.findById(id));
    }
}
```

### 2.3 サービス層規約

#### 必須ルール
- **@Serviceアノテーション付与**
- **@RequiredArgsConstructorでDI実装**（コンストラクタインジェクション）
- **@Slf4jでログ出力**（Datadog形式で構造化ログ）
- **@Transactionalの適切な使用**
  - 参照系：`@Transactional(readOnly = true)`
  - 更新系：メソッド単位で`@Transactional`

#### 設計ルール
- **ビジネスロジックの集約**（Controllerに書かない）
- **Repositoryへの依存のみ**（同層のサービス間連携は慎重に）
- **バリデーション処理の実装**
- **例外の適切なスロー**（ビジネス例外を使用）
- **戻り値はエンティティまたはDTO**

#### ログ出力ルール
- キーバリュー形式: `log.info("message=\"{}\" key={}", "msg", value)`
- ログレベルの使い分け（debug/info/warn/error）
- 機密情報はマスキング

#### 禁止事項
- Controller層を直接呼び出さない
- 循環依存を作らない
- 大量データ処理をメモリで行わない

### 2.4 DTO設計規約

#### 必須ルール
- **Lombokアノテーションの活用**
  - `@Data`: getter/setter/toString/equals/hashCode自動生成
  - `@Builder`: ビルダーパターン実装
  - `@NoArgsConstructor`/`@AllArgsConstructor`: コンストラクタ生成の判断基準
    - `@NoArgsConstructor`: フレームワーク要件（JPA、Jackson等）で必要な場合のみ使用
    - `@AllArgsConstructor`: 全フィールドが必須かつイミュータブルな場合に使用
    - 不要なコンストラクタは生成しない（@Builderのみで十分な場合が多い）

#### バリデーションルール
- **Bean Validation使用**
  - `@NotBlank`: 必須文字列
  - `@Size`: 文字列長制限
  - `@Email`: メールアドレス形式
  - `@Pattern`: 正規表現パターン
- **エラーメッセージは日本語で明確に**

#### 命名規則
| DTO種別 | サフィックス | 例 |
|---------|--------------|-----|
| リクエスト | Request | `CreateUserRequest`, `UpdateUserRequest` |
| レスポンス | Response | `UserResponse`, `UserListResponse` |
| 検索条件 | Criteria | `UserSearchCriteria` |
| フォーム | Form | `UserRegistrationForm` |

#### 設計ルール
- **エンティティとの変換メソッドを定義**
  - Request→Entity: `toEntity()` メソッド
  - Entity→Response: `from(Entity)` 静的メソッド
- **不変性を意識**（Responseは`@Builder`で不変に）
- **ネスト構造は最小限に**

#### 禁止事項
- **@Schemaアノテーション不要**（OpenAPIはYAMLで管理）
- エンティティを直接APIレスポンスにしない
- DTOにビジネスロジックを書かない

## 3. OpenAPI仕様書規約

### 3.1 YAMLファイル管理

#### ファイル配置
```
backend/
└── src/main/resources/
    └── api-docs.yaml  # OpenAPI仕様書
```

#### 基本構成
```yaml
openapi: 3.0.3
info:
  title: [PROJECT_NAME] API
  version: 1.0.0
  description: YouTubeチャンネル運用支援API

servers:
  - url: http://localhost:8080
    description: 開発環境
  - url: https://api.[PROJECT_NAME_LOWER].com
    description: 本番環境

paths:
  /api/v1/users/{id}:
    get:
      tags:
        - ユーザー管理
      summary: ユーザー取得
      operationId: getUser
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserResponse'
```

### 3.2 命名規則とルール

#### 必須ルール
- **operationId**: コントローラーメソッド名と一致させる
- **tags**: 日本語で機能グループを明記
- **スキーマ定義**: `components/schemas`に集約
- **エラーレスポンス**: 共通スキーマを使用

#### パスとコントローラーの対応
- YAMLのパス定義 = コントローラーの@RequestMapping
- HTTPメソッド = @GetMapping/@PostMapping等
- パスパラメータ名 = @PathVariable変数名

#### 禁止事項
- コード内にOpenAPIアノテーション（@Operation, @ApiResponse等）を記述しない
- 重複したスキーマ定義を作らない
- YAMLとコードで異なるパス定義をしない

## 4. MyBatis（Repository）規約

### 4.1 インターフェース規約

#### 必須ルール
- **@Mapper**と**@Repository**を付与
- メソッド名は操作内容を明確に表現
- パラメータには**@Param**を付与
- 戻り値はOptional/List/boolean/intを適切に使用

#### 命名規則
| 操作 | プレフィックス | 戻り値 | 例 |
|-----|---------------|--------|-----|
| 単一取得 | selectById | Optional<T> | `selectById(UUID id)` |
| 複数取得 | selectBy/selectAll | List<T> | `selectByStatus(String status)` |
| 存在確認 | existsBy | boolean | `existsByEmail(String email)` |
| 挿入 | insert | int | `insert(User user)` |
| 更新 | update | int | `update(User user)` |
| 削除 | delete/logicalDelete | int | `logicalDelete(UUID id)` |

#### 禁止事項
- SQLをアノテーションで記述しない（XMLファイルで管理）
- 複雑なビジネスロジックをMapperに実装しない

### 4.2 XMLマッピングファイル規約

#### ファイル配置
```
backend/src/main/resources/
└── mapper/
    └── UserMapper.xml  # Mapperインターフェースと同名
```

#### 必須ルール
- **namespace**: Mapperインターフェースの完全修飾名と一致
- **resultMap**: エンティティとテーブルのマッピング定義
- **sqlフラグメント**: 共通カラムは`<sql>`タグで再利用
- **動的SQL**: `<if>`, `<choose>`, `<where>`を適切に使用

#### 命名規則
- resultMap ID: `[エンティティ名]ResultMap`
- sqlフラグメント ID: `[用途]Columns`
- selectのID: Mapperインターフェースのメソッド名と一致

#### 禁止事項
- SELECT * の使用（カラムを明示的に指定）
- ビジネスロジックをSQLに含めない
- 複雑な結合は避けて、シンプルなクエリに分割

## 5. テスト設計方針

### 5.1 仕様ベーステストの原則（最重要）

#### 基本方針
- ❌ **NG**: プロダクトコードの実装を検証する（実装依存テスト）
- ✅ **OK**: 機能仕様書の要求事項を直接テストする（仕様ベーステスト）
- **目的**: リファクタリング耐性の高いテストを書き、デグレーションを防止

#### 実装依存テストの問題例
```java
// ❌ 悪い例：実装詳細をテスト
@Test
void ユーザー作成時にMapperがnullを返してSQLのDEFAULT値が適用される() {
    when(userMapper.findByGoogleId(googleId)).thenReturn(null);
    User result = userService.saveOrUpdateOidcUser(googleId, email, name);
    assertNull(savedUser.getRole());  // ← Javaコードでroleが未設定を確認（実装依存）
}
```

#### 仕様ベーステストの正しい例
```java
// ✅ 良い例：仕様要件をテスト
@Test
void 新規ユーザー登録時にロールはGUESTとして作成される() {
    User result = userService.saveOrUpdateOidcUser(googleId, email, name);
    assertEquals(UserRole.GUEST, result.getRole());  // ← 仕様「roleはGUEST」を検証
}
```

### 5.2 テスト観点の体系化

機能仕様書の各セクションをテストケースに変換します。

| 仕様書セクション | テスト観点 | テストレベル |
|----------------|----------|------------|
| **機能要件** | 各要件を直接テストケース化 | Service層（単体） |
| **API設計** | 各エンドポイントの正常系・異常系 | Controller層（統合） |
| **データモデル** | エンティティ制約、バリデーション | Mapper層（統合） |
| **エラーハンドリング** | 全エラーコードをテストケース化 | Service/Controller層 |
| **セキュリティ** | 認可・脆弱性対策 | Filter/Security層（統合） |

### 5.3 モック方針

#### モック対象
- ✅ **モック化すべき**: 外部API（YouTube API, Gemini API）
- ❌ **モック化すべきでない**: 内部ビジネスロジック、DB処理（TestContainers使用推奨）

#### 判定基準
```java
// ✅ 良い例：外部APIのモック化
when(youtubeApi.getChannelInfo(channelId)).thenReturn(mockChannelInfo);

// ❌ 悪い例：内部ロジックのモック化
when(userMapper.findById(userId)).thenReturn(mockUser);  // ← DB処理は実体テスト推奨
```

#### TestContainersの活用
```java
@Testcontainers
@MybatisTest
class UserMapperTest {
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15");

    @Test
    void ユーザーIDでユーザーを取得できる() {
        // 実際のDBコンテナを使用（モックなし）
        User user = userMapper.findById(testUserId);
        assertThat(user.getName()).isEqualTo("Test User");
    }
}
```

### 5.4 テストパターン

#### Given-When-Thenパターン（BDD）
```java
@Test
void ユーザー登録時にメールアドレスが重複している場合は例外を投げる() {
    // given（前提条件）
    User existingUser = new User("test@example.com");
    when(userMapper.findByEmail(anyString())).thenReturn(Optional.of(existingUser));

    // when（実行）
    User newUser = new User("test@example.com");

    // then（検証）
    assertThatThrownBy(() -> userService.createUser(newUser))
        .isInstanceOf(DuplicateEmailException.class)
        .hasMessageContaining("test@example.com");
}
```

#### AAAパターン（Arrange-Act-Assert）
```java
@Test
void 有効なトークンでユーザー情報を取得できる() {
    // Arrange
    String validToken = "valid.jwt.token";
    User expectedUser = testUserBuilder().build();
    when(jwtUtil.validateToken(validToken)).thenReturn(true);
    when(jwtUtil.getUserIdFromToken(validToken)).thenReturn(expectedUser.getId());

    // Act
    User result = authService.getUserFromToken(validToken);

    // Assert
    assertThat(result).isEqualTo(expectedUser);
}
```

#### テストデータビルダー
```java
// テストデータビルダーの実装例
public class TestUserBuilder {
    private UUID id = UUID.randomUUID();
    private String name = "Test User";
    private String email = "test@example.com";
    private UserRole role = UserRole.GUEST;

    public TestUserBuilder id(UUID id) {
        this.id = id;
        return this;
    }

    public TestUserBuilder name(String name) {
        this.name = name;
        return this;
    }

    public User build() {
        return User.builder()
            .id(id)
            .name(name)
            .email(email)
            .role(role)
            .build();
    }
}
```

### 5.5 カバレッジ目標

#### 目標値
- **全体**: 80%以上（命令カバレッジ）
- **Service層**: 90%以上（最重要）
- **Controller層**: 85%以上
- **分岐カバレッジ**: 75%以上
- **クラスカバレッジ**: 90%以上

#### 除外対象
- `product.entity.*` - エンティティクラス
- `product.dto.*` - DTOクラス
- `product.config.*` - 設定クラス
- `Application.class` - メインメソッド

#### カバレッジ確認方法
```bash
# ローカルでカバレッジレポート生成
./gradlew testWithCoverage
open build/reports/jacoco/test/html/index.html

# カバレッジ閾値チェック
./gradlew jacocoTestCoverageVerification

# フルチェック（Lint + テスト + カバレッジ）
./gradlew fullCheck
```

### 5.6 Test Pyramid（テストピラミッド）

```
            /\
           /E2E\          10%（主要シナリオ）
          /------\
         / 統合   \        20%（API統合、複数クラス連携）
        /----------\
       /   単体     \      70%（クラス単位のロジック）
      /--------------\
```

#### レベル別の役割
- **単体テスト（70%）**: クラス単位のロジック検証、モック活用
- **統合テスト（20%）**: API統合、複数クラス連携、DB統合
- **E2Eテスト（10%）**: 主要なユーザーシナリオ（Playwright/Cypress）

### 5.7 テスト仕様書の作成

#### 必須ルール
- 新機能開発時は、**実装前にテスト仕様書を作成する**
- テンプレート: `documents/templates/test-specification-template.md`
- 配置場所: `documents/features/[機能名]/test-specification.md`

#### テスト仕様書の内容
1. **機能要件テスト**: 仕様書の各要件をテストケース化
2. **API仕様テスト**: 各エンドポイントの正常系・異常系
3. **データモデルテスト**: エンティティ制約、バリデーション
4. **エラーハンドリングテスト**: 全エラーコードのテストケース
5. **セキュリティテスト**: 認可・脆弱性対策
6. **パフォーマンステスト**: レスポンスタイム、並列処理

### 5.8 禁止事項

#### 絶対に避けるべきテストパターン
- ❌ **実装依存テスト**: 実装詳細に依存するテスト
- ❌ **モックだけの実体のないテスト**: 内部ロジックが動作しないテスト
- ❌ **テストのテスト**: テストコード自体が複雑すぎる
- ❌ **無意味なカバレッジ稼ぎ**: 仕様要件に紐付かないテスト
- ❌ **@DisplayNameの使用**: メソッド名を日本語で記述すること

## 6. テスト規約

### 6.1 テスト構成

#### 必須ルール
- **テストクラス名**: `[対象クラス]Test`
- **テストメソッド名**: 日本語で「何を_どういう条件で_どうなる」形式
- **構成**: given-when-thenパターンまたはAAAパターンを使用
- **モック**: Mockitoを使用（外部APIのみ）

#### テストメソッド命名例
```java
@Test
void ユーザー登録時にメールアドレスが重複している場合は例外を投げる() { }

@Test
void 有効期限切れのトークンでアクセスした場合は401エラーを返す() { }
```

#### 禁止事項
- テスト間の依存関係を作らない
- 本番データベースに接続しない
- 外部APIを直接呼び出さない（モックを使用）
- @DisplayNameアノテーションを使用しない（メソッド名を日本語で記述）
```

### 6.2 サービステスト

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    
    @Mock
    private UserMapper userMapper;
    
    @Mock
    private PasswordEncoder passwordEncoder;
    
    @InjectMocks
    private UserService userService;
    
    @Test
    void ユーザー作成時にパスワードが暗号化される() {
        // given
        User user = User.builder()
            .name("New User")
            .email("new@example.com")
            .password("plainPassword")
            .build();
        
        when(userMapper.existsByEmail(anyString())).thenReturn(false);
        when(passwordEncoder.encode("plainPassword")).thenReturn("hashedPassword");
        
        // when
        User created = userService.create(user);
        
        // then
        verify(passwordEncoder).encode("plainPassword");
        assertThat(created.getPassword()).isEqualTo("hashedPassword");
        verify(userMapper).insert(any(User.class));
    }
    
    @Test
    void メールアドレスが重複している場合は例外を投げる() {
        // given
        User user = User.builder()
            .email("duplicate@example.com")
            .build();
        
        when(userMapper.existsByEmail("duplicate@example.com")).thenReturn(true);
        
        // when & then
        assertThatThrownBy(() -> userService.create(user))
            .isInstanceOf(DuplicateEmailException.class)
            .hasMessageContaining("duplicate@example.com");
    }
}
```

## 7. 例外処理規約

### 7.1 例外設計ルール

#### 必須ルール
- **ビジネス例外とシステム例外を分離**
- **エラーコードを定義**（フロントエンド連携用）
- **新規エラーコードは[エラーコード一覧](../error-codes.md)に必ず追記**
- **@RestControllerAdviceでグローバルハンドリング**
- **適切なHTTPステータスコードを返す**

#### 例外クラス命名
| 種類 | サフィックス | 例 |
|------|------------|-----|
| ビジネス例外 | Exception | `UserNotFoundException` |
| バリデーション例外 | ValidationException | `EmailValidationException` |
| システム例外 | SystemException | `DatabaseSystemException` |

#### HTTPステータスマッピング
- 400 Bad Request: バリデーションエラー
- 401 Unauthorized: 認証エラー
- 403 Forbidden: 認可エラー
- 404 Not Found: リソース不在
- 409 Conflict: 重複エラー
- 500 Internal Server Error: システムエラー

### 7.2 エラーレスポンス形式

```json
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "User not found",
    "details": {}
  },
  "timestamp": "2025-01-08T10:00:00"
}
```

#### 禁止事項
- 例外メッセージに機密情報を含めない
- スタックトレースを本番環境で公開しない
- catchブロックで例外を握りつぶさない

## 8. 開発時の実装前確認事項

### 8.1 必須確認項目（DRY原則の遵守）

#### ログ出力処理の確認
- **AOPによる自動ログ出力を理解する**
  - `RequestResponseLoggingAspect`: 全コントローラーメソッドのリクエスト/レスポンスを自動記録
  - `SqlLoggingInterceptor`: 全MyBatis SQLの実行ログを自動記録
  - `MDCFilter`: トレースID、ユーザーID、処理時間を自動設定

- **重複ログ出力の禁止**
  - 自動出力される内容（リクエスト/レスポンス、SQL、実行時間）の手動記録禁止
  - 必要な追加ログのみを実装（外部API呼び出し、重要な業務処理等）

#### 例外処理の確認
- **ExceptionHandlerによる統一管理を活用**
  - `ControllerExceptionHandler`: Controller層の例外を自動処理
  - `FilterExceptionHandler`: Filter層の例外を自動処理

- **Try-Catchの適切な使用**
  - 基本的にTry-Catchは不要（ExceptionHandlerが自動処理）
  - 特殊な例外処理が必要な場合のみTry-Catchを使用
  - ビジネス例外は適切にスローし、ExceptionHandlerに処理を委譲

#### ユーティリティクラスの活用
- **product.utilパッケージの必須確認**
  - `SecurityUtils`: ユーザーID取得、認証確認等のセキュリティ関連処理
  - `JwtUtil`: JWTトークンの生成・検証処理
  - `CookieUtil`: Cookie操作の共通処理

- **車輪の再発明の禁止**
  - 既存ユーティリティクラスの機能は再実装しない
  - 新規共通処理はutilパッケージに追加を検討
  - DRY原則を徹底し、コードの重複を避ける

### 8.2 開発フロー

1. **実装前チェック（必須）**
   ```
   - [ ] product.utilパッケージの既存実装を確認
   - [ ] ログ出力がAOPで自動化されていることを確認
   - [ ] ExceptionHandlerの処理対象を確認
   - [ ] 関連する既存コードを検索・確認
   ```

2. **実装中の注意点**
   - 自動ログ出力を考慮し、必要最小限のログのみ追加
   - 例外は適切にスローし、捕捉は最小限に
   - 既存ユーティリティを最大限活用

3. **レビュー前チェック**
   - 重複コードがないことを確認
   - 不要なTry-Catchがないことを確認
   - 手動ログ出力が適切であることを確認

### 8.5 警告抑制

#### 8.5.1 @SuppressWarningsの使用原則
- 原則として、警告は抑制せず根本原因を修正する
- ただし、以下の場合のみ例外的に使用を許可する

#### 8.5.2 許可されるケース
**Mockitoテストでの型安全性警告**
- `RestTemplate.exchange()`と`ParameterizedTypeReference`の組み合わせ
- Mockitoのリフレクション機構による制約のため、警告が避けられない
- この場合に限り`@SuppressWarnings("unchecked")`の使用を許可

**例:**
```java
@Test
@SuppressWarnings("unchecked")
void マイチャンネルID取得_正常系() {
    when(restTemplate.exchange(
            anyString(),
            eq(HttpMethod.GET),
            isNull(),
            any(ParameterizedTypeReference.class)
    )).thenReturn(ResponseEntity.ok(mockResponse));
}
```

#### 8.5.3 禁止事項
- 上記以外の警告抑制
- クラスレベルでの広範囲な抑制（メソッドレベルに限定すること）
- 複数の警告タイプを同時に抑制（例: `@SuppressWarnings({"unchecked", "rawtypes"})`）

## チェックリスト

### AIがコード生成時に確認すること

#### 実装前確認（最優先）
- [ ] product.utilパッケージの既存実装を確認済み
- [ ] AOPによる自動ログ出力の仕組みを理解済み
- [ ] ExceptionHandlerによる例外処理を理解済み
- [ ] 類似機能の既存実装を検索・確認済み

#### 基本設計
- [ ] Google Java Style Guideに準拠している
- [ ] パッケージ構成が規約に従っている（service/implなし）
- [ ] 命名規則に従っている（クラス、メソッド、変数）

#### コントローラー層
- [ ] @RestControllerと@RequestMappingを使用
- [ ] RESTfulなエンドポイント設計（動詞を使わない）
- [ ] ビジネスロジックを含まない
- [ ] バリデーションは@Validで実装

#### サービス層
- [ ] @Service/@RequiredArgsConstructor/@Slf4jを付与
- [ ] @Transactionalを適切に使用（読み取り専用の指定）
- [ ] ビジネスロジックを集約
- [ ] 適切なログ出力（Datadog形式: key=value）
- [ ] 不要なTry-Catchを使用していない

#### DTO設計
- [ ] 命名規則に従っている（Request/Response/Criteria）
- [ ] Bean Validationでバリデーション実装
- [ ] @Schemaアノテーションを使用していない（YAMLで管理）
- [ ] エンティティとの変換メソッドを実装

#### OpenAPI/MyBatis
- [ ] api-docs.yamlとコードの整合性が取れている
- [ ] MyBatis XMLファイルでSQL管理
- [ ] SELECT * を使用していない
- [ ] N+1問題を回避している

#### テスト
- [ ] テストメソッド名が日本語
- [ ] given-when-thenパターンで構成
- [ ] 境界値・異常系のテストを含む
- [ ] Mockitoでモック化

#### セキュリティ/品質
- [ ] 例外メッセージに機密情報を含まない
- [ ] 新規エラーコードをエラーコード一覧に追記
- [ ] 環境変数で秘密情報を管理
- [ ] 不要なコメントアウトがない
- [ ] パフォーマンスを考慮した実装
- [ ] DRY原則を遵守している

## 7. ログ出力設計・実装規約

### 7.1 自動ログ出力の仕組み

#### 統合リクエスト・レスポンスログ
- **対象**: 全てのコントローラーメソッド
- **自動出力**: アノテーション不要
- **出力内容**: リクエスト詳細、レスポンス詳細、メソッド実行時間（ミリ秒）
- **設定**: `logging.request-response.*`で制御

#### SQLログ
- **対象**: 全てのMyBatis SQL実行
- **自動出力**: MyBatisインターセプターで自動処理
- **出力内容**: 実行SQL、パラメータ、SQL実行時間（ミリ秒）
- **設定**: `logging.sql.*`で制御

#### MDCフィルター
- **対象**: 全てのHTTPリクエスト
- **自動出力**: フィルターによる自動処理
- **出力内容**: トレースID、ユーザーID、リクエスト処理時間（ミリ秒）

### 7.2 実行時間ログの詳細仕様

#### 実行時間フィールドの使い分け
```
request_duration_ms      # リクエスト全体の処理時間（MDCFilter）
execution_time_ms        # メソッド実行時間（RequestResponseLoggingAspect）
sql_execution_time_ms    # SQL実行時間（SqlLoggingInterceptor）
```

#### MDC（Mapped Diagnostic Context）での自動連携
- 全ての実行時間は自動的にMDCに設定される
- トレースID、ユーザーIDと合わせて分散ログで追跡可能
- DataDog等のログ集計ツールで自動的に構造化される

### 7.3 各機能で追加すべきログ

#### 必須ログ（自動出力）
- **APIリクエスト/レスポンス**: 自動出力（設定可能）
- **SQL実行**: 自動出力（設定可能）
- **エラー**: 例外処理で自動出力

#### 推奨ログ（手動追加）
- **外部API呼び出し**: 明示的にINFOレベルで記録
- **状態変更**: データ更新前後の状態をDEBUGレベルで記録
- **重要な業務処理**: ビジネス例外処理時のコンテキスト情報

#### 禁止ログ
- **大量データ**: ファイル内容、画像データの全量出力禁止
- **重複ログ**: 自動出力される内容の手動重複出力禁止
- **不必要な詳細**: 既に自動ログで記録される実行時間の手動出力禁止

### 7.4 ログレベル使い分けの詳細ルール

#### ERROR
- システムエラー、予期しない例外
- SQL実行エラー、外部API連携エラー
- セキュリティ関連のエラー

#### WARN
- 遅延処理（SQL: 1秒以上、リクエスト: 1秒以上）
- 業務例外（バリデーションエラー等）
- 非推奨機能の使用

#### INFO
- 重要な業務イベント（ログイン、決済、データ更新）
- API正常完了（実行時間500ms以上）
- SQL正常完了（実行時間100ms以上）

#### DEBUG
- 詳細な処理フロー、変数の値
- 高速処理（実行時間100ms未満）
- 開発・デバッグ用の詳細情報

### 7.5 ログ出力内容

#### JSON形式でのデータ記録
- リクエスト・レスポンスボディはJSON形式で記録
- 開発環境では機密情報も含めて全て記録（デバッグのため）
- 運用環境での機密情報管理は別途検討

#### 記録される情報
```
- リクエスト: HTTPメソッド、パス、クエリパラメータ、リクエストボディ
- レスポンス: ステータスコード、レスポンスボディ
- 実行時間: ミリ秒単位で各処理の実行時間
- ユーザー情報: JWTトークンから抽出されたユーザーID
- トレース情報: リクエスト追跡用のトレースIDとスパンID
```

### 7.6 設定制御

#### application.yml設定例
```yaml
logging:
  # 新機能のログ制御
  request-response:
    enabled: true           # リクエスト・レスポンスログ有効/無効
  
  sql:
    enabled: true          # SQLログ有効/無効
    slow-query-threshold: 1000  # 遅延クエリ判定（ミリ秒）
    max-sql-length: 2000   # SQL文字列長制限
    log-parameters: true   # パラメータ埋め込み
  
  trace-id-length: 12      # トレースID長
  slow-request-threshold: 1000    # 遅延リクエスト判定
  info-request-threshold: 500     # INFO出力しきい値
```

### 7.7 DataDog連携仕様

#### 出力フォーマット
- **Key-Value形式**: DataDog標準形式で自動構造化
- **標準フィールド**: timestamp, level, service, env, trace_id, user_id
- **実行時間フィールド**: 全て`_ms`サフィックスで統一

#### ログ集約・分析
- **トレース追跡**: trace_idで分散処理を一元追跡
- **パフォーマンス分析**: 実行時間フィールドで自動メトリクス生成
- **エラー監視**: エラーレベル・エラータイプで自動アラート対応

### 7.8 実装時のチェックポイント

#### 必須確認事項
- [ ] 自動ログ出力が有効になっている
- [ ] 機密情報がマスキングされている
- [ ] ログレベルが適切に設定されている
- [ ] 大量ログによる容量圧迫がない

#### 推奨確認事項
- [ ] 外部API呼び出しが明示的にログ出力されている
- [ ] 重要な状態変更処理でログが出力されている
- [ ] ビジネス例外処理時にコンテキスト情報が記録されている

#### 禁止事項の確認
- [ ] 大量データ（画像・ファイル）が出力されていない
- [ ] 自動出力される内容を手動で重複出力していない
- [ ] 不必要な手動実行時間測定を行っていない

## 9. Flywayマイグレーション規約

### 9.1 基本方針

- **Flywayによるデータベースマイグレーション管理**を採用
- **バージョン管理されたSQLファイル**でスキーマ変更を追跡
- **チーム開発でのバージョン不整合を防止**するための厳格なルール

### 9.2 命名規則

#### ファイル名形式

```
V{連番}__{説明}.sql

例:
V001__initial_schema.sql
V002__add_token_index.sql
V003__create_channel_keyword_tables.sql
V010__add_user_profile_columns.sql
```

#### 命名ルール

- **プレフィックス**: 必ず `V` で開始（大文字）
- **連番**: 3桁以上のゼロ埋め整数（001, 002, ..., 010, 011, ...）
- **セパレータ**: 連番と説明の間は `__`（アンダースコア2つ）
- **説明**: スネークケース、動詞から始める（create, add, drop, alter等）
- **拡張子**: `.sql`

#### 説明の命名パターン

| 操作 | パターン | 例 |
|------|---------|-----|
| テーブル作成 | `create_[テーブル名]_table` | `create_users_table.sql` |
| カラム追加 | `add_[カラム名]_to_[テーブル名]` | `add_email_to_users.sql` |
| インデックス追加 | `add_[カラム名]_index` | `add_token_index.sql` |
| テーブル削除 | `drop_[テーブル名]_table` | `drop_old_logs_table.sql` |
| カラム変更 | `alter_[カラム名]_in_[テーブル名]` | `alter_status_in_orders.sql` |
| リファクタリング | `refactor_[対象]` | `refactor_channel_concept_settings.sql` |

### 9.3 バージョン番号の決定方法

#### 基本ルール

1. **mainブランチの最新バージョン + 1**を使用
2. **欠番は許可しない**（連続した番号を維持）
3. **他のPRとの競合を常に意識**

#### 確認コマンド

```bash
# mainブランチの最新状態を取得
git pull origin main

# マイグレーションファイルの一覧を確認
ls backend/src/main/resources/db/migration/

# 最新のバージョン番号を確認（例: V009が最新）
# → 次に使用する番号は V010
```

### 9.4 PR作成前の必須手順

#### Step 1: mainの最新状態を取得

```bash
git pull origin main
```

#### Step 2: 最新バージョン番号を確認

```bash
ls backend/src/main/resources/db/migration/
```

出力例:
```
V001__initial_schema.sql
V002__add_token_index.sql
...
V009__create_channel_concepts_table.sql  ← 最新
```

この場合、次に使用すべきバージョン番号は **V010**

#### Step 3: 自分のマイグレーションファイルの番号を確認

- 自分が作成したファイルのバージョン番号を確認
- **mainの最新番号より大きい**ことを確認

#### Step 4: バージョン重複時の対処

バージョン番号が重複している場合は、ファイル名を変更してコミット:

```bash
# 例: V005からV010に変更
mv backend/src/main/resources/db/migration/V005__my_migration.sql \
   backend/src/main/resources/db/migration/V010__my_migration.sql

# 変更をコミット
git add .
git commit -m "fix: FlywayマイグレーションバージョンをV010に変更（mainとの競合回避）"
git push
```

### 9.5 マージ前の再確認

#### PR承認後、マージ直前の確認

```bash
# mainの最新状態を再取得
git pull origin main

# マイグレーションファイルを再確認
ls backend/src/main/resources/db/migration/
```

- 他のPRが先にマージされていないか確認
- バージョン重複が発生している場合は、再度番号を振り直す

### 9.6 複数PR同時マージ時の注意事項

#### 基本ルール

- **先にマージされたPRが優先**
- 後からマージするPRは番号を振り直す必要がある
- マージ競合が発生しやすいため、**レビュー・マージ速度を意識**

#### 競合例

**状況**:
- PR A: `V010__add_user_roles.sql` を追加
- PR B: `V010__create_comments_table.sql` を追加（同じV010）

**対処**:
1. PR Aが先にマージされた場合
2. PR Bは `V010` → `V011` に変更してマージ

### 9.7 マイグレーションファイルの内容規約

#### SQLの記述ルール

- **1ファイル = 1つの論理的変更**
- **冪等性の確保**: `IF NOT EXISTS` 等を使用
- **ロールバック用コメント**: 必要に応じて手動ロールバック手順を記載
- **トランザクション**: デフォルトで有効（Flyway管理）

#### 例: テーブル作成

```sql
-- V010__create_comments_table.sql

CREATE TABLE IF NOT EXISTS comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_comments_user_id ON comments(user_id);

-- ロールバック手順（手動実行が必要な場合）
-- DROP TABLE IF EXISTS comments;
```

#### 例: カラム追加

```sql
-- V011__add_profile_image_to_users.sql

ALTER TABLE users
ADD COLUMN IF NOT EXISTS profile_image_url VARCHAR(512);

-- ロールバック手順
-- ALTER TABLE users DROP COLUMN IF EXISTS profile_image_url;
```

### 9.8 禁止事項

#### 絶対に実行してはいけないこと

- ❌ **既に実行済みのマイグレーションファイルを変更・削除**
  - Flywayのチェックサムエラーが発生し、マイグレーションが失敗する
  - 既にデプロイ済みの環境で問題が発生する

- ❌ **mainブランチの確認なしにマイグレーションファイルを作成**
  - バージョン番号の重複が発生する
  - 他のPRとの競合でマージできなくなる

- ❌ **バージョン番号の欠番**
  - 例: `V001, V002, V005`（V003, V004が欠けている）
  - Flywayのバージョン管理が破綻する

- ❌ **命名規則違反**
  - 例: `v001__migration.sql`（小文字のv）
  - 例: `V001_migration.sql`（アンダースコア1つ）
  - Flywayが認識できず、実行されない

### 9.9 トラブルシューティング

#### 問題: バージョン番号が重複してマージできない

**解決策**:
```bash
# mainの最新状態を取得
git pull origin main

# マイグレーションファイルの番号を変更
mv backend/src/main/resources/db/migration/V010__my_migration.sql \
   backend/src/main/resources/db/migration/V012__my_migration.sql

# コミット・プッシュ
git add .
git commit -m "fix: FlywayマイグレーションバージョンをV012に変更"
git push
```

#### 問題: Flywayのチェックサムエラー

**原因**: 既に実行済みのマイグレーションファイルを変更した

**解決策**:
- **本番環境**: 絶対に既存ファイルを変更しない（新しいマイグレーションファイルで修正）
- **開発環境**: データベースをリセットして再マイグレーション

```bash
# 開発環境でのリセット方法
docker-compose down -v
docker-compose up -d
./gradlew flywayMigrate
```

### 9.10 チェックリスト

#### マイグレーションファイル作成時

- [ ] `git pull origin main` で最新状態を取得済み
- [ ] `backend/src/main/resources/db/migration/` の最新バージョンを確認済み
- [ ] ファイル名が命名規則に従っている（`V{連番}__{説明}.sql`）
- [ ] バージョン番号が重複していない
- [ ] SQLが冪等性を確保している（`IF NOT EXISTS` 等）
- [ ] ロールバック手順をコメントで記載済み

#### PR作成時

- [ ] mainの最新バージョン番号を再確認済み
- [ ] 自分のマイグレーションファイルの番号が正しい
- [ ] PRの説明にマイグレーション内容を記載済み

#### マージ前

- [ ] 他のPRが先にマージされていないか確認
- [ ] バージョン重複が発生していないか最終確認
- [ ] 必要に応じて番号を振り直し済み