# 共通コーディング規約

フロントエンド・バックエンド共通のコーディング規約と開発ルールです。

## 基本原則

- 一貫性: プロジェクト全体で統一されたスタイル
- 可読性: 他の開発者（人間・AI）が理解しやすいコード
- 保守性: 変更・拡張が容易な設計
- セキュリティ: 脆弱性を作らない実装

## 1. Git/GitHub 規約

### 1.1 コミットメッセージ

#### フォーマット

```
<type>: <subject>

[optional body]

[optional footer]
```

#### タイプ一覧

| タイプ   | 説明               | 例                                      |
| -------- | ------------------ | --------------------------------------- |
| feat     | 新機能追加         | `feat: ユーザー認証機能を追加`          |
| fix      | バグ修正           | `fix: ログイン時のエラーを修正`         |
| docs     | ドキュメント変更   | `docs: API仕様書を更新`                 |
| style    | コードスタイル変更 | `style: インデントを修正`               |
| refactor | リファクタリング   | `refactor: UserServiceのロジックを整理` |
| test     | テスト追加・修正   | `test: UserControllerのテストを追加`    |
| chore    | ビルド・補助ツール | `chore: 依存関係を更新`                 |
| perf     | パフォーマンス改善 | `perf: クエリを最適化`                  |

#### ルール

- subject 行は 50 文字以内
- 動詞から始める（日本語の場合は体言止め）
- 本文は 72 文字で改行

### 1.2 ブランチ戦略

#### 命名規則（統一）

```
[タイプ]/[作業内容]-[Issue番号]
```

#### タイプ一覧

- `feature/` - 新機能開発
- `fix/` - バグ修正
- `docs/` - ドキュメント更新
- `refactor/` - リファクタリング
- `test/` - テスト追加・修正

#### ルール

- kebab-case 使用（`feature/user-auth-123`）
- Issue 番号は必須（末尾に配置）
- 簡潔で説明的な名前

### 1.3 Pull Request

#### PR テンプレート

```markdown
## 概要

<!-- このPRで何を実装/修正したか簡潔に記述 -->

## 目的

<!-- なぜこの変更が必要なのか -->

## 変更内容

<!-- 主な変更点を箇条書きで -->

-
-

## チェックリスト

- [ ] テストを実行し、すべてパスすることを確認
- [ ] ドキュメントを更新（必要な場合）
- [ ] コードレビューの準備完了

## 関連 Issue

Closes #
```

#### 必須項目

- **概要**: 何を実装/修正したか（1-2 文）
- **目的**: なぜ必要か
- **変更内容**: 箇条書きで主要な変更点
- **テスト**: 実施したテスト内容
- **関連 Issue**: `Closes #123`形式でリンク

## 2. ファイル命名規則

| 言語/フレームワーク | ファイル種別   | 命名規則   | 例                        |
| ------------------- | -------------- | ---------- | ------------------------- |
| Java                | クラス         | PascalCase | `UserService.java`        |
| TypeScript/React    | コンポーネント | PascalCase | `UserProfile.tsx`         |
| TypeScript/React    | ユーティリティ | kebab-case | `date-utils.ts`           |
| TypeScript/React    | カスタムフック | kebab-case | `use-auth.ts`             |
| CSS/SCSS            | スタイル       | kebab-case | `user-profile.module.css` |
| Markdown            | ドキュメント   | kebab-case | `api-specification.md`    |

## 3. コメント規約

### 3.1 JavaDoc（バックエンド）

```java
/**
 * ユーザー情報を管理するサービスクラス
 *
 * @author 開発チーム
 * @since 1.0.0
 */
@Service
public class UserService {

    /**
     * 指定されたIDのユーザーを取得します
     *
     * @param id ユーザーID
     * @return ユーザー情報
     * @throws UserNotFoundException ユーザーが存在しない場合
     */
    public User findById(UUID id) {
        // 実装
    }
}
```

#### 必須コメント

- **public メソッド**: 目的と使用方法
- **複雑なロジック**: 処理の意図
- **外部 API 連携**: 仕様の参照先

### 3.2 JSDoc（フロントエンド）

````typescript
/**
 * チャンネル情報を表示するカードコンポーネント
 *
 * @component
 */
interface ChannelCardProps {
  /** 表示するチャンネル情報 */
  channel: Channel;
  /** 編集ボタンクリック時のコールバック */
  onEdit?: (id: string) => void;
  /** ローディング状態 */
  isLoading?: boolean;
}
````

### 3.3 TODO/FIXME コメント

```typescript
// TODO: [期限] 実装内容
// TODO: 2025-02-01 ページネーション機能を実装

// FIXME: [優先度] 修正内容
// FIXME: [HIGH] N+1問題を解決する

// NOTE: 重要な補足説明
// NOTE: このロジックはYouTube API v3の仕様に依存

// HACK: 一時的な対処
// HACK: キャッシュの問題を回避するためのワークアラウンド
```

#### ルール

- 期限/優先度は必須
- Issue 番号があれば記載
- 定期的にレビューして削除
- 禁止事項：コメントアウトされたコードの放置

## 4. 環境変数規約

### 4.1 命名規則

```bash
# 形式: [PREFIX]_[CATEGORY]_[NAME]

# データベース関連
DATABASE_URL=postgresql://user:pass@localhost:5432/db
DATABASE_MAX_CONNECTIONS=100

# API関連
API_BASE_URL=https://api.example.com
YOUTUBE_API_KEY=xxx
GEMINI_API_KEY=xxx
STRIPE_API_KEY=xxx

# 認証関連
AUTH_JWT_SECRET=xxx
AUTH_TOKEN_EXPIRY=3600

# Next.js公開環境変数
NEXT_PUBLIC_API_URL=http://localhost:8080
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
```

#### カテゴリ別プレフィックス

- **DATABASE\_**: データベース関連
- **API\_**: 外部 API 関連
- **AUTH\_**: 認証関連
- **NEXT*PUBLIC***: Next.js 公開変数（フロントエンドで使用）

#### ルール

- UPPER_SNAKE_CASE 使用
- 説明的な名前
- 機密情報は.env.local に記載
- .env.example に必須変数を列挙（値なし）

### 4.2 環境変数ファイル

```bash
.env.local          # ローカル開発（Git除外）
.env.development    # 開発環境共通設定
.env.test          # テスト実行時の設定
.env.production    # 本番環境設定（機密情報は含めない）
.env.example       # 必須環境変数のテンプレート（Git管理）
```

#### セキュリティルール

- API キー等は絶対に Git にコミットしない
- 本番の機密情報は環境変数サービスで管理
- .env.local は.gitignore に必ず含める

## 5. セキュリティ規約

### 5.1 秘密情報の管理

```typescript
// 悪い例：ハードコーディング
const API_KEY = "sk_test_abcd1234";

// 良い例：環境変数から取得
const API_KEY = process.env.STRIPE_API_KEY;

// 悪い例：ログに出力
console.log(`API Key: ${apiKey}`);

// 良い例：マスキング
console.log(`API Key: ${maskSecret(apiKey)}`); // sk_test_****1234
```

#### 必須ルール

- **環境変数で管理**（ハードコーディング禁止）
- **ログ出力時はマスキング**
- **Git にコミットしない**（.gitignore 設定）
- **クライアントサイドに露出させない**

### 5.2 入力検証

```java
// バックエンド: Bean Validation
public class CreateUserRequest {
    @NotBlank(message = "名前は必須です")
    @Size(max = 100, message = "名前は100文字以内")
    private String name;

    @Email(message = "有効なメールアドレスを入力してください")
    private String email;

    @Pattern(regexp = "^(?=.*[A-Za-z])(?=.*\\d)[A-Za-z\\d@$!%*?&]{8,}$")
    private String password;
}
```

```typescript
// フロントエンド: Zodによる検証
const userSchema = z.object({
  name: z
    .string()
    .min(1, "名前は必須です")
    .max(100, "名前は100文字以内で入力してください"),
  email: z.string().email("有効なメールアドレスを入力してください"),
  password: z
    .string()
    .regex(
      /^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d@$!%*?&]{8,}$/,
      "パスワードは8文字以上で英数字を含む必要があります"
    ),
});
```

#### 必須実装

- **バックエンド**: Bean Validation（@NotBlank, @Email 等）
- **フロントエンド**: Zod/Yup によるスキーマ検証
- **SQL インジェクション対策**: パラメータ化クエリ使用
- **XSS 対策**: 出力エスケープ

## 6. パフォーマンス規約

### 6.1 N+1 問題の回避

```java
// 悪い例：N+1クエリ
List<User> users = userMapper.selectAll();
for (User user : users) {
    List<Channel> channels = channelMapper.selectByUserId(user.getId());
    user.setChannels(channels);
}

// 良い例：JOIN or バッチ取得
// MyBatis: resultMapで関連を定義
<resultMap id="userWithChannels" type="User">
    <id property="id" column="user_id"/>
    <result property="name" column="user_name"/>
    <collection property="channels" ofType="Channel">
        <id property="id" column="channel_id"/>
        <result property="name" column="channel_name"/>
    </collection>
</resultMap>
```

```typescript
// フロントエンド：データフェッチの最適化
// 悪い例：ウォーターフォール
const user = await fetchUser(id);
const channels = await fetchChannels(user.id);

// 良い例：並列実行
const [user, channels] = await Promise.all([fetchUser(id), fetchChannels(id)]);
```

#### 必須ルール

- **N+1 問題の回避**: JOIN or バッチ取得使用
- **インデックス設計**: 頻繁に検索されるカラムに設定
- **ページネーション**: 大量データは必ずページング
- **不要なカラム除外**: SELECT \* 禁止

### 6.2 キャッシング戦略

```java
// Spring Cache
@Service
public class ChannelService {

    @Cacheable(value = "channels", key = "#id")
    public Channel findById(String id) {
        return channelMapper.selectById(id);
    }

    @CacheEvict(value = "channels", key = "#channel.id")
    public void update(Channel channel) {
        channelMapper.update(channel);
    }
}
```

```typescript
// Next.js キャッシング
async function ChannelPage({ params }) {
  // 1時間キャッシュ
  const channel = await fetch(`/api/channels/${params.id}`, {
    next: { revalidate: 3600 },
  });

  return <ChannelDetails channel={channel} />;
}
```

#### キャッシュレベル

- **ブラウザキャッシュ**: 静的アセット
- **CDN キャッシュ**: 公開コンテンツ
- **アプリケーションキャッシュ**: Spring Cache/React Query
- **データベースキャッシュ**: Redis 等

## チェックリスト

### AI がコード生成時に確認すること

#### Git/GitHub

- [ ] コミットメッセージが`<type>: <subject>`形式
- [ ] タイプが正しい（feat/fix/docs/style/refactor/test/chore/perf）
- [ ] subject 行が 50 文字以内
- [ ] ブランチ名が kebab-case で規約に準拠
- [ ] PR テンプレートに従って記載

#### 環境変数

- [ ] 命名規則`[PREFIX]_[CATEGORY]_[NAME]`に従っている
- [ ] UPPER_SNAKE_CASE 使用
- [ ] 機密情報は.env.local に記載
- [ ] .env.example に必須変数を列挙（値なし）
- [ ] 適切なプレフィックス使用（DATABASE*/API*/AUTH\_等）

#### セキュリティ

- [ ] API キー等がハードコーディングされていない
- [ ] 環境変数で秘密情報を管理
- [ ] ログ出力時はマスキング処理
- [ ] 入力検証が実装されている（サーバー側必須）
- [ ] SQL インジェクション対策（パラメータ化クエリ）
- [ ] XSS 対策（出力エスケープ）

#### パフォーマンス

- [ ] N+1 問題が発生していない
- [ ] 適切なキャッシュ戦略を実装
- [ ] 並列処理可能な箇所は Promise.all 使用
- [ ] ページネーションを実装（大量データ時）
- [ ] インデックスが適切に設定されている

#### コード品質

- [ ] コメント規約に従っている（JavaDoc/JSDoc）
- [ ] TODO/FIXME には期限/優先度を記載
- [ ] console.log/System.out.println が残っていない
- [ ] コメントアウトされたコードがない
- [ ] エラーハンドリングが適切
