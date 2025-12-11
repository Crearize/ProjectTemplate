# フロントエンドコーディング規約

[技術スタック](../../architecture/tech-stack.md#フロントエンド)に基づいたフロントエンド開発のコーディング規約です。

## 基本方針

- 型安全性を最優先（TypeScript strictモード）
- パフォーマンスを意識した実装
- アクセシビリティに配慮
- AIツールが理解しやすいコンポーネント設計

## 開発ツール

### パッケージマネージャー

- **pnpm**を使用（npmやyarnは使用しない）
- ディスク容量を節約し、高速なインストールを実現
- `pnpm-workspace.yaml`でモノレポ管理可能

### リンター・フォーマッター

- **Biome**を使用（ESLint + Prettierの代替）
- 高速で統一されたリントとフォーマット
- `biome.json`で設定管理

### APIクライアント生成

- **Orval**を使用（OpenAPIからTypeScriptクライアントを自動生成）
- OpenAPI仕様書（YAML/JSON）から型安全なAPIクライアントを生成
- 設定ファイル：`orval.config.ts`
- 生成先：`src/lib/api/generated/`

### 認証管理（Firebase Auth）

- **iron-session**を使用してFirebase IDトークンを安全に管理
- Server Actionsでの認証情報アクセスに対応
- Cookie暗号化により、XSS・CSRF攻撃から保護

#### Orval設定例（クライアントサイド直接APIコール時）
```typescript
// orval.config.ts
import { defineConfig } from 'orval';

export default defineConfig({
  api: {
    input: {
      '../openapi/openapi.yaml' // OpenAPI仕様書のパス
    }, 
    output: {
      target: '.lib/api/generated/api.ts',
      schemas: '.lib/api/generated/models',
      mode: 'split',
      client: 'react-query', // React Queryフックを生成
      override: {
        mutator: {
          path: 'src/lib/api/client.ts',
          name: 'customClient',
        },
      },
    },
  },
});
```

## 1. 環境変数管理方針

### 1.1 基本原則

- 環境変数は使用する機能・モジュールごとに管理する
- 全体で共有する集約的な設定ファイル（lib/config/index.ts等）は作成しない
- 各モジュールが必要とする環境変数は、そのモジュール内で定義する

### 1.2 実装例

```typescript
// ✅ 良い例：lib/api-client.ts（API通信機能を提供）
const API_BASE_URL = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8080'

export async function fetchHealth() {
  const response = await fetch(`${API_BASE_URL}/api/v1/health`)
  // ...
}

// ❌ 悪い例：lib/config/index.ts（設定の集約だけが目的）
export const config = {
  api: { baseUrl: process.env.NEXT_PUBLIC_API_URL },
  app: { name: process.env.NEXT_PUBLIC_APP_NAME },
  // ... すべての設定を1箇所に集約
}
```

### 1.3 この方針の利点

- 各モジュールの依存関係が明確
- 不要になった環境変数の削除が容易
- コードの独立性が高まる
- テストの際のモック化が容易

## 2. TypeScript基本規約

### 2.1 必須設定

#### tsconfig.json
- **strict: true** 必須（型安全性を保証）
- **noUnusedLocals: true**（未使用変数を禁止）
- **noUnusedParameters: true**（未使用パラメータを禁止）
- **noImplicitReturns: true**（暗黙のreturnを禁止）

### 2.2 型定義ルール

#### 必須ルール
- **any型の使用禁止**（unknown型を使用）
  - せめて可能なら`as`でキャストする
- **型推論に頼らず明示的に型定義**
- **interface優先**（typeはユニオン型・交差型のみ）
- **戻り値の型を明示**
****- **JSX.Element型注釈は使用しない**（TypeScriptが自動推論するため不要）
- **1ファイル1コンポーネント**（複数コンポーネントを同一ファイルに含めない）
  - 内部専用のコンポーネントも別ファイルに分離する
  - 同一ファイルに複数コンポーネントがあると可読性が低下するため
  - 条件分岐による表示切り替えは、早期リターンパターンのコンポーネントに抽出する

#### 命名規則
| 要素 | 規則 | 例 |
|------|------|-----|
| インターフェース | PascalCase | `UserData`, `ChannelConfig` |
| 型エイリアス | PascalCase | `ApiResponse`, `FormState` |
| ジェネリクス | 単一大文字 | `T`, `K`, `V` |
| 列挙型 | PascalCase | `UserRole`, `Status` |

## 3. 開発中コメント規約

### 3.1 仮実装コメント規約

#### 必須ルール
- **仮で用意している画面や機能には必ず意図をコメントで記載**
- **将来の実装計画を明記**
- **@deprecatedタグとTODO・Issue番号を併用**

#### プロトタイプ形式

```typescript
/**
 * プロトタイプ：[機能名]
 * 目的：[デザイン検討/UX検証/技術検証など]
 * ステータス：[今後の予定]
 */
```

#### 実装例

```typescript
/**
 * プロトタイプ：動画分析結果表示
 * 目的：デザイナーとのUI確認とレイアウト検証
 * ステータス：デザイン確定後に本実装予定
 */
export const VideoAnalysisPreview = () => {
  // プロトタイプ：サンプルデータで表示確認
  return <div>分析結果モックアップ</div>;
};
```


#### 禁止事項
- 理由や期限のない仮実装コメント
- 「TODO: 後で直す」のような曖昧なコメント

## 4. React Hooks規約

### 4.1 基本ルール

#### 必須ルール
- **Hooks呼び出しはトップレベルのみ**（条件分岐内での使用禁止）
- **カスタムフックは"use"プレフィックス必須**
- **依存配列を正確に指定**（ESLint rules-of-hooksで検証）
- **useEffectのクリーンアップ関数を適切に実装**
- **React.forwardRefは使用しない**
  - 将来のReactリリースで非推奨化される予定
  - 宣言的UI思想に基づき、propsとstateでの制御を優先
  - 直接DOM操作が必要な場合のみ例外的に使用を検討

#### useState
- 初期値の型を明示的に定義
- 複雑な初期化は関数で遅延実行
- 更新関数は関数形式を優先（`prev => ...`）

#### useEffect
- 極力使わずに他の策を講じる
  - 例えばonClickのhandlerで実装可能であるならばuseCallbackを利用してhandleClickで対応するなど
- 非同期処理はフラグによるキャンセル処理必須
- 無限ループを防ぐため依存配列を慎重に管理
- データフェッチは専用のカスタムフックに切り出し

#### useMemo/useCallback
- **計算コストが高い処理のみ**使用
- 単純な計算には使用しない（オーバーヘッド）
- 子コンポーネントへのprops渡しで再レンダリングを防ぐ場合に使用

### 4.2 カスタムフック規約

#### 必須パターン
```typescript
// データフェッチフックの基本構造
export const use[リソース名] = (params) => {
  // 1. loading, error, dataの3状態を返す
  // 2. クリーンアップ処理を必ず実装
  // 3. エラーハンドリングを含める
  return { data, loading, error, refetch? };
};
```

#### 命名規則
- `use[機能名]`: 汎用フック（`useAuth`, `useTheme`）
- `use[リソース名]Data`: データ取得（`useUserData`, `useChannelData`）
- `use[アクション]`: アクション系（`useCreateUser`, `useDeleteChannel`）

## 5. Next.js App Router規約

### 5.1 ディレクトリ構成ルール

#### 必須ルール
- **app/**: App Routerのルートディレクトリ
- **(グループ名)/**: ルートグループでURLに影響しない論理的グループ化
- **[param]/**: 動的ルート（`[id]`, `[slug]`）
- **page.tsx**: ページコンポーネント（必須）
- **layout.tsx**: レイアウトコンポーネント（ネスト可能）
- **loading.tsx**: ローディングUI
- **error.tsx**: エラーバウンダリ

#### ログイン後画面専用ディレクトリ
- **(private_pages)/**: ログイン後に使用する画面専用のRoute Group
  - URLパスには表示されない（Route Groups機能）
  - 認証レイアウト（layout.tsx）を配置して認証チェックを統一
  - 機能名をディレクトリ名として配置

```
frontend/app/(private_pages)/
├── layout.tsx              # 認証レイアウト（必須）
├── content-planning/
│   ├── page.tsx            # → /content-planning
│   ├── layout.tsx          # 機能専用レイアウト（任意）
│   └── loading.tsx         # ローディングUI（任意）
├── dashboard/
│   └── page.tsx            # → /dashboard
└── settings/
    ├── page.tsx            # → /settings
    └── profile/
        └── page.tsx        # → /settings/profile
```

**使用例**:
- `frontend/app/(private_pages)/content-planning/page.tsx` → `/content-planning`
- `frontend/app/(private_pages)/dashboard/page.tsx` → `/dashboard`
- `frontend/app/(private_pages)/settings/profile/page.tsx` → `/settings/profile`

#### API Routes
- **route.ts**: `/app/api/`配下に配置
- HTTPメソッド名の関数をexport（GET, POST, PUT, DELETE）
- NextRequestとNextResponseを使用
- backendディレクトリでAPIを実装するので基本的には使わない想定

### 5.2 Server/Client Components規約

#### Server Components（デフォルト）
##### 必須ルール
- **'use client'ディレクティブなし**
- **async/awaitでデータフェッチ可能**
- **環境変数に直接アクセス可能**

##### 禁止事項
- ブラウザAPIの使用（window, document）
- イベントハンドラー（onClick等）
- React Hooksの使用
- 状態管理

#### Client Components
##### 必須ルール
- **'use client'ディレクティブを先頭に記述**
- **インタラクティブな機能に限定**
- **最小限のバンドルサイズを維持**

##### 使用する場面
- フォーム入力
- 状態管理が必要
- ブラウザAPIの使用
- イベントハンドラー
- サードパーティUIライブラリ

### 5.3 認証の実装方針

#### (private_pages)用認証レイアウト
- **認証チェック**: サーバーサイドでJWT認証状態をチェック
- **リダイレクト**: 未認証の場合はログイン画面へリダイレクト
- **共通UI**: ヘッダー、ナビゲーション、レイアウトを提供
- **実装場所**: `frontend/app/(private_pages)/layout.tsx`

#### 機能専用レイアウト
- **実装場所**: `frontend/app/(private_pages)/[機能名]/layout.tsx`
- **役割**: 機能に特化したサイドバー、ツールバー、メタデータ設定
- **例**: 企画作成機能なら進行状況表示、ダッシュボード機能なら統計表示など

### 5.4 Server Action実装規約

#### 基本方針
- **Orval生成API関数を最大限活用**してコード重複を排除
- **認証ヘッダーは`withAuth`ヘルパー関数で自動付与**
- **統一されたエラーハンドリング**で保守性を向上
- **型安全性**を保証（OpenAPI仕様との自動同期）

#### 認証が必要なAPI呼び出しパターン

##### 必須ルール
- **`withAuth`ヘルパー関数を使用**（`frontend/lib/server-api-wrapper.ts`）
- **Orval生成API関数を呼び出す**（`frontend/lib/api/generated/`配下）
- **`'use server'`ディレクティブを先頭に記述**
- **`ServerActionResult<T>`型を返却**

##### 実装例

```typescript
'use server'

import { sendContactInquiry } from '@/lib/api/generated/contact/contact'
import { withAuth } from '@/lib/server-api-wrapper'
import type { ContactInquiryRequest } from '@/lib/api/generated/model'
import type { ServerActionResult } from '../types'

/**
 * お問い合わせ送信Server Action
 */
export async function sendContactInquiryAction(
  request: ContactInquiryRequest,
): Promise<ServerActionResult<null>> {
  // バリデーション（必要に応じて）
  if (!request.subject?.trim()) {
    return {
      type: 'error',
      error: {
        code: 'VALIDATION_ERROR',
        message: '件名は必須です',
      },
    }
  }

  // Orval関数 + withAuth
  return withAuth((headers) =>
    sendContactInquiry(request, { headers })
  )
}
```

##### `withAuth`の動作
1. **認証トークン自動取得**: `getAccessToken()`を呼び出し
2. **ヘッダー自動付与**: `Authorization: Bearer <token>`を追加
3. **エラー自動変換**:
   - 認証失敗 → `AUTHENTICATION_REQUIRED`エラー
   - AxiosError → バックエンドエラーコード/メッセージ
   - ネットワークエラー → `NETWORK_ERROR`エラー
4. **統一レスポンス**: `ServerActionResult<T>`形式で返却

#### 認証不要な公開API呼び出しパターン

##### 必須ルール
- **Orval生成API関数を直接呼び出す**
- **`withAuth`は使用しない**
- **手動でエラーハンドリングを実装**

##### 実装例

```typescript
'use server'

import { refreshToken } from '@/lib/api/generated/authentication/authentication'
import type { RefreshTokenRequest } from '@/lib/api/generated/model'
import type { ServerActionResult } from '../types'

export async function refreshJwtToken(
  request: RefreshTokenRequest,
): Promise<ServerActionResult<string>> {
  try {
    const response = await refreshToken(request)
    return { type: 'success', data: response.accessToken }
  } catch (error) {
    // 手動エラーハンドリング
    return {
      type: 'error',
      error: {
        code: 'REFRESH_FAILED',
        message: 'トークンのリフレッシュに失敗しました',
      },
    }
  }
}
```

#### メリット

##### コード削減
- **従来**: 約60行（fetch直接呼び出し + 認証ロジック + エラーハンドリング）
- **現在**: 約10-15行（`withAuth` + Orval関数）
- **削減率**: 約75%

##### 型安全性
- URLやHTTPメソッドの文字列リテラル不要
- TypeScriptによる完全な型チェック
- OpenAPI仕様との自動同期

##### 保守性
- エンドポイント変更時はOrvalの再生成のみ
- 認証ロジックの変更は`withAuth`のみ修正
- エラーハンドリングの統一

#### 禁止事項

##### ❌ 直接`fetch`を使用
```typescript
// ❌ 悪い例：fetchを直接使用
const response = await fetch(`${API_BASE_URL}/api/v1/contact/inquiry`, {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${accessToken}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(request),
})
```

**理由**:
- コードの重複
- 型安全性の欠如
- メンテナンス負荷の増大

##### ✅ 正しい実装
```typescript
// ✅ 良い例：Orval関数 + withAuth
return withAuth((headers) =>
  sendContactInquiry(request, { headers })
)
```

## 6. shadcn/ui規約

### 6.1 コンポーネント管理ルール

#### 必須ルール
- **新規コンポーネント作成前にshadcn/ui利用を検討**
  - まず既存のshadcn/uiコンポーネントで要件が満たせるかチェック
  - 利用可能な場合は自作せずshadcn/uiを使用
  - カスタマイズが必要な場合は拡張コンポーネントで実装
  - shadcn/uiに存在しない場合のみ自作コンポーネントを作成
- **components/ui/配下は直接編集禁止**（shadcn/ui管理）
- **カスタマイズは拡張コンポーネントで実装**
- **テーマ変数（CSS変数）を活用**
- **Tailwind CSSクラスで統一**
- **displayNameは原則設定しない**
  - コンポーネント関数名から自動推論されるため不要
  - デバッグ時は関数名で判別可能
- **exportは定義と同時に行う**
  - `export const ComponentName = ...` の形式を使用
  - ファイル末尾でのまとめてexportは原則避ける（ほとんどの場合、定義と同時のexportで十分）

#### ディレクトリ構成
```
components/              # Presentational Components（UIコンポーネント）
├── ui/                  # shadcn/uiコンポーネント（編集禁止）
├── Button/              # (例)自前のButtonコンポーネント
│   ├── index.tsx        # コンポーネント本体
│   ├── index.test.tsx   # テストファイル（同階層）
│   └── index.stories.tsx # Storybookストーリー
└── [ComponentName]/     # その他の自前コンポーネント
    ├── index.tsx
    ├── index.test.tsx
    └── index.stories.tsx

views/                   # Container Components（ロジック管理）
├── users/               # ユーザー関連画面
│   ├── UserList.tsx    # ユーザー一覧Container
│   ├── UserList.test.tsx
│   └── _internal/      # この画面専用のコンポーネント
│       ├── UserListTable.tsx    # UserList専用テーブル
│       ├── UserListTable.test.tsx
│       └── UserListFilter.tsx   # UserList専用フィルター
└── [feature]/
    ├── [ViewName].tsx
    ├── [ViewName].test.tsx
    └── _internal/      # 特定View専用コンポーネント（任意）
```

#### コンポーネント配置ルール

##### Presentational Components（components/）
- **役割**: UI表示に特化、propsを受け取ってUIや振る舞いを変化させる
- **特徴**: 状態を持たない、ビジネスロジックを含まない、再利用可能
- **配置**: `components/`配下に各コンポーネント名のディレクトリを作成
- **1ファイル1コンポーネント**: 各ファイルには1つのコンポーネントのみをexport
- **storybook**: 同階層にstoriesを作成し、storybookで確認できるようにする

##### Container Components（views/）
- **役割**: ビジネスロジックの管理、Presentationalにデータを渡す
- **特徴**: 状態管理、データ取得、ロジック処理を担当
- **表示制御の責務**: コンポーネントの表示/非表示の制御はこの層で行う
- **配置**: `views/`配下に各画面/機能単位でディレクトリを作成
- **_internalディレクトリ**: 特定のView専用のコンポーネントを配置
  - 他のViewから参照されない、特定画面専用のコンポーネント
  - 例：`UserListTable`、`UserListFilter`など
  - 再利用性がある場合は`components/`へ移動を検討
- **参考**: [Presentational/Container構成の詳細](https://zenn.dev/buyselltech/articles/9460c75b7cd8d1)
- storybookは不要

##### 共通ルール
- **shadcn/uiコンポーネント**: `components/ui/`配下（編集禁止）
- 各コンポーネントディレクトリには`index.tsx`（本体）を配置
- テストファイルは同階層に`[ComponentName].test.tsx`で配置
- コンポーネント名はPascalCaseでディレクトリ名と一致させる
- 関連するユーティリティやタイプがある場合は同じディレクトリ内に配置可能

#### 禁止事項
- ui/配下のファイルの直接編集
- インラインスタイルの使用
  - インラインスタイルでないと表現できない場合を除く
- CSS Modulesとの混在
- Presentational Components（/components）での表示/非表示制御の実装
- displayNameの明示的な設定（特別な理由がない限り）
- ファイル末尾でのまとめてexport（原則避ける）

### 6.2 フォーム実装規約

#### 必須構成
- **React Hook Form**: フォーム状態管理
- **Zod**: バリデーションスキーマ
- **@hookform/resolvers**: Zod連携

#### 実装パターン
```typescript
// 1. Zodスキーマ定義
const schema = z.object({ /* フィールド定義 */ });

// 2. 型推論
type FormData = z.infer<typeof schema>;

// 3. useForm with zodResolver
const form = useForm<FormData>({
  resolver: zodResolver(schema)
});
```

#### バリデーションメッセージ
- 日本語で明確なエラーメッセージ
- フィールド名を含める
- 具体的な制約を明示（文字数、形式等）

## 7. スタイリング規約

### 7.1 shadcn/uiスタイリング

#### 必須ルール
- **shadcn/uiコンポーネントのデフォルトスタイルを尊重**
- **CSS変数（テーマ変数）でカスタマイズ**
- **cn()ユーティリティでクラス名を結合**
- **コンポーネントのvariantとsizeを活用**

#### CSS変数定義（globals.css）
```css
@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --primary: 222.2 47.4% 11.2%;
    --primary-foreground: 210 40% 98%;
    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;
    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;
    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;
    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 210 40% 98%;
    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 222.2 84% 4.9%;
    --radius: 0.5rem;
  }
  
  .dark {
    /* ダークモードの変数 */
  }
}
```

#### コンポーネントカスタマイズ
- ui/コンポーネントは直接編集禁止
- 自前のコンポーネントで拡張したりラップしたりしてカスタマイズ
- variantの追加はcva（class-variance-authority）使用

#### Props設計ガイドライン
- **classNameプロパティは必要最低限に**
  - 汎用コンポーネント（Button、Card等）では提供
  - 特定用途コンポーネントでは基本的に不要
- **不要なPropsの拡張を避ける**
  - コンポーネントが必要とするPropsのみ定義

#### 禁止事項
- インラインスタイルの使用（特別な理由がない限り）
- !importantの使用（特別な理由がない限り）
- CSS Modulesの併用

### 7.2 レスポンシブデザイン

#### ブレークポイント（shadcn/ui標準）
- **sm**: 640px〜
- **md**: 768px〜  
- **lg**: 1024px〜
- **xl**: 1280px〜
- **2xl**: 1536px〜

#### タブレットファースト
- デフォルトスタイルはタブレット用（md: 768px基準）
- モバイル向けは`max-md:`でオーバーライド
- デスクトップ向けは`lg:`、`xl:`等で拡張
- shadcn/uiコンポーネントはレスポンシブ対応済み

#### 設計指針
- 基準レイアウトはタブレット（768px〜1024px）で最適化
- モバイルは簡略化した表示
- デスクトップは追加情報を表示

## 8. 画像ファイル管理規約

### 8.1 画像ファイルの配置

#### 必須ルール
- **配置場所**: `frontend/public/images/`
- **参照方法**: `src="/images/[ファイル名]"`（publicディレクトリは省略）
- **Next.js Image最適化**: next/imageコンポーネントを使用

### 8.2 ファイル命名規則

#### 基本形式
```
[カテゴリ]-[名前]-[連番]-[状態].[拡張子]
```

- **カテゴリ**: ファイルの種類（icon, illustration, screenshot等）
- **名前**: ファイルの具体的な名称
- **連番**: 同名ファイルの識別用（省略可能）
- **状態**: バリエーション識別用（色、サイズ等、省略可能）
- **区切り文字**:
  - セクション区切り: ハイフン `-`
  - 単語区切り: アンダースコア `_`

#### 命名例
- `icon-database.svg` - データベースアイコン
- `icon-search_sparkles.svg` - 検索スパークルアイコン
- `icon-open_in_new-black.svg` - 外部リンクアイコン（黒色バージョン）
- `illustration-office-01.jpg` - オフィスイラスト1枚目
- `screenshot-dashboard-mobile.png` - ダッシュボードのモバイル版スクリーンショット

### 8.3 SVGアイコンの色変更

#### SvgIconコンポーネント
SVGアイコンの色を動的に変更する場合は、`SvgIcon`コンポーネントを使用:

```tsx
import { SvgIcon } from '@/components/SvgIcon'

<SvgIcon
  src="/images/icon-database.svg"
  className="h-4 w-4 text-primary"
  alt="データベース"
/>
```

#### 仕組み
- CSS `mask-image`を使用してSVGをマスクとして適用
- `currentColor`で親要素のtext-colorを継承
- タブやボタンの状態に応じて自動で色が変わる

#### SVGファイルの要件
- `fill`または`stroke`属性を`currentColor`に設定
- 単色アイコンに最適（多色アイコンには不向き）

#### 使用方法
詳細な実装と使用例は以下を参照:
- 実装: `frontend/components/SvgIcon/index.tsx`
- 使用例: `frontend/components/SvgIcon/index.stories.tsx`

## 9. パフォーマンス最適化

### 9.1 画像最適化

#### 必須ルール
- **next/imageコンポーネント使用**
- **適切なサイズ指定**（width/height or fill）
- **遅延読み込み**（loading="lazy"がデフォルト）
- **WebP形式への自動変換**

### 9.2 バンドルサイズ最適化

#### 基本方針

**原則：dynamic importは使用しない**
- パフォーマンスへの悪影響が大きいため、基本的に使用禁止
- ユーザー体験を損なう遅延が発生するリスクが高い

#### 必須ルール

- **tree-shakingを阻害しない記述**
  ```typescript
  // ❌ 悪い例：全体をインポート
  import * as utils from './utils';
  
  // ✅ 良い例：必要な関数のみ
  import { formatDate, parseJSON } from './utils';
  ```

- **使用しないコードの削除**
  - 未使用のインポート、関数、コンポーネントは即座に削除
  - デッドコードを残さない

- **バンドルサイズの監視**
  - PR時にバンドルサイズの増加をチェック
  - 大きなライブラリ追加時は代替案を検討

#### 推奨される最適化手法

- **軽量ライブラリの選択**
  - moment.js → date-fns or dayjs
  - lodash → native methods or lodash-es
  
- **ビルド時の最適化**
  - Next.jsの自動最適化を活用
  - 画像の最適化（next/image）
  - フォントの最適化（next/font）

#### 分析ツール

- `@next/bundle-analyzer`でバンドルサイズ確認
- Lighthouseでパフォーマンス測定
- `next build`の出力でページサイズ確認

## 10. テスト設計方針

### 10.1 仕様ベーステストの原則（最重要）

#### 基本方針
- ❌ **NG**: コンポーネントの内部実装を検証する（実装依存テスト）
- ✅ **OK**: ユーザーの操作と期待結果をテストする（仕様ベーステスト）
- **目的**: リファクタリング耐性の高いテストを書き、デグレーションを防止

#### 実装依存テストの問題例
```typescript
// ❌ 悪い例：内部stateをテスト
it('isLoadingステートがtrueになる', () => {
  const { result } = renderHook(() => useUser())
  // 内部state（isLoading）を直接検証（実装依存）
  expect(result.current.isLoading).toBe(true)
})
```

#### 仕様ベーステストの正しい例
```typescript
// ✅ 良い例：ユーザーの視点でテスト
it('データ読み込み中にローディング表示が出る', async () => {
  render(<UserProfile userId="123" />)

  // ユーザーが見えるローディング表示を検証（仕様）
  expect(screen.getByText('読み込み中...')).toBeInTheDocument()

  // データ表示を待機（ユーザーの期待結果）
  expect(await screen.findByText('山田太郎')).toBeInTheDocument()
})
```

### 10.2 テスト観点の体系化

機能仕様書の各セクションをテストケースに変換します。

| テスト観点 | 検証内容 | テスト対象 |
|----------|---------|----------|
| **ユーザーインタラクション** | クリック、入力、選択 | コンポーネント |
| **表示内容の検証** | テキスト、画像、リンク | コンポーネント |
| **API連携** | Server Action, fetch | カスタムフック/Server Action |
| **エラー表示** | エラーメッセージ、フォールバック | コンポーネント/カスタムフック |
| **ローディング状態** | スケルトン、スピナー表示 | コンポーネント |
| **アクセシビリティ** | ARIA属性、キーボード操作 | コンポーネント |

### 10.3 モック方針

#### モック対象
- ✅ **モック化すべき**: Server Action、外部API呼び出し（MSW使用）
- ❌ **モック化すべきでない**: 内部ロジック、React Hooks標準動作

#### MSW (Mock Service Worker) 使用
```typescript
// mocks/handlers.ts
import { http, HttpResponse } from 'msw'

export const handlers = [
  http.get('/api/v1/users/:id', ({ params }) => {
    return HttpResponse.json({
      id: params.id,
      name: '山田太郎',
      email: 'yamada@example.com'
    })
  }),
]

// テストファイル
import { server } from '@/mocks/server'

describe('UserProfile', () => {
  it('ユーザー情報を表示する', async () => {
    render(<UserProfile userId="123" />)

    // MSWがAPIコールを自動的にインターセプト
    expect(await screen.findByText('山田太郎')).toBeInTheDocument()
  })
})
```

### 10.4 テストパターン

#### React Testing Library使用
```typescript
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

describe('LoginForm', () => {
  it('メールアドレスとパスワードを入力してログインできる', async () => {
    // Arrange
    const user = userEvent.setup()
    const handleSubmit = vi.fn()
    render(<LoginForm onSubmit={handleSubmit} />)

    // Act
    await user.type(screen.getByLabelText('メールアドレス'), 'test@example.com')
    await user.type(screen.getByLabelText('パスワード'), 'password123')
    await user.click(screen.getByRole('button', { name: 'ログイン' }))

    // Assert
    expect(handleSubmit).toHaveBeenCalledWith({
      email: 'test@example.com',
      password: 'password123'
    })
  })
})
```

#### アクセシビリティ優先のセレクタ
```typescript
// ✅ 推奨：ロールベースのセレクタ（アクセシビリティ重視）
screen.getByRole('button', { name: 'ログイン' })
screen.getByRole('textbox', { name: 'メールアドレス' })
screen.getByRole('heading', { name: 'ユーザー一覧' })

// ✅ 推奨：ラベルテキストでの取得
screen.getByLabelText('パスワード')

// ✅ 推奨：プレースホルダーでの取得
screen.getByPlaceholderText('メールアドレスを入力')

// ❌ 非推奨：testIdでの取得（他の方法で特定できない場合のみ）
screen.getByTestId('user-card')
```

#### 非同期処理の待機
```typescript
import { waitFor } from '@testing-library/react'

it('非同期データを表示する', async () => {
  render(<AsyncComponent />)

  // ✅ 推奨：findByで要素の出現を待機（暗黙的待機）
  expect(await screen.findByText('データ読み込み完了')).toBeInTheDocument()

  // ✅ 推奨：waitForで状態変化を待機
  await waitFor(() => {
    expect(screen.queryByText('読み込み中...')).not.toBeInTheDocument()
  })
})
```

### 10.5 カバレッジ目標

#### 目標値
- **カスタムフック**: 85%以上
- **Server Action**: 90%以上
- **コンポーネント**: 80%以上
- **全体**: 80%以上

#### カバレッジ確認方法
```bash
# ローカルでカバレッジレポート生成
cd frontend
pnpm run test:coverage
open coverage/index.html

# CI環境と同じテスト実行
pnpm run test:ci
```

### 10.6 テスト仕様書の作成

#### 必須ルール
- 新機能開発時は、**実装前にテスト仕様書を作成する**
- テンプレート: `documents/templates/test-specification-template.md`
- 配置場所: `documents/features/[機能名]/test-specification.md`

#### テスト仕様書の内容
1. **ユーザーインタラクションテスト**: クリック、入力、選択のテストケース
2. **表示内容テスト**: テキスト、画像、リンクの表示検証
3. **API連携テスト**: Server Action、fetch呼び出しのテストケース
4. **エラーハンドリングテスト**: エラーメッセージ、フォールバック表示
5. **アクセシビリティテスト**: ARIA属性、キーボード操作

### 10.7 禁止事項

#### 絶対に避けるべきテストパターン
- ❌ **実装依存テスト**: 内部stateの直接検証（`result.current.isLoading`等）
- ❌ **スナップショットテストの乱用**: 実装変更で簡単に壊れる
- ❌ **shallow renderingの使用**: React Testing Library非推奨
- ❌ **testIdの乱用**: アクセシビリティを無視したセレクタ

## 11. テスト規約

### 11.1 テストフレームワーク

#### 使用ツール
- **Vitest**: テストランナー（Jestより高速、Viteベース）
- **Testing Library**: React Testing Library、user-event
- **MSW (Mock Service Worker)**: APIモック

#### ファイル構成
```
src/
├── components/              # Presentational Components
│   ├── Card/
│   │   ├── index.tsx
│   │   └── index.test.tsx    # 同階層にテスト
│   └── ui/                 # shadcn/ui
├── views/                  # Container Components
│   ├── users/
│   │   ├── UserList.tsx
│   │   ├── UserList.test.tsx    # 同階層にテスト
│   │   └── _internal/           # View専用コンポーネント
│   │       └── UserListTable.tsx
├── hooks/
│   ├── useAuth.ts
│   └── useAuth.test.ts      # 同階層にテスト
├── lib/
│   └── api/
│       └── generated/       # Orvalで生成されたAPIクライアント
└── mocks/
    ├── handlers.ts          # MSWのハンドラー定義
    └── server.ts            # MSWサーバー設定
```

### 11.2 テスト記述ルール

#### 基本ルール
- **テストファイルは対象ファイルと同階層に配置**（testsディレクトリは使用しない）
- **命名規則**: `[ComponentName].test.tsx` または `[HookName].test.ts`
- **describe/it/expect**パターンを使用
- **テストケース名は日本語で記述**
- **AAA（Arrange-Act-Assert）パターン**を遵守
- **1テスト1アサーション**を原則とする

#### テスト例
```typescript
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { UserCard } from './UserCard';

describe('UserCard', () => {
  it('ユーザー名をクリックすると詳細が表示される', async () => {
    // Arrange
    const user = userEvent.setup();
    render(<UserCard userId="123" />);
    
    // Act
    const nameElement = await screen.findByText('山田太郎');
    await user.click(nameElement);
    
    // Assert
    expect(screen.getByText('詳細情報')).toBeInTheDocument();
  });
});
```

### 11.3 MSWによるAPIモック

#### ハンドラー定義
```typescript
// mocks/handlers.ts
import { rest } from 'msw';

export const handlers = [
  rest.get('/api/v1/users/:id', (req, res, ctx) => {
    return res(
      ctx.status(200),
      ctx.json({
        id: req.params.id,
        name: '山田太郎',
        email: 'yamada@example.com'
      })
    );
  }),
  
  rest.post('/api/v1/users', async (req, res, ctx) => {
    const body = await req.json();
    return res(
      ctx.status(201),
      ctx.json({ id: '123', ...body })
    );
  }),
];
```

#### セットアップ
```typescript
// mocks/server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);

// vitest.setup.ts
import { server } from './mocks/server';

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### 11.4 テストのベストプラクティス

#### 推奨事項
- **実装詳細ではなく振る舞いをテスト**
- **data-testid属性を活用**（要素の特定が困難な場合）
- **非同期処理はwaitForを使用**
- **エラーケースも必ずテスト**

#### 禁止事項
- **実装の詳細（state、props）に依存したテスト**
- **スナップショットテストの乱用**
- **モックの過度な使用**
- **テストのためだけのコード追加**

## 12. Figma Variables → Tailwind CSS 変換規約

### 12.1 基本方針

Figma MCPで取得したデザイン変数を、Tailwind CSS標準クラスに変換して実装します。

#### 必須ルール
- **Tailwind標準クラスを優先使用**（`px-4`, `gap-2`, `rounded-md`等）
- **Figma変数の直接使用を禁止**（`px-[var(--spacing-4)]`は使用しない）
- **カラーのみCSS変数を使用**（テーマ切り替えのため）
- **標準にない値はtailwind.config.tsでカスタムクラス化**

### 12.2 変換マッピング

#### 参照ファイル
変換の詳細は `frontend/lib/figma-tailwind-map.ts` を参照してください。

#### スペーシング（spacing）
```typescript
// Figma: spacing/4 (16px)
// 実装: px-4, py-4, gap-4 等

// ✅ 正しい実装
<div className="px-4 py-2 gap-3">

// ❌ 間違った実装
<div className="px-[var(--spacing-4)] py-[var(--spacing-2)]">
```

**カスタムクラスが必要な値:**
- `spacing/1.5` (6px) → `p-1.5` （tailwind.config.tsで定義済み）
- `spacing/2.5` (10px) → `p-2.5` （tailwind.config.tsで定義済み）

#### サイズ（width/height）
```typescript
// Figma: width/w-4 (16px), height/h-5 (20px)
// 実装: w-4, h-5, size-6 等

// ✅ 正しい実装
<div className="w-4 h-5">
<Icon className="size-6" />

// ❌ 間違った実装
<div className="w-[var(--width-w-4)] h-[var(--height-h-5)]">
```

#### ボーダー半径（border-radius）
```typescript
// Figma: border-radius/rounded-md (8px)
// 実装: rounded-md

// ✅ 正しい実装
<div className="rounded-md">

// ❌ 間違った実装
<div className="rounded-[var(--border-radius-rounded-md)]">
```

**カスタムクラス:**
- `border-radius/rounded-xl` → `rounded-xl` （14px、tailwind.config.tsで定義済み）

#### タイポグラフィ（typography）
```typescript
// Figma: h4, h5, title, body1, body2, body3
// 実装: text-h4, text-h5, text-title, text-body1, text-body2, text-body3

// ✅ 正しい実装
<h1 className="text-h4">見出し</h1>
<p className="text-body2">本文</p>

// ✅ Tailwind標準で代用可能な場合
<p className="text-sm">14px/20px（body2と同じ）</p>
<p className="text-base">16px/24px（body1と同じ）</p>

// ❌ 間違った実装（インラインスタイル）
<h1 style={{ fontSize: 'var(--h4-font-size)' }}>見出し</h1>
```

**tailwind.config.tsで定義済みのカスタムクラス:**
- `text-h4`: 24px/32px/bold
- `text-h5`: 20px/28px/bold
- `text-title`: 18px/28px/bold
- `text-body1`: 16px/24px/normal
- `text-body2`: 14px/20px/normal
- `text-body3`: 12px/16px/normal

### 12.3 カラー定義の扱い

カラーは唯一の例外として、CSS変数を使用します。

```typescript
// ✅ 正しい実装（CSS変数）
<div className="bg-primary text-primary-foreground">
<div className="bg-sidebar text-sidebar-foreground">

// globals.cssで定義
:root {
  --primary: 198 100% 46%; /* #00a0e9 */
  --sidebar-background: 202 89% 16%; /* #04304d */
}
```

**理由:**
- テーマカラーの変更に柔軟に対応
- Light/Dark モードの切り替えに対応（将来対応）
- shadcn/uiの標準パターンに準拠

### 12.4 Figma MCPからの実装フロー

#### 1. Figma MCPでデザインを取得
```bash
# Figma MCPツールを使用
mcp__figma-mcp__get_design_context(nodeId: "3117:39906")
mcp__figma-mcp__get_variable_defs(nodeId: "3117:39906")
```

#### 2. 変換マッピングを確認
```typescript
import { figmaVarToTailwindClass, isStandardTailwindClass } from '@/lib/figma-tailwind-map'

// 例: "spacing/4" → "px-4"
const tailwindClass = figmaVarToTailwindClass('spacing/4', 'px')
console.log(tailwindClass) // "px-4"

// 標準クラスかチェック
console.log(isStandardTailwindClass('spacing/4')) // true
console.log(isStandardTailwindClass('spacing/1-5')) // false（カスタム）
```

#### 3. コードを変換して実装
```tsx
// Figma MCPが生成したコード
<div className="px-[var(--spacing-4,16px)] gap-[var(--spacing-2,8px)]">

// 変換後
<div className="px-4 gap-2">
```

#### 4. カスタムクラスが必要な場合
```typescript
// マッピングにない値を発見した場合
// 1. tailwind.config.tsに追加
// 2. 変換マッピングファイルに追加
// 3. 実装
```

### 12.5 禁止事項

#### ❌ Figma変数の直接使用
```typescript
// 禁止
<div className="px-[var(--spacing-4)]">
<div style={{ width: 'var(--width-w-4)' }}>
```

#### ❌ カスタムユーティリティクラス
```css
/* globals.cssに以下のような定義を追加するのは禁止 */
.w-spacing-2 {
  width: var(--spacing-2);
}
```

#### ❌ インラインスタイルの乱用
```typescript
// 特別な理由がない限り禁止
<div style={{ fontSize: 'var(--h4-font-size)' }}>
```

### 12.6 例外ケース

以下の場合のみ、Figma変数の直接使用を許可します:

1. **プロトタイプ実装時の一時的な使用**
   - デザイン確認が目的で、後で変換予定
   - コメントで明記必須

2. **動的な値の計算**
   - JavaScript/TypeScriptで値を計算する必要がある場合
   - 例: アニメーション、動的レイアウト

3. **Tailwind標準で表現できない複雑なスタイル**
   - グラデーション、複雑なシャドウ等
   - この場合もCSS変数で定義してから使用

### 12.7 チェックリスト

#### Figma MCPからの実装時
- [ ] `figma-tailwind-map.ts`を参照して変換
- [ ] Tailwind標準クラスを使用（`px-4`, `gap-2`等）
- [ ] Figma変数の直接使用を避けている（`var(--spacing-4)`等）
- [ ] カラーのみCSS変数を使用
- [ ] 標準にない値は`tailwind.config.ts`に追加済み

#### コードレビュー時
- [ ] `px-[var(--spacing-*)]`などのFigma変数が残っていない
- [ ] インラインスタイルが不要に使われていない
- [ ] カスタムユーティリティクラスが追加されていない

## チェックリスト

### AIがコード生成時に確認すること

#### TypeScript/基本設計
- [ ] TypeScript strictモードでエラーが出ない
- [ ] any型を使用していない（unknown型を使用）
- [ ] interfaceを優先使用（typeは必要時のみ）
- [ ] 命名規則に従っている（PascalCase/camelCase）

#### React Hooks
- [ ] Hooks呼び出しがトップレベルのみ
- [ ] カスタムフックは"use"プレフィックス付き
- [ ] 依存配列が正確に指定されている
- [ ] useEffectのクリーンアップ関数を実装
- [ ] React.forwardRefを使用していない

#### Next.js App Router
- [ ] Server/Client Componentを適切に選択
- [ ] 'use client'ディレクティブの要否を正しく判断
- [ ] ディレクトリ構成が規約に従っている
- [ ] API Routesは/app/api配下に配置

#### shadcn/ui/スタイリング
- [ ] 既存のshadcn/uiコンポーネントで要件を満たせるか事前確認済み
- [ ] components/ui/を直接編集していない
- [ ] CSS変数でテーマカスタマイズ
- [ ] cn()ユーティリティでクラス結合
- [ ] タブレットファースト設計（md:768px基準）

#### Figma Variables変換
- [ ] `figma-tailwind-map.ts`を参照してTailwind標準クラスに変換済み
- [ ] Figma変数（`var(--spacing-*)`等）を直接使用していない
- [ ] カラーのみCSS変数を使用
- [ ] 標準にない値は`tailwind.config.ts`に追加済み

#### フォーム実装
- [ ] React Hook Formとzodでフォーム実装
- [ ] 日本語のバリデーションメッセージ
- [ ] エラーハンドリングを実装
- [ ] ローディング状態を管理

#### パフォーマンス
- [ ] next/imageで画像最適化
- [ ] 動的インポートで大きなライブラリを分割
- [ ] useMemo/useCallbackを適切に使用
- [ ] 不要な再レンダリングを防止

#### 品質/セキュリティ
- [ ] 環境変数はNEXT_PUBLIC_プレフィックス付き（公開用）
- [ ] XSS対策（出力エスケープ）
- [ ] エラーバウンダリーを実装
- [ ] アクセシビリティ対応（ARIA属性）

#### テスト
- [ ] Vitestでユニットテストを実装
- [ ] Testing Libraryで振る舞いをテスト
- [ ] MSWでAPIモックを定義
- [ ] エラーケースのテストを含む
- [ ] 非同期処理はwaitForを使用