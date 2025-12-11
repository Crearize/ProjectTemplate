# ユーザー認証機能仕様書

## 🔄 段階的実装アプローチ

本機能は、MVP段階での素早い実装と将来的なセキュリティ強化を両立するため、段階的に実装します。

### Phase 1（現在実装中）: OIDC + PKCE + ポップアップ/One Tap方式
- **目的**: 動作する認証機能を素早く実装し、優れたUXを提供する
- **認証プロトコル**: OpenID Connect (OIDC) + PKCE（Spring Security自動対応）
- **トークン管理**: iron-session（暗号化Cookie）
- **トークン受け渡し**: Fragment方式（#access_token=xxx）+ postMessage
- **認証方式**:
  - **初回ログイン**: ポップアップウィンドウでGoogle OAuth（YouTube API権限取得）
  - **2回目以降**: Google One Tap（FedCM対応、ワンクリックログイン）
- **セキュリティレベル**: 高（PKCE + FedCM対応）
- **詳細**: 本ドキュメント全体で記載

### Phase 2（将来的な拡張）
- **実装タイミング**: 必要に応じて（Phase 1で既にPKCE対応済み）
- **拡張項目**:
  - リフレッシュトークンのローテーション
  - トークンブラックリスト機能（Redis）
  - セッション管理の強化
- **参考資料**:
  - [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
  - [OAuth 2.1 / PKCE (RFC 7636)](https://datatracker.ietf.org/doc/html/rfc7636)
  - [FedCM Specification](https://fedidcg.github.io/FedCM/)

---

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

#### 対象範囲（Phase 1）
- Googleアカウントによる認証（**OpenID Connect + PKCE**）
- **初回ログイン**: ポップアップウィンドウ方式（YouTube API権限取得）
- **2回目以降**: Google One Tap（FedCM対応、ワンクリック）
- JWTトークンベースの認証（**DB保存なし、ステートレス方式**）
- Authorizationヘッダーによるトークン送信
- **iron-sessionによるトークン管理**（暗号化Cookie）
- ロールベースアクセス制御（RBAC）
- リフレッシュトークンによる自動更新（**iron-sessionで管理**）
- **postMessageによるポップアップ間通信**
- **Next.js Server Component/Server Action対応**
- **OAuth2トークンのDB保存**（YouTube API用リフレッシュトークン - 詳細は別仕様書）

#### 対象外
- リフレッシュトークンのDB保存
- セッション管理テーブル（user_sessions）の利用
- メール/パスワード認証（将来検討）
- 多要素認証（MFA）（将来検討）
- ソーシャルログイン（Twitter、Facebook等）

## 2. 機能要件

### 必須要件（MVP）

#### AUTH-001: Googleアカウント認証

**初回ログイン（ポップアップ方式）:**
- Googleアカウントでのログイン/アカウント作成を実装する
- **OpenID Connect (OIDC) + PKCE プロトコルに準拠する**
- YouTube API権限を含む全スコープを取得する
- **ポップアップウィンドウ**でOIDC認証を実行する（画面遷移なし）
- **postMessage**でトークンを親ウィンドウに送信

**2回目以降（Google One Tap）:**
- **Google One Tap SDK**を使用（FedCM対応）
- ワンクリックでログイン完了
- 既に取得済みのYouTube API権限を利用

**OIDC設定詳細（初回ログイン）:**
- **認証プロトコル**: OpenID Connect (OIDC) + PKCE（Spring Security自動対応）
- **認証方式**: ポップアップ + Fragment方式 + postMessage
- **スコープ**:
  - `openid`, `email`, `profile`
  - `https://www.googleapis.com/auth/youtube.readonly`
  - `https://www.googleapis.com/auth/yt-analytics.readonly`
  - `https://www.googleapis.com/auth/yt-analytics-monetary.readonly`
- **バックエンドコールバックURI**:
  - 開発: `http://localhost:8080/oauth2/callback/google`
  - 本番: `https://[PROJECT_NAME_LOWER].onrender.com/oauth2/callback/google`
- **フロントエンドコールバック**:
  - 開発: `http://localhost:3000/auth/callback#access_token=xxx&refresh_token=yyy`
  - 本番: `https://[PROJECT_NAME_LOWER].app/auth/callback#access_token=xxx&refresh_token=yyy`
- **トークン受け渡し**:
  1. URL Fragment（#以降）でポップアップに渡す
  2. postMessageで親ウィンドウに送信
  3. Server Actionでiron-sessionに保存
- **認証失敗メッセージ**: 「Googleアカウントでのログインに失敗しました。もう一度お試しください。」

**Google One Tap設定詳細（2回目以降）:**
- **SDK**: Google Identity Services（FedCM対応）
- **表示方式**: 自動プロンプト（モーダル風）
- **スコープ**: 基本情報のみ（openid, email, profile）
- **認証方式**: ID Token検証 → バックエンドで独自JWT発行
- **フォールバック**: One Tap失敗時は初回ログインフローへ

**OIDC採用による改善点:**
✅ **セキュリティ向上:**
- ID Token署名検証（改ざん検知）
- 標準化された認証プロトコル（Token Substitution攻撃防止）
- UserInfo APIリクエスト不要（MITM攻撃リスク削減）
- 型安全なユーザー情報取得（OidcUser）

**Fragment方式の特徴:**
✅ **メリット:**
- サーバーログに記録されない（#以降はサーバーに送信されない）
- Refererヘッダーに含まれない

⚠️ **デメリット（MVP段階では許容）:**
- ブラウザ履歴にトークンが残る
- Client Componentでのみ読み取り可能（window.location.hash）

**Fragment方式の対策:**
- トークン取得後、即座にリダイレクト（router.replace）で履歴を上書き
- Client Component → Server Actionでiron-sessionに保存
- **PKCE実装済み** (2025-10-20): Authorization Code Injection攻撃を防止

**Phase 2での改善:**
- 追加のセキュリティ強化（トークンブラックリスト等）

**補足: OAuth2トークンとJWTトークンの区別:**
- **JWTトークン**: [PROJECT_NAME]独自の認証トークン（iron-sessionで管理）
- **OAuth2トークン**: Google YouTube API用のアクセス/リフレッシュトークン（DB保存、詳細は別仕様書で記載）

#### AUTH-002: JWTトークン管理
- 認証成功後、JWTアクセストークンとリフレッシュトークンを発行する
- アクセストークンの有効期限は15分とする
- リフレッシュトークンの有効期限は30日間とする
- **トークンはiron-sessionで管理**（暗号化Cookie）
- **DB保存は行わない**（ステートレスな認証方式）
- **Next.js Server Component/Server Actionから直接アクセス可能**

**JWT詳細仕様:**
- **アルゴリズム**: HS256 (HMAC + SHA-256)
- **秘密鍵**: 共有秘密鍵方式
- **管理方法**: AUTH_JWT_SECRET環境変数で管理（256ビット以上推奨）
- **ローテーション**: 年1回の定期更新を推奨（新旧並行運用期間7日間）
- **開発環境**: ランダム生成された固定値を使用
- **送信方式**: Authorization: Bearer ヘッダー

**JWTペイロード構成（最小構成）:**
```json
{
  "sub": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "name": "山田太郎",
  "role": "USER",
  "iat": 1641024000,
  "exp": 1641024900
}
```

**注意: roleの取得元:**
- JWT生成時、roleはデータベースのusersテーブルから取得します
- ハードコードされた値ではありません

**トークン保存方式（Phase 1）:**
- **iron-session設定:**
  ```typescript
  {
    password: process.env.SESSION_SECRET!, // 32文字以上の暗号化キー
    cookieName: "[PROJECT_NAME_LOWER]_session",
    cookieOptions: {
      httpOnly: true,    // JavaScriptからアクセス不可（XSS対策）
      secure: true,      // HTTPS通信のみ（本番環境）
      sameSite: "lax",   // CSRF対策
      maxAge: 2592000,   // 30日間（秒単位）
    }
  }
  ```

- **セッション構造（TypeScript型定義）:**
  ```typescript
  type SessionData = {
    accessToken: string;   // JWTアクセストークン（15分有効）
    refreshToken: string;  // JWTリフレッシュトークン（30日有効）
  }
  // ユーザー情報はJWTデコードで必要時に取得
  ```

- **iron-sessionの特徴:**
  - **暗号化**: AES-256-GCM相当の強力な暗号化
  - **署名検証**: Cookie改ざんを自動検知
  - **HttpOnly**: JavaScriptからアクセス不可（XSS攻撃対策）
  - **Server Component/Server Action対応**: Next.jsのサーバーサイドから直接アクセス可能

- **ユーザー情報の取得:**
  ```typescript
  // JWTデコードで取得（ライブラリ不要）
  import { decodeJwt } from 'jose';

  const session = await getIronSession(cookies(), sessionOptions);
  const user = decodeJwt(session.accessToken);
  // { sub, email, name, role, iat, exp }
  ```

#### AUTH-003: トークン検証とリフレッシュ
- トークンの有効性を検証するミドルウェアを実装する
- アクセストークン有効期限切れ時、リフレッシュトークンで自動更新を行う
- **ステートレス方式**（DBでのセッション管理は行わない）
- タブ・ブラウザを閉じてもログイン状態を維持（リフレッシュトークンがiron-sessionに残る）
- リフレッシュトークンも期限切れの場合は再ログインが必要

**トークン検証フロー（Phase 1）:**
1. **リクエスト受信**: Authorizationヘッダーからアクセストークンを取得
2. **JWT検証**: 署名、有効期限、ペイロード内容をチェック
3. **認証成功**: SecurityContextに認証情報を設定
4. **期限切れ**: 401エラーを返し、フロントエンドがリフレッシュトークンで再取得

**リフレッシュフロー:**
1. フロントエンドが401エラーを受信
2. iron-sessionからリフレッシュトークンを取得
3. `/api/v1/auth/refresh` に送信
4. 新しいアクセストークンを取得してiron-sessionに保存
5. 元のリクエストを再送信

**実装例:**
```typescript
// Axiosインターセプター（Client Component）
axios.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      try {
        // Server Actionでリフレッシュ
        const newAccessToken = await refreshTokenAction();

        // 元のリクエストを再送信
        error.config.headers.Authorization = `Bearer ${newAccessToken}`;
        return axios.request(error.config);
      } catch {
        // リフレッシュ失敗、再ログインへ
        await logoutAction();
        router.push('/login');
      }
    }
    return Promise.reject(error);
  }
);

// Server Action
async function refreshTokenAction() {
  'use server'
  const session = await getIronSession(cookies(), sessionOptions);
  const response = await fetch('/api/v1/auth/refresh', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${session.refreshToken}`,
    },
  });
  const { accessToken, refreshToken } = await response.json();

  session.accessToken = accessToken;
  session.refreshToken = refreshToken; // ローテーションされた新しいリフレッシュトークン
  await session.save();

  return accessToken;
}
```

**ログアウト処理（iron-session）:**
```typescript
// Server Action
async function logoutAction() {
  'use server'
  const session = await getIronSession(cookies(), sessionOptions);
  session.destroy(); // iron-sessionのセッションを破棄
}
```

- バックエンド側での無効化処理は不要（ステートレス方式のため）
- トークン期限切れまで技術的には利用可能だが、iron-sessionで保持しないため実質無効化

#### AUTH-004: ロールベースアクセス制御
- ユーザーロール（USER、ADMIN）を定義する
- エンドポイントごとに必要な権限を設定する
- 権限不足の場合は403エラーを返す

### 追加要件（将来拡張）

#### AUTH-005: セキュリティ強化（Phase 2）
- リフレッシュトークンのローテーション機能
- トークンのブラックリスト管理（Redis等）
- 不審なアクセスの検知と通知
- セッション管理テーブルの導入（オプション）

#### AUTH-006: ユーザビリティ向上（将来検討）
- ソーシャルアカウント連携（Twitter、Facebook等）
- パスワードレス認証

### 制約事項（要件として記載）

#### AUTH-007: セキュリティ要件（Phase 1）
- すべての認証通信はHTTPS経由で行う
- **トークンはAuthorizationヘッダーで送信**（Bearer方式）
- XSS対策としてContent-Security-Policyを設定
- CORS設定により許可されたオリジンからのみアクセス可能

**トークン管理のセキュリティ（iron-session）:**
- **暗号化Cookie**: iron-sessionによるAES-256-GCM相当の強力な暗号化
- **HttpOnly**: JavaScriptからアクセス不可（XSS攻撃対策）
- **Secure**: HTTPS通信のみ（本番環境）
- **SameSite=Lax**: CSRF攻撃対策
- **署名検証**: Cookie改ざんを自動検知
- **CSP設定**: `script-src 'self'`などでXSS攻撃を防御
- **HTTPS必須**: 本番環境では必ずHTTPS通信

**セキュリティ追加設定:**
- **ログイン試行制限**: 短時間での大量試行を制限（レートリミット）
  - 1分間に5回まで
  - 1時間に20回まで
  - 24時間に50回まで
  - 制限超過時は一定時間ログイン不可
- **CORS設定**: 許可されたドメインからのみアクセス可能
  - 開発: `http://localhost:3000`
  - 本番: `https://[PROJECT_NAME_LOWER].app`
- **不正ログイン防止**: IP単位での試行回数監視

**Phase 1のセキュリティリスクと対策:**
| リスク | 対策 |
|--------|------|
| Fragment方式によるブラウザ履歴への記録（ポップアップ） | window.close()で即座にポップアップを閉じる |
| postMessage傍受 | Origin検証（event.origin === window.location.origin） |
| postMessageのtargetOrigin指定漏れ | 必ずwindow.location.originを指定 |
| XSS攻撃によるトークン読み取り | iron-sessionのHttpOnly Cookieで保護（JavaScriptアクセス不可） |
| Cookie改ざん | iron-sessionの署名検証で自動検知 |
| CSRF攻撃 | iron-sessionのSameSite=Lax設定で防御 |
| ポップアップブロック | フォールバック: リダイレクト方式に切り替え |
| Authorization Code Injection攻撃 | PKCE (RFC 7636) で防止 |

#### AUTH-008: パフォーマンス要件
- 認証処理は3秒以内に完了する（Google OAuth部分除く）
- Google OAuth含む全体処理は10秒以内を目標とする
- トークン検証は100ms以内に完了する

## 3. API設計

### エンドポイント一覧（Phase 1）

| メソッド | パス | 説明 | 認証 |
|---------|------|------|------|
| GET | `/api/v1/auth/google` | Google OIDC認証開始（初回ログイン） | 不要 |
| GET | `/oauth2/callback/google` | Google OIDC コールバック（Spring Security） | 不要 |
| POST | `/api/v1/auth/google/one-tap` | Google One Tap認証（2回目以降） | 不要 |
| POST | `/api/v1/auth/refresh` | トークンリフレッシュ | Authorization Header（Bearer リフレッシュトークン） |
| POST | `/api/v1/auth/logout` | ログアウト | 不要（フロントエンドのみで完結） |
| GET | `/api/v1/auth/me` | 現在のユーザー情報取得 | Authorization Header |

**Phase 1の特徴:**
- **PKCE対応** (RFC 7636, OAuth 2.1準拠):
  - Spring Securityが自動的にPKCE処理
  - S256方式 (SHA-256ハッシュ)
  - 実装クラス: `PkceAuthorizationRequestResolver`
  - Authorization Code Injection攻撃を防止
  - エラーコード: `AUTH_PKCE_VERIFICATION_FAILED` (400)
- **ポップアップ方式**: 初回ログインは別ウィンドウで実行（フロントエンド）
- **Google One Tap**: 2回目以降はFedCM対応のOne Tap使用（フロントエンド）
- **Fragment方式**: トークンをURL Fragment (#) で返却
- **ステートレス認証**: DBでのトークン管理なし、JWT検証のみ

### リクエスト/レスポンス仕様

#### 初回ログイン: Google OAuth認証開始（ポップアップ）

```http
GET /api/v1/auth/google
```

**フロントエンドからの呼び出し方:**
```typescript
// app/login/page.tsx (Client Component)
'use client'

const handleGoogleLogin = () => {
  // ポップアップウィンドウで開く
  const width = 500
  const height = 600
  const left = (window.screen.width - width) / 2
  const top = (window.screen.height - height) / 2

  const popup = window.open(
    'http://localhost:8080/api/v1/auth/google',
    'google-auth',
    `width=${width},height=${height},left=${left},top=${top},popup=1`
  )

  // postMessageを受け取る
  const messageHandler = async (event: MessageEvent) => {
    if (event.origin !== window.location.origin) return

    if (event.data.type === 'AUTH_SUCCESS') {
      const { accessToken, refreshToken } = event.data
      await saveSessionAction(accessToken, refreshToken)
      popup?.close()
      router.push('/dashboard')
    }
  }

  window.addEventListener('message', messageHandler)
}
```

**レスポンス**
```http
302 Found
Location: https://accounts.google.com/o/oauth2/v2/auth?client_id=...&code_challenge=xxx&code_challenge_method=S256
```
（Spring SecurityがPKCEパラメータを自動追加）

#### Google OIDC コールバック
```http
GET /api/v1/auth/google/callback?code={authorization_code}&state={state}
```

**処理内容（OIDC + iron-session）:**
1. Googleから認可コードを受け取る
2. **OidcUserからユーザー情報を取得**（ID Tokenから直接取得、UserInfo API不要）
   ```java
   OidcUser oidcUser = (OidcUser) authentication.getPrincipal();
   String googleId = oidcUser.getSubject();  // 型安全、必ず存在
   String email = oidcUser.getEmail();
   String name = oidcUser.getFullName();
   ```
3. ユーザー情報をDBに保存/更新
4. 独自JWTトークン生成（アクセストークン + リフレッシュトークン）
5. フロントエンドにリダイレクト（Fragmentにトークンを含める）

**成功レスポンス (302 Found)**
```http
302 Found
Location: http://localhost:3000/auth/callback#access_token=eyJhbGciOiJIUzI1NiIs...&refresh_token=eyJhbGciOiJIUzI1NiIs...&expires_in=900
```

**ポップアップ内（コールバックページ）での処理:**

```typescript
// app/auth/callback/page.tsx (Client Component - ポップアップ内で実行)
'use client'

import { useEffect } from 'react'
import { useRouter } from 'next/navigation'
import { saveSessionAction } from './actions'

export default function AuthCallback() {
  const router = useRouter()

  useEffect(() => {
    // URLのFragmentからトークンを取得
    const hash = window.location.hash.substring(1) // #を除去
    const params = new URLSearchParams(hash)

    const accessToken = params.get('access_token')
    const refreshToken = params.get('refresh_token')

    if (!accessToken || !refreshToken) {
      console.error('トークンが取得できませんでした')
      if (window.opener) {
        window.opener.postMessage(
          { type: 'AUTH_ERROR', error: 'no_token' },
          window.location.origin
        )
        window.close()
      }
      return
    }

    // ポップアップとして開かれた場合
    if (window.opener && !window.opener.closed) {
      // 親ウィンドウにpostMessageで送信
      window.opener.postMessage(
        {
          type: 'AUTH_SUCCESS',
          accessToken,
          refreshToken,
        },
        window.location.origin // セキュリティ: 同一Originのみ
      )

      // ポップアップを閉じる
      window.close()
    } else {
      // 直接アクセス時（リダイレクトフォールバック）
      saveSessionAction(accessToken, refreshToken)
        .then(() => {
          router.replace('/dashboard')
        })
        .catch(() => {
          router.push('/login?error=session_save_failed')
        })
    }
  }, [router])

  return <div>認証処理中...</div>
}
```

```typescript
// app/auth/callback/actions.ts (Server Action)
'use server'

import { cookies } from 'next/headers'
import { getIronSession } from 'iron-session'

const sessionOptions = {
  password: process.env.SESSION_SECRET!,
  cookieName: '[PROJECT_NAME_LOWER]_session',
  cookieOptions: {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax' as const,
    maxAge: 2592000, // 30日間
  },
}

type SessionData = {
  accessToken: string
  refreshToken: string
}

export async function saveSessionAction(
  accessToken: string,
  refreshToken: string
) {
  const session = await getIronSession<SessionData>(cookies(), sessionOptions)

  session.accessToken = accessToken
  session.refreshToken = refreshToken

  await session.save()
}
```

**Server Componentでの使用例:**
```typescript
// app/dashboard/page.tsx (Server Component)
import { cookies } from 'next/headers'
import { getIronSession } from 'iron-session'
import { customInstance } from '@/lib/api-client'

export default async function Dashboard() {
  const session = await getIronSession(cookies(), sessionOptions)

  // バックエンドAPIを呼び出してユーザー情報取得（JWTデコードはバックエンド側で実施）
  const user = await customInstance({
    url: '/api/v1/users/me',
    method: 'GET',
    headers: {
      Authorization: `Bearer ${session.accessToken}`,
    },
  })

  return (
    <div>
      <h1>Welcome {user.name}</h1>
      <p>Email: {user.email}</p>
      <p>Role: {user.role}</p>
    </div>
  )
}
```

#### 2回目以降: Google One Tap認証

```http
POST /api/v1/auth/google/one-tap
Content-Type: application/json

{
  "idToken": "eyJhbGciOiJSUzI1NiIs..." // GoogleのID Token
}
```

**フロントエンドからの呼び出し:**
```typescript
// Google One Tap SDK初期化
google.accounts.id.initialize({
  client_id: process.env.NEXT_PUBLIC_GOOGLE_CLIENT_ID,
  callback: async (response) => {
    // ID Tokenをバックエンドに送信
    const res = await fetch('/api/v1/auth/google/one-tap', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ idToken: response.credential }),
    })

    const { accessToken, refreshToken } = await res.json()
    await saveSessionAction(accessToken, refreshToken)
    router.push('/dashboard')
  },
})

// One Tap表示
google.accounts.id.prompt()
```

**成功レスポンス (200 OK)**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expiresIn": 900
}
```

**バックエンド処理:**
1. ID Token検証（Google公開鍵で署名検証）
2. ユーザー情報抽出（sub, email, name）
3. 既存ユーザー確認（google_idで検索）
4. 独自JWTトークン生成
5. レスポンス返却

#### トークンリフレッシュ

```http
POST /api/v1/auth/refresh
Authorization: Bearer {refresh_token}
```

**成功レスポンス (200 OK)**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expiresIn": 900
}
```

**フロントエンドでの実装:**
```typescript
// Client Componentでのインターセプター（Server Actionを呼び出し）
axios.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      try {
        // Server Actionでリフレッシュ（iron-sessionから取得）
        const newAccessToken = await refreshTokenAction();

        // 元のリクエストを再送信
        error.config.headers.Authorization = `Bearer ${newAccessToken}`;
        return axios.request(error.config);
      } catch {
        // リフレッシュ失敗、再ログインへ
        await logoutAction();
        router.push('/login');
      }
    }
    return Promise.reject(error);
  }
);

// Server Action（別ファイル: app/auth/actions.ts）
async function refreshTokenAction() {
  'use server'
  const session = await getIronSession(cookies(), sessionOptions);
  const response = await fetch(`${process.env.NEXT_PUBLIC_API_URL}/api/v1/auth/refresh`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${session.refreshToken}`,
    },
  });

  if (!response.ok) throw new Error('Refresh failed');

  const { accessToken, refreshToken } = await response.json();

  session.accessToken = accessToken;
  session.refreshToken = refreshToken; // ローテーション対応
  await session.save();

  return accessToken;
}
```

**リフレッシュトークンの扱い（Phase 1）:**
- リフレッシュトークンは**ローテーションされる**（使用ごとに新しいトークンを発行）
- リフレッシュトークンのDB保存は行わない（JWT検証のみ）
- トークン期限切れ時は再ログインが必要
- セキュリティ: トークン再利用攻撃のリスクを軽減

#### ログアウト

**Phase 1ではバックエンドAPIは不要**です。フロントエンドのみで完結します。

**フロントエンドでの処理:**
```typescript
// Server Action（app/auth/actions.ts）
async function logoutAction() {
  'use server'
  const session = await getIronSession(cookies(), sessionOptions);
  session.destroy(); // iron-sessionのセッションを破棄
}

// Client Componentでの呼び出し
const handleLogout = async () => {
  await logoutAction();
  router.push('/login');
};
```

**Phase 1の仕様:**
- バックエンドにログアウトAPIは実装しない
- ステートレス方式のため、トークンを削除すれば実質ログアウト
- トークン自体は期限切れまで技術的には有効だが、フロントエンドで保持しないため利用不可

**Phase 2での拡張（将来検討）:**
- トークンブラックリスト機能（Redis等）
- 即座にトークンを無効化する仕組み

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
  "role": "USER",
  "createdAt": "2025-01-08T10:00:00Z",
  "updatedAt": "2025-01-08T10:00:00Z"
}
```

**フロントエンドでの呼び出し:**
```javascript
const { data } = await axios.get('/api/v1/auth/me', {
  headers: {
    Authorization: `Bearer ${accessToken}`
  }
});
```

## 4. データモデル

### エンティティ定義（Phase 1）

#### User エンティティ

| 項目名 | 型 | 制約 | 説明 |
|--------|---|------|------|
| id | UUID | PK | ユーザーID |
| google_id | VARCHAR(255) | UNIQUE, NOT NULL | Google OIDC ID（ID Tokenのsub） |
| email | VARCHAR(255) | UNIQUE, NOT NULL | メールアドレス |
| name | VARCHAR(100) | NOT NULL | 表示名 |
| role | VARCHAR(20) | NOT NULL, DEFAULT 'USER' | ユーザーロール（USER/ADMIN） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除） |

**Phase 1の変更点:**
- ~~RefreshToken エンティティ~~（削除: DB保存しないため不要）
- ~~UserSession エンティティ~~（削除: ステートレス方式のため不要）
- `google_id`カラムを追加（GoogleユーザーIDを保存）

### リレーション（Phase 1）
- なし（Userテーブルのみ）

**Phase 2での拡張（将来検討）:**
- RefreshTokenテーブルの追加（トークンローテーション用）
- UserSessionテーブルの追加（セッション管理用）
- トークンブラックリストテーブル（Redis推奨）

## 5. 処理フロー

### 認証シーケンス図（初回ログイン - ポップアップ方式）

```plantuml
@startuml
actor User as U
participant "親ウィンドウ\n(ログインページ)" as Parent
participant "ポップアップ\n(コールバック)" as Popup
participant "Server Action" as SA
participant "Backend API" as B
participant "Google OIDC" as G
database "Database" as D

U -> Parent: 「Googleでログイン」クリック
Parent -> Popup: window.open('/api/v1/auth/google')
Popup -> B: GET /api/v1/auth/google
B -> B: PKCE code_verifier生成\n（Spring Security自動）
B -> G: 302 Redirect to Google OIDC\n(code_challenge含む)
G -> U: 認証画面表示（ポップアップ内）
U -> G: Googleアカウントでログイン\nYouTube権限許可
G -> B: Redirect with code\nGET /oauth2/callback/google?code=xxx
B -> B: PKCE検証\n（Spring Security自動）
B -> B: OidcUserから情報取得
B -> D: ユーザー情報を保存/更新
B -> B: 独自JWTトークン生成\n（アクセス + リフレッシュ）
B -> Popup: 302 Redirect to\n/auth/callback#access_token=xxx&refresh_token=yyy
Popup -> Popup: Fragment (#以降) から\nトークンを抽出
Popup -> Parent: postMessage(\n{type: 'AUTH_SUCCESS',\naccessToken, refreshToken})
Parent -> SA: saveSessionAction(accessToken, refreshToken)
SA -> SA: iron-sessionで暗号化Cookie保存\n(HttpOnly, Secure, SameSite=Lax)
SA -> Parent: 保存完了
Parent -> Popup: popup.close()
Parent -> Parent: router.push('/dashboard')
Parent -> U: ログイン完了
@enduml
```

### 認証シーケンス図（2回目以降 - Google One Tap）

```plantuml
@startuml
actor User as U
participant "ログインページ" as Page
participant "Google One Tap\n(FedCM)" as OneTap
participant "Server Action" as SA
participant "Backend API" as B
database "Database" as D

U -> Page: ページを開く
Page -> OneTap: google.accounts.id.prompt()
OneTap -> U: One Tap UI表示\n（既存Googleアカウント検出）
U -> OneTap: 「○○として続行」クリック
OneTap -> Page: callback(response)\n（ID Token）
Page -> B: POST /api/v1/auth/google/one-tap\n{idToken: "xxx"}
B -> B: ID Token検証
B -> D: ユーザー情報確認\n（既存ユーザー）
B -> B: 独自JWTトークン生成
B -> Page: {accessToken, refreshToken}
Page -> SA: saveSessionAction(accessToken, refreshToken)
SA -> SA: iron-sessionで暗号化Cookie保存
SA -> Page: 保存完了
Page -> Page: router.push('/dashboard')
Page -> U: ログイン完了
@enduml
```

### トークンリフレッシュフロー（Phase 1 - ステートレス方式）

```plantuml
@startuml
actor User as U
participant "Frontend" as F
participant "Backend API" as B

F -> B: API呼び出し\n(Authorization: Bearer {expired_token})
B -> B: JWT検証\n署名OK、期限切れ
B -> F: 401 Unauthorized
F -> F: iron-sessionから\nリフレッシュトークン取得
F -> B: POST /api/v1/auth/refresh\n{refreshToken: "xxx"}
B -> B: リフレッシュトークン検証\n（署名・有効期限チェック）
alt リフレッシュトークン有効
    B -> B: 新しいアクセストークン生成
    B -> F: 200 OK\n{accessToken: "yyy", expiresIn: 900}
    F -> F: iron-sessionに新アクセストークン保存
    F -> B: API再呼び出し\n(Authorization: Bearer {new_token})
    B -> F: 200 OK with data
    F -> U: 画面更新
else リフレッシュトークン期限切れ
    B -> F: 401 Unauthorized
    F -> F: トークン削除
    F -> U: ログイン画面に遷移
end
@enduml
```

### ログアウトフロー（Phase 1 - iron-session）

```plantuml
@startuml
actor User as U
participant "Client Component" as C
participant "Server Action" as SA

U -> C: ログアウトボタンクリック
C -> SA: logoutAction()
SA -> SA: session.destroy()\n（iron-sessionを破棄）
SA -> C: 完了
C -> U: ログイン画面に遷移
@enduml
```

**Phase 1の特徴:**
- バックエンドAPIを呼び出さない（Server Actionで完結）
- iron-sessionのセッションを破棄
- トークン自体は期限切れまで技術的には有効（ステートレス方式）
- Phase 2でトークンブラックリスト機能を追加予定

## 6. エラーハンドリング設計

### エラーコード定義（Phase 1）

| エラーコード | HTTPステータス | メッセージ | 説明 |
|------------|--------------|-----------|------|
| AUTH_GOOGLE_OAUTH_FAILED | 500 | Google認証に失敗しました | OIDC認証プロセスでエラー |
| AUTH_TOKEN_INVALID | 401 | 認証トークンが無効です | JWTトークンの検証失敗 |
| AUTH_TOKEN_EXPIRED | 401 | 認証トークンの有効期限が切れています | JWTトークンの期限切れ |
| AUTH_REFRESH_TOKEN_INVALID | 401 | リフレッシュトークンが無効です | リフレッシュトークンの検証失敗 |
| AUTH_REFRESH_TOKEN_EXPIRED | 401 | リフレッシュトークンの有効期限が切れています | リフレッシュトークンの期限切れ |
| AUTH_PERMISSION_DENIED | 403 | 権限がありません | ロールベースアクセス制御で拒否 |
| AUTH_USER_NOT_FOUND | 404 | ユーザーが見つかりません | 指定されたユーザーが存在しない |
| AUTH_LOGIN_ATTEMPT_LIMIT_EXCEEDED | 429 | ログイン試行回数の上限を超えています | レートリミット（ログイン試行制限） |
| AUTH_GOOGLE_USER_INFO_FAILED | 500 | Googleからのユーザー情報取得に失敗しました | OAuth後のユーザー情報APIエラー |

**削除されたエラーコード（Phase 1では不要）:**
- ~~AUTH_SESSION_LIMIT_EXCEEDED~~（セッション管理なし）
- ~~AUTH_SESSION_NOT_FOUND~~（セッション管理なし）
- ~~AUTH_SESSION_EXPIRED~~（セッション管理なし）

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

## 7. テーブル設計（Phase 1）

> **🚨 重要**: このセクションで定義するテーブルは、必ず[全体設計のデータベース設計](../../architecture/database-design.md)にも反映すること
>
> ### 全体設計への反映手順
> 1. 以下のDDLを[データベース設計](../../architecture/database-design.md)の「テーブル定義（DDL）」セクションに追加
> 2. テーブル一覧セクションにテーブル概要を追加
> 3. 必要に応じて外部キー制約・インデックス設計セクションも更新

### テーブル定義詳細（Phase 1）

#### users テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | ユーザーID |
| google_id | VARCHAR(255) | UNIQUE, NOT NULL | Google OIDC ID（ID Tokenのsub） |
| email | VARCHAR(255) | UNIQUE, NOT NULL | メールアドレス |
| name | VARCHAR(100) | NOT NULL | 表示名 |
| role | VARCHAR(20) | NOT NULL, DEFAULT 'USER' | ユーザーロール（USER/ADMIN） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除） |

**変更点:**
- `google_id`カラムを追加（Google OAuth IDを保存）

**削除されたテーブル（Phase 1では不要）:**
- ~~refresh_tokens テーブル~~（DB保存なし）
- ~~user_sessions テーブル~~（セッション管理なし）

### DDL（PostgreSQL）- Phase 1

```sql
-- users テーブル
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    google_id   VARCHAR(255) NOT NULL UNIQUE,
    email       VARCHAR(255) NOT NULL UNIQUE,
    name        VARCHAR(100) NOT NULL,
    role        VARCHAR(20) NOT NULL DEFAULT 'USER',
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at  TIMESTAMP
);

-- インデックス（PostgreSQL形式）
CREATE INDEX idx_users_google_id ON users(google_id);
CREATE INDEX idx_users_email ON users(email);

-- PostgreSQL用の更新日時自動更新関数
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ language 'plpgsql';

-- トリガーの作成
CREATE TRIGGER update_users_updated_at
BEFORE UPDATE ON users
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

**Phase 1の特徴:**
- シンプルな1テーブル構成
- トークン・セッション管理テーブルなし
- `google_id`でGoogleユーザーを一意に識別

**Phase 2での拡張予定:**
- `refresh_tokens`テーブル追加（トークンローテーション用）
- `user_sessions`テーブル追加（セッション管理用）
- トークンブラックリスト（Redis推奨）

#### oauth2_tokens テーブル（Phase 1 - YouTube API用）
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | トークンID |
| user_id | UUID | FK (users.id), NOT NULL | ユーザーID |
| provider | VARCHAR(50) | NOT NULL | OAuth2プロバイダ（例: 'google'） |
| refresh_token | TEXT | NOT NULL | リフレッシュトークン（暗号化推奨） |
| expires_at | TIMESTAMP | NOT NULL | 有効期限 |
| scope | TEXT | NOT NULL | 許可されたスコープ |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

**説明:**
- YouTube API用のOAuth2トークンを保存
- [PROJECT_NAME]の独自JWTトークンとは別物
- 詳細な使用方法や更新処理は別仕様書（YouTube API連携機能）で記載

## 8. ER図（Phase 1）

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
  * google_id : VARCHAR(255) <<UNIQUE>>
  * email : VARCHAR(255) <<UNIQUE>>
  * name : VARCHAR(100)
  * role : VARCHAR(20)
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

entity "oauth2_tokens" as oauth2_tokens {
  * id : UUID <<PK>>
  --
  * user_id : UUID <<FK>>
  * provider : VARCHAR(50)
  * refresh_token : TEXT
  * expires_at : TIMESTAMP
  * scope : TEXT
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
}

users ||--o{ oauth2_tokens : "has"

note right of users
  Phase 1: ユーザー認証とYouTube API連携
  - users: [PROJECT_NAME]認証情報
  - oauth2_tokens: YouTube API用トークン

  Phase 2で追加予定:
  - refresh_tokens テーブル
  - user_sessions テーブル
end note

note right of oauth2_tokens
  YouTube API用OAuth2トークン
  詳細は別仕様書で記載
end note
@enduml
```

**Phase 1の特徴:**
- usersテーブル: [PROJECT_NAME]認証情報
- oauth2_tokensテーブル: YouTube API用OAuth2トークン
- ステートレスな認証方式（JWTトークンはiron-sessionで管理、DB保存なし）