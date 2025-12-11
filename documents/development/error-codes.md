# 📋 エラーコード一覧

このドキュメントは、[PROJECT_NAME]プロジェクトで使用するすべてのエラーコードを一元管理するための一覧です。
新規エラーコードを実装した際は、必ずこの一覧に追記してください。

## 📌 概要

### 目的
- エラーコードの重複防止
- フロントエンド・バックエンド間でのエラーコード共有
- エラー対応の標準化
- ユーザーサポート時の参照資料

### 運用ルール
1. **新規エラーコード実装時は必ずこの一覧に追記する**
2. エラーコードは機能別にグループ化する
3. 命名規則に従ってエラーコードを作成する
4. HTTPステータスコードと適切にマッピングする
5. ユーザー向けメッセージは日本語で記載する

## 🔤 命名規則

エラーコードの命名規則については以下を参照：
- 📘 [エラーハンドリング設計 - 命名規則](development-policy.md#61-エラーコード命名規則)

基本形式: `[機能]_[エラー種別]_[詳細]`

## 📊 エラーコード一覧

### 記載例

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| USER_NOT_FOUND | 404 | ユーザーが見つかりません | 指定されたIDのユーザーが存在しない | ユーザーIDを確認してください |
| USER_EMAIL_DUPLICATE | 409 | このメールアドレスは既に使用されています | 登録済みのメールアドレスで新規登録を試みた | 別のメールアドレスを使用するか、ログインしてください |
| AUTH_TOKEN_EXPIRED | 401 | 認証トークンの有効期限が切れています | JWTトークンの有効期限切れ | 再度ログインしてください |
| AUTH_INVALID_CREDENTIALS | 401 | メールアドレスまたはパスワードが正しくありません | ログイン認証失敗 | 入力内容を確認してください |
| VALIDATION_ERROR | 400 | 入力値が不正です | リクエストパラメータのバリデーションエラー | エラーメッセージに従って入力を修正してください |

### 共通エラー (COMMON_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| COMMON_VALIDATION_ERROR | 400 | 入力値が不正です | リクエストパラメータのバリデーションエラー | エラーメッセージに従って入力を修正してください |
| COMMON_INVALID_REQUEST | 400 | 不正なリクエストです | リクエスト内容が不正 | リクエスト内容を確認してください |
| COMMON_INVALID_REQUEST_FORMAT | 400 | リクエストの形式が不正です | JSONフォーマットエラー等 | リクエストの形式を確認してください |
| COMMON_RESOURCE_NOT_FOUND | 404 | リソースが見つかりません | 指定されたリソースが存在しない | リソースIDを確認してください |
| COMMON_CONFLICT | 409 | リクエストが競合しています | データの競合が発生 | しばらく待ってから再試行してください |
| COMMON_INTERNAL_ERROR | 500 | 内部エラーが発生しました | システム内部エラー | しばらく待ってから再試行してください |
| COMMON_INTERNAL_SERVER_ERROR | 500 | システムエラーが発生しました | サーバー内部エラー | しばらく待ってから再試行してください |
| VALIDATION_ERROR | 400 | 入力値が正しくありません | バリデーションエラー | 入力内容を確認してください |
| ACCESS_DENIED | 403 | アクセスが拒否されました | 権限不足 | 管理者にお問い合わせください |
| INVALID_ARGUMENT | 400 | 不正な引数です | 引数が無効 | 正しい値を指定してください |
| INVALID_STATE | 409 | 状態が不正です | 操作が現在の状態では実行不可 | 状態を確認してください |
| INTERNAL_SERVER_ERROR | 500 | 内部サーバーエラーが発生しました | システムエラー | しばらく時間をおいてから再度お試しください |
| COMMON_DATABASE_ERROR | 500 | データベースエラーが発生しました | DB接続/クエリエラー | しばらく待ってから再試行してください |
| COMMON_EXTERNAL_API_ERROR | 500 | 外部API呼び出しに失敗しました | 外部サービス連携エラー | しばらく待ってから再試行してください |
| COMMON_SERVICE_UNAVAILABLE | 503 | サービスが利用できません | サービス一時停止中 | しばらく待ってから再試行してください |

### 企画作成機能 (CONTENT_PLANNING_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| CONTENT_PLANNING_CHANNEL_NOT_SELECTED | 400 | チャンネルが選択されていません | チャンネル未選択での企画開始 | チャンネルを選択してください |
| CONTENT_PLANNING_PROJECT_NOT_FOUND | 404 | 企画が見つかりません | 指定企画ID不存在 | 企画IDを確認してください |
| CONTENT_PLANNING_KEYWORD_REQUIRED | 400 | キーワードの選択が必要です | キーワード未選択 | キーワードを選択してください |
| INVALID_CHANNEL_CONCEPT_ID | 400 | チャンネルコンセプト設定IDは必須です | フロントエンドバリデーション（企画作成時） | チャンネルコンセプト設定を選択してください |
| INVALID_CONTENT_TYPE | 400 | コンテンツタイプは必須です | フロントエンドバリデーション（企画作成時） | コンテンツタイプを選択してください |
| CONTENT_PLANNING_MASTRA_API_FAILED | 502 | AI処理中にエラーが発生しました | Mastra API呼び出し失敗 | しばらく待ってから再試行してください |
| CONTENT_PLANNING_TITLE_EVALUATION_FAILED | 500 | タイトル評価処理に失敗しました | 評価スコア算出エラー | しばらく待ってから再試行してください |
| CONTENT_PLANNING_SCRIPT_GENERATION_FAILED | 502 | 台本生成に失敗しました | 台本生成API エラー | しばらく待ってから再試行してください |
| CONTENT_PLANNING_EDIT_CONFLICT | 409 | 他の操作と競合しました | 同時編集競合 | しばらく待ってから再試行してください |
| CONTENT_PLANNING_PREMIUM_REQUIRED | 403 | この機能は有料プランでのみ利用可能です | 有料機能の利用制限 | プランをアップグレードしてください |
| CONTENT_PLANNING_RATE_LIMIT_EXCEEDED | 429 | 企画生成の上限に達しました | API呼び出し制限 | しばらく待ってから再試行してください |
| CONTENT_PLANNING_CONCEPT_INCOMPLETE | 400 | チャンネルコンセプト設計が完了していません | キーワード・ペルソナが生成されていない | チャンネルコンセプト設計を完了してください |
| CONTENT_PLANNING_INVALID_PROJECT_STATE | 400 | 企画の状態が不正です | 段階的保存での状態不正 | 正しい手順で進めてください |

### 認証・認可関連 (AUTH_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| AUTH_INVALID_TOKEN | 401 | 無効なトークンです | JWTトークンの検証失敗 | 再度ログインしてください |
| AUTH_TOKEN_EXPIRED | 401 | トークンが期限切れです | JWTトークンの期限切れ | 再度ログインしてください |
| AUTH_TOKEN_REFRESH_FAILED | 500 | トークンのリフレッシュに失敗しました | OAuth2トークンリフレッシュエラー | 再度ログインしてください |
| AUTH_UNAUTHORIZED | 401 | 認証が必要です | 認証されていないリクエスト | ログインしてください |
| AUTH_INVALID_STATE | 401 | 無効なstateパラメータです | OAuth2 stateパラメータが無効 | 再度認可フローを開始してください |
| AUTH_STATE_EXPIRED | 401 | stateパラメータの有効期限が切れています | OAuth2 stateパラメータの有効期限切れ（10分） | 再度認可フローを開始してください |
| AUTH_STATE_ALREADY_USED | 401 | stateパラメータは既に使用済みです | OAuth2 stateパラメータの再利用検知（リプレイ攻撃対策） | 再度認可フローを開始してください |
| AUTH_PERMISSION_DENIED | 403 | 権限がありません | アクセス権限不足 | 管理者に権限付与を依頼してください |
| AUTH_LOGIN_ATTEMPT_LIMIT_EXCEEDED | 429 | ログイン試行回数が上限に達しています | ログイン失敗回数超過 | しばらく待ってから再試行してください |
| AUTH_GOOGLE_OAUTH_FAILED | 500 | Google認証に失敗しました | OAuth認証プロセスエラー | しばらく待ってから再試行してください |
| AUTH_GOOGLE_USER_INFO_FAILED | 500 | Googleユーザー情報の取得に失敗しました | ユーザー情報取得エラー | しばらく待ってから再試行してください |
| AUTH_PKCE_VERIFICATION_FAILED | 400 | PKCE検証に失敗しました | code_verifierが一致しない、またはPKCEパラメータが不正 | 再度ログインしてください |
| AUTH_ONE_TAP_FAILED | 500 | Google One Tap認証に失敗しました | One Tap認証プロセスでエラー | 手動ログインをお試しください |
| AUTH_ONE_TAP_INIT_FAILED | 500 | Google One Tapの初期化に失敗しました | SDK初期化エラー | 手動ログインをお試しください |
| AUTH_GOOGLE_OIDC_FAILED | 500 | Google OIDC認証に失敗しました | OpenID Connect認証プロセスエラー | しばらく待ってから再試行してください |
| AUTH_ONE_TAP_INVALID_TOKEN | 401 | One Tap ID Tokenの検証に失敗しました | ID Token検証失敗 | 再度ログインしてください |
| AUTH_ONE_TAP_ID_TOKEN_INVALID | 401 | ID Tokenが無効です | ID Token検証失敗 | 再度ログインしてください |
| AUTH_POSTMESSAGE_ORIGIN_MISMATCH | 401 | postMessageのOriginが一致しません | クロスオリジン攻撃検知 | 再度ログインしてください |
| AUTH_FEDCM_DISABLED | 403 | ブラウザの設定でサードパーティログインが無効化されています | FedCM機能がブラウザ設定で無効化されている | アドレスバー左のアイコンから有効化するか、手動ログインをお試しください |

#### OAuth 2.0標準エラーコード（Fragment形式）

**実装**: `product.service.authentication.OidcAuthenticationFailureHandler`
**返却形式**: `/api/auth/callback#error={code}&error_description={message}` (RFC 6749準拠)

> **注意**: OAuth 2.0標準エラーコードは`lower_snake_case`形式です（RFC 6749で規定）。プロジェクト内の他のエラーコードとは形式が異なります。

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| access_denied | 302 (Redirect) | ユーザーが認証を拒否しました | OAuth認証フローでユーザーが認証を拒否 | 再度ログインを試してください |
| server_error | 302 (Redirect) | 認証に失敗しました。再度お試しください。 | 認証サーバー内部エラー | しばらく待ってから再試行してください |
| invalid_request | 302 (Redirect) | リクエストが不正です | OAuth認証リクエストが不正 | パラメータを確認してください |
| unauthorized_client | 302 (Redirect) | クライアントが認証されていません | クライアント認証失敗 | 管理者にお問い合わせください |
| temporarily_unavailable | 302 (Redirect) | 一時的に利用できません | 認証サービスが一時的に利用不可 | しばらく待ってから再試行してください |

参考: [RFC 6749 - Section 4.1.2.1](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1.2.1)

### 認可・無料体験関連 (AUTHZ_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| AUTHZ_TRIAL_LIMIT_EXCEEDED | 429 | 無料体験の利用制限に達しました | GUESTユーザーが12回の利用制限を超過 | 有料プランにアップグレードしてください |
| AUTHZ_PERMISSION_DENIED | 403 | この機能の利用権限がありません | ロールによる機能制限 | 管理者に権限付与を依頼してください |
| AUTHZ_ALREADY_UPGRADED | 400 | 既に有料会員です | 同じロールへの変更を試みた | 既に有料会員のため操作不要です |
| AUTHZ_CANNOT_MODIFY_SELF | 403 | 自分自身のロールは変更できません | ADMIN自身のロール変更試行 | 他の管理者に依頼してください |
| AUTHZ_CANNOT_DELETE_SELF | 403 | 自分自身は削除できません | ADMIN自身の削除試行 | 他の管理者に依頼してください |
| AUTHZ_USER_NOT_FOUND | 404 | ユーザーが見つかりません | 指定されたユーザーIDが存在しない | ユーザーIDを確認してください |
| AUTHZ_INVALID_ROLE | 400 | 無効なロールです | ADMINロールへの変更を試みた（ADMIN変更は管理者APIで実施） | 有効なロール（GUEST/USER）を指定してください |
| AUTHZ_INVALID_UPGRADE_PATH | 400 | 不正なロール変更です | 許可されていないロール変更パスでの変更を試みた（Phase 1ではGUEST→USERのみ） | 正しいロール変更パスを指定してください |
| AUTHZ_UPGRADE_FAILED | 500 | ロールの昇格に失敗しました | 昇格処理中のシステムエラー | しばらく待ってから再試行してください |

### ユーザー関連 (USER_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| USER_NOT_FOUND | 404 | ユーザーが見つかりません | 指定されたユーザーが存在しない | ユーザーIDを確認してください |
| USER_EMAIL_DUPLICATE | 409 | このメールアドレスは既に使用されています | 登録済みメールアドレス | 別のメールアドレスを使用するか、ログインしてください |
| USER_REGISTRATION_FAILED | 400 | ユーザー登録に失敗しました | ユーザー登録処理エラー | 入力内容を確認してください |
| USER_UPDATE_FAILED | 400 | ユーザー情報の更新に失敗しました | ユーザー情報更新エラー | 入力内容を確認してください |
| USER_DELETE_FAILED | 400 | ユーザーの削除に失敗しました | ユーザー削除処理エラー | しばらく待ってから再試行してください |
| USER_NAVIGATION_CHECK_FAILED | 500 | 画面遷移の判定に失敗しました | ログイン後の画面遷移判定処理エラー | しばらく待ってから再試行してください |


### チャンネル管理 (CHANNEL_) **[統合済み]**

**注意**: `ChannelSetup` と `ChannelConceptSetting` が統合されました。エラーコードも統合後の構造に対応します。

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| CHANNEL_NOT_FOUND | 404 | チャンネルコンセプト設定が見つかりません | 指定されたチャンネルコンセプト設定が存在しない | 設定IDを確認してください |
| CHANNEL_CONCEPT_SETTING_NOT_FOUND | 404 | チャンネルコンセプト設定が見つかりません | 指定されたチャンネルコンセプト設定が存在しない | 設定IDを確認してください |
| CHANNEL_CONCEPT_NOT_FOUND | 404 | チャンネルコンセプトが見つかりません | 指定されたコンセプトが存在しない | コンセプトIDを確認してください |
| CHANNEL_PERSONA_NOT_FOUND | 404 | ペルソナが見つかりません | 指定されたペルソナが存在しない | ペルソナIDを確認してください |
| CHANNEL_SETUP_REQUIRED | 400 | YouTubeでやりたいことが入力されていません | youtube_purposeの必須入力チェック | YouTubeでやりたいことを入力してください |
| CHANNEL_SETUP_TOO_LONG | 400 | 入力内容が長すぎます（1000文字以内） | youtube_purposeが1000文字を超過 | 1000文字以内で入力してください |
| SERVICE_DETAILS_REQUIRED | 400 | サービスの詳細が入力されていません | service_detailsの必須入力チェック | サービスの詳細（URLまたは説明）を入力してください |
| SERVICE_DETAILS_TOO_LONG | 400 | サービスの詳細が長すぎます（2000文字以内） | service_detailsが2000文字を超過 | 2000文字以内で入力してください |
| SERVICE_DETAILS_INVALID_URL | 400 | 無効なURL形式です | URL形式の検証エラー（URL入力時） | 正しいURL形式で入力してください |
| SERVICE_DETAILS_ANALYSIS_FAILED | 500 | サービス詳細の分析に失敗しました | AI分析エラー | しばらく時間をおいてから再度お試しください |
| CHANNEL_SETUP_TYPE_INVALID | 400 | チャンネルタイプの選択が必要です | channel_typeの選択エラー | 新規または既存チャンネルを選択してください |
| CHANNEL_CONCEPT_DESIGN_INCOMPLETE | 400 | チャンネルコンセプト設計が未完了です | is_concept_design_completedがfalse | コンセプト設計を完了してください |
| CHANNEL_CONCEPT_DESIGN_ALREADY_COMPLETED | 400 | チャンネルコンセプト設計は既に完了しています | is_concept_design_completedがtrue | 既に完了済みの設定です |
| CHANNEL_SETUP_GENERATION_FAILED | 500 | チャンネルコンセプト設定からのペルソナ生成に失敗しました | 統合エンティティでのAI処理エラー | しばらく時間をおいてから再度お試しください |
| CHANNEL_CONCEPT_GENERATION_FAILED | 500 | コンセプト案の生成に失敗しました | AI生成プロセスでエラー | しばらく時間をおいてから再度お試しください |
| CHANNEL_PERSONA_GENERATION_FAILED | 500 | ペルソナの生成に失敗しました | AI生成プロセスでエラー | しばらく時間をおいてから再度お試しください |
| CHANNEL_PERSONA_REGENERATION_FAILED | 500 | ペルソナの再生成に失敗しました | AI再生成プロセスでエラー | しばらく時間をおいてから再度お試しください |
| INVALID_CHANNEL_CONCEPT_SETTING | 400 | 無効なチャンネルコンセプト設定です | 設定内容が不正 | 設定内容を確認してください |
| CHANNEL_UPDATE_FAILED | 400 | 更新に失敗しました | 更新処理でエラー | 入力内容を確認してください |
| CANNOT_DELETE_LAST_CHANNEL | 400 | 最後のチャンネルコンセプトは削除できません | ユーザーが保有する最後の1つのチャンネルコンセプトを削除しようとした | 最低1つのチャンネルコンセプトを保持する必要があります |
| CHANNEL_CONCEPT_UPDATE_REQUIRED | 400 | コンセプト内容の更新が必要です | 変更内容が不十分または無効 | チャンネル運用の目的または商品情報を編集してください |
| CHANNEL_CONCEPT_NOT_CONFIRMED | 400 | コンセプトが確定されていません | コンセプト未確定状態でキーワード生成を試みた | コンセプトを確定してから再度お試しください |
| CHANNEL_CONCEPT_KEYWORDS_ALREADY_GENERATED | 409 | キーワードは既に生成済みです | 同一コンセプトで既にキーワード生成済み | 新しいキーワードを生成する場合は、コンセプトを再生成してください |
| CHANNEL_CONCEPT_KEYWORD_GENERATION_FAILED | 500 | キーワード生成に失敗しました | キーワード生成処理でエラー | しばらく時間をおいてから再度お試しください |
| COMMON_GOALS_GENERATION_FAILED | 500 | 共通ゴールの生成に失敗しました | AI生成プロセスでエラー | しばらく時間をおいてから再度お試しください |
| CHANNEL_KEYWORDS_GENERATION_FAILED | 500 | キーワードの生成に失敗しました | AI生成プロセスでエラー | しばらく時間をおいてから再度お試しください |
| CHANNEL_NAME_GENERATION_FAILED | 500 | チャンネル名の生成に失敗しました | AI生成プロセスでエラー | しばらく時間をおいてから再度お試しください |
| CHANNEL_NAME_KEYWORD_NOT_FOUND | 404 | キーワードが見つかりません | キーワードが未設定 | チャンネルコンセプト設計を完了してください |
| CHANNEL_DATA_SAVE_FAILED | 500 | チャンネルコンセプト設定の保存に失敗しました | 統合エンティティの保存エラー | しばらく時間をおいてから再度お試しください |
| CONCEPT_NOT_SELECTED | 400 | コンセプト案を選択してください | コンセプト未選択でのAPI呼び出し | コンセプト案を選択してください |
| CHANNEL_SETUP_FAILED | 500 | チャンネル初期設定の送信に失敗しました | 初期設定API呼び出し失敗 | しばらく時間をおいてから再度お試しください |
| CONCEPT_SELECTION_FAILED | 500 | コンセプト案の選択に失敗しました | コンセプト選択API呼び出し失敗 | しばらく時間をおいてから再度お試しください |
| CHANNEL_SETUP_COMPLETION_FAILED | 500 | チャンネル設計の完了処理に失敗しました | チャンネル設計完了API呼び出し失敗 | しばらく時間をおいてから再度お試しください |
| BUSINESS_LOGIC_ERROR | 422 | ビジネスロジックエラーが発生しました | 処理可能だが業務ロジック上のエラー | エラー内容を確認してください |

#### AI API (AI_API_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| AI_API_ERROR | 502 | AI API呼び出しに失敗しました | AI APIとの通信エラー | しばらく時間をおいてから再度お試しください |

### ダッシュボード (DASHBOARD_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| DASHBOARD_DATA_FETCH_FAILED | 500 | ダッシュボードデータの取得に失敗しました | 内部エラーによるデータ取得失敗 | ページを再読み込みしてください |
| DASHBOARD_YOUTUBE_SYNC_FAILED | 502 | YouTube Analyticsとの同期に失敗しました | YouTube API接続エラー | しばらく時間をおいてから再度お試しください |
| DASHBOARD_CACHE_EXPIRED | 200 | キャッシュデータの有効期限が切れています（新規取得中） | 28日経過によるキャッシュ無効 | 自動的に最新データを取得中です |
| DASHBOARD_YOUTUBE_NOT_CONNECTED | 400 | YouTubeチャンネルが連携されていません | YouTube OAuth未完了 | 設定画面からYouTube連携を行ってください |
| DASHBOARD_RATE_LIMIT_EXCEEDED | 429 | API呼び出し回数の上限に達しました | YouTube APIレート制限 | しばらく時間をおいてから再度お試しください |
| DASHBOARD_INVALID_DATE_RANGE | 400 | 無効な日付範囲が指定されました | 日付パラメータ不正 | 正しい日付範囲を指定してください |

### 動画分析 (VIDEO_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| （実装時に追記） | | | | |

### AI機能 (AI_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| （実装時に追記） | | | | |

### 決済 (PAYMENT_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| （実装時に追記） | | | | |

### 外部API連携

#### YouTube API (YOUTUBE_API_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| YOUTUBE_CHANNEL_NOT_FOUND | 404 | YouTubeチャンネルが見つかりません | YouTube APIでチャンネル情報取得失敗 | YouTube連携を確認してください |
| YOUTUBE_API_CONNECTION_FAILED | 500 | YouTube APIへの接続に失敗しました | YouTube Data API接続エラー | インターネット接続を確認し、再度お試しください |
| YOUTUBE_API_CALL_FAILED | 500 | YouTube API呼び出しに失敗しました | YouTube Data API呼び出しエラー | しばらく時間をおいてから再度お試しください |
| YOUTUBE_API_QUOTA_EXCEEDED | 429 | YouTube APIのクォータ制限に達しました | YouTube Data APIのクォータ超過 | しばらく時間をおいてから再度お試しください（翌日にリセット） |
| YOUTUBE_CONNECTION_FAILED | 500 | YouTube連携に失敗しました | YouTube連携処理中のエラー | しばらく時間をおいてから再度お試しください |
| YOUTUBE_NOT_CONNECTED | 400 | YouTubeチャンネルが連携されていません | YouTube未連携状態でのAPI呼び出し | YouTubeチャンネルと連携してください |
| YOUTUBE_ALREADY_CONNECTED | 409 | YouTubeチャンネルは既に連携されています | 既に同じチャンネルと連携済み | 連携を解除してから再度お試しください |
| YOUTUBE_DISCONNECT_FAILED | 500 | YouTube連携の解除に失敗しました | 連携解除処理でエラー発生 | しばらく時間をおいてから再度お試しください |

#### Gemini API (GEMINI_API_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| GEMINI_API_QUOTA_EXCEEDED | 503 | AI生成サービスの利用上限に達しました | Gemini APIクォータ制限 | しばらく時間をおいてから再度お試しください |
| GEMINI_API_TIMEOUT | 504 | AI生成処理がタイムアウトしました | Gemini API応答タイムアウト | しばらく時間をおいてから再度お試しください |
| GEMINI_API_INVALID_RESPONSE | 502 | AI生成サービスから不正な応答を受信しました | Gemini APIレスポンス異常 | しばらく時間をおいてから再度お試しください |
| GEMINI_API_KEY_REQUIRED | 400 | AI機能を利用するにはGemini APIキーの設定が必要です | Gemini APIキーが未設定 | 設定画面でAPIキーを設定してください |
| GEMINI_API_KEY_INVALID | 401 | 設定されたGemini APIキーが無効です | APIキーの形式エラーまたは認証失敗 | 正しいAPIキーを設定してください |
| GEMINI_API_CONNECTION_FAILED | 502 | Gemini APIへの接続に失敗しました | ネットワークエラーまたはサービス障害 | インターネット接続を確認し、再度お試しください |
| GEMINI_API_CALL_FAILED | 500 | Gemini API呼び出しに失敗しました | Gemini API呼び出し処理エラー | しばらく時間をおいてから再度お試しください |

#### Stripe API (STRIPE_API_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| （実装時に追記） | | | | |

#### Mastraワークフロー (WORKFLOW_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| WORKFLOW_CREATE_FAILED | 500 | ワークフロー実行の開始に失敗しました | Mastraワークフロー作成エラー | しばらく時間をおいてから再度お試しください |
| WORKFLOW_EXECUTION_FAILED | 500 | ワークフロー実行中にエラーが発生しました | Mastraワークフロー内部エラー | しばらく時間をおいてから再度お試しください |
| WORKFLOW_RUN_NOT_FOUND | 404 | 指定されたワークフロー実行が見つかりません | 不正なrunIDでの状態確認 | 正しいワークフロー実行IDを指定してください |
| WORKFLOW_TIMEOUT | 504 | ワークフロー実行がタイムアウトしました | 長時間実行での失敗 | しばらく時間をおいてから再度お試しください |
| MASTRA_SERVICE_UNAVAILABLE | 503 | Mastraサービスへの接続に失敗しました | Mastraサーバー障害 | しばらく時間をおいてから再度お試しください |

### 企画作成関連 (CONTENT_PLANNING_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| CONTENT_PLANNING_CHANNEL_NOT_SELECTED | 400 | チャンネルが選択されていません | チャンネル未選択での企画開始 | チャンネルを選択してください |
| CONTENT_PLANNING_SESSION_NOT_FOUND | 404 | 企画セッションが見つかりません | 指定セッションID不存在 | セッションIDを確認してください |
| CONTENT_PLANNING_SESSION_EXPIRED | 410 | 企画セッションの有効期限が切れています | セッション期限切れ | 新しいセッションを開始してください |
| CONTENT_PLANNING_KEYWORD_REQUIRED | 400 | キーワードの選択が必要です | キーワード未選択 | キーワードを選択してください |
| CONTENT_PLANNING_MASTRA_API_FAILED | 502 | AI処理中にエラーが発生しました | Mastra API呼び出し失敗 | しばらく時間をおいてから再度お試しください |
| CONTENT_PLANNING_PERSONA_GENERATION_FAILED | 502 | ペルソナ生成に失敗しました | ペルソナ生成処理エラー | しばらく時間をおいてから再度お試しください |
| CONTENT_PLANNING_CUSTOM_KEYWORD_GENERATION_FAILED | 502 | カスタムキーワード生成に失敗しました | カスタムキーワード生成処理エラー | しばらく時間をおいてから再度お試しください |
| CONTENT_PLANNING_INPUT_TEXT_TOO_LONG | 400 | 入力テキストは1000文字以内で入力してください | 入力文字数制限超過 | 1000文字以内で入力してください |
| CONTENT_PLANNING_INPUT_TEXT_REQUIRED | 400 | 入力テキストは必須です | 入力テキスト未入力 | 入力テキストを入力してください |
| CONTENT_PLANNING_TITLE_EVALUATION_FAILED | 500 | タイトル評価処理に失敗しました | 評価スコア算出エラー | しばらく時間をおいてから再度お試しください |
| CONTENT_PLANNING_SCRIPT_GENERATION_FAILED | 502 | 台本生成に失敗しました | 台本生成API エラー | しばらく時間をおいてから再度お試しください |
| CONTENT_PLANNING_EDIT_CONFLICT | 409 | 他の操作と競合しました | 同時編集競合 | ページを再読み込みしてください |
| CONTENT_PLANNING_PREMIUM_REQUIRED | 403 | この機能は有料プランでのみ利用可能です | 有料機能の利用制限 | 有料プランにアップグレードしてください |
| CONTENT_PLANNING_RATE_LIMIT_EXCEEDED | 429 | 企画生成の上限に達しました | API呼び出し制限 | しばらく時間をおいてから再度お試しください |
| CONTENT_PLANNING_CONCEPT_INCOMPLETE | 400 | チャンネルコンセプト設計が完了していません | キーワード・ペルソナが生成されていない | チャンネルコンセプト設計を完了してください |
| CONTENT_PLANNING_SESSION_DATA_CORRUPTED | 500 | セッションデータが破損しています | JSONパースエラーなど予期しないデータ破損 | サポートにお問い合わせください |

### 企画管理 (PROJECT_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| PROJECT_NOT_FOUND | 404 | 企画が見つかりません | 指定IDの企画が存在しない | 企画IDを確認してください |
| PROJECT_ACCESS_DENIED | 403 | この企画へのアクセス権限がありません | 他ユーザーの企画へのアクセス | 自分の企画のみアクセス可能です |
| PROJECT_INVALID_STATUS | 400 | 無効なステータスです | 許可されていないステータス値 | 正しいステータス値を指定してください |
| PROJECT_STATUS_TRANSITION_ERROR | 400 | このステータス変更は許可されていません | 不正なステータス遷移 | ステータスは前進のみ可能です |
| PROJECT_RESTORE_EXPIRED | 410 | 復元期限が過ぎています | 30日以上経過した破棄企画の復元 | 30日以内の企画のみ復元可能です |
| PROJECT_EDIT_CONFLICT | 409 | 編集中のセッションが存在します | 同時編集の競合 | しばらく待ってから再度お試しください |
| PROJECT_SEARCH_INVALID | 400 | 検索条件が無効です | 不正な検索パラメータ | 正しい検索条件を入力してください |
| PROJECT_BULK_LIMIT_EXCEEDED | 400 | 一括操作の上限を超えています | 100件を超える一括操作 | 100件以下に分割してください |
| PROJECT_BULK_PARTIAL_FAILURE | 207 | 一部の操作が失敗しました | 一括操作の部分失敗 | 詳細はレスポンスを確認してください |
| PROJECT_DUPLICATE_IDS | 400 | 重複したIDが含まれています | 一括操作で同じIDが複数指定された | 重複を除いてください |
| PROJECT_INVALID_ID | 400 | 無効なID形式です | UUID形式でないIDが指定された | 正しいUUID形式で指定してください |

### お問い合わせ (CONTACT_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| CONTACT_VALIDATION_ERROR | 400 | 入力内容に誤りがあります | バリデーションエラー | 入力内容を確認してください |
| CONTACT_CATEGORY_INVALID | 400 | 無効なカテゴリが選択されました | カテゴリ値が不正 | 正しいカテゴリを選択してください |
| CONTACT_SUBJECT_TOO_LONG | 400 | 件名は100文字以内で入力してください | 件名の文字数超過 | 100文字以内で入力してください |
| CONTACT_CONTENT_TOO_SHORT | 400 | 本文は10文字以上で入力してください | 本文の文字数不足 | 10文字以上で入力してください |
| CONTACT_CONTENT_TOO_LONG | 400 | 本文は2000文字以内で入力してください | 本文の文字数超過 | 2000文字以内で入力してください |
| CONTACT_UNAUTHORIZED | 401 | 認証が必要です | 未認証でのアクセス | ログインしてください |
| CONTACT_MAIL_SEND_FAILED | 500 | メール送信に失敗しました | メールサーバーエラー | しばらく時間をおいてから再度お試しください |

### 関連流入元分析 (RELATED_INFLOW_)

| エラーコード | HTTPステータス | メッセージ | 説明 | 対処法 |
|------------|--------------|-----------|------|-------|
| RELATED_INFLOW_CSV_PARSE_FAILED | 400 | CSV解析に失敗しました | CSVファイルの形式が不正 | 正しい形式のCSVファイルをアップロードしてください |
| RELATED_INFLOW_CSV_EMPTY | 400 | CSVファイルに有効なデータがありません | データ行が存在しない | 有効なデータを含むCSVファイルをアップロードしてください |

## 🔢 HTTPステータスコードマッピング

| HTTPステータス | 用途 | エラーコード例 |
|--------------|------|--------------|
| 400 Bad Request | バリデーションエラー、不正なリクエスト | VALIDATION_ERROR, INVALID_FORMAT |
| 401 Unauthorized | 認証エラー | AUTH_TOKEN_EXPIRED, AUTH_INVALID_CREDENTIALS |
| 403 Forbidden | 認可エラー、権限不足 | AUTH_PERMISSION_DENIED, AUTH_ACCESS_DENIED |
| 404 Not Found | リソースが存在しない | USER_NOT_FOUND, CHANNEL_NOT_FOUND |
| 409 Conflict | 競合、重複 | USER_EMAIL_DUPLICATE, CHANNEL_NAME_DUPLICATE |
| 422 Unprocessable Entity | ビジネスロジックエラー | PAYMENT_INSUFFICIENT_BALANCE |
| 429 Too Many Requests | レート制限 | RATE_LIMIT_EXCEEDED |
| 500 Internal Server Error | システムエラー | INTERNAL_SERVER_ERROR |
| 502 Bad Gateway | 外部サービスエラー | EXTERNAL_SERVICE_ERROR |
| 503 Service Unavailable | サービス利用不可 | SERVICE_MAINTENANCE, YOUTUBE_API_QUOTA_EXCEEDED |

## 📝 エラーコード追加手順

1. **エラーコードの設計**
   - 命名規則に従ってエラーコードを決定
   - 適切なHTTPステータスコードを選択
   - ユーザー向けメッセージを日本語で作成

2. **実装**
   - バックエンド: 例外クラスにエラーコードを定義
   - フロントエンド: エラーハンドリングでエラーコードを処理

3. **ドキュメント更新**
   - **この一覧に必ず追記する**
   - 該当する機能カテゴリのテーブルに行を追加
   - すべての項目を漏れなく記入

4. **レビュー**
   - PRレビュー時にエラーコード一覧への追記を確認

## 🔗 関連ドキュメント

- 📘 [開発ガイドライン - エラーハンドリング設計](development-policy.md#6-エラーハンドリング設計)
- 📘 [バックエンドコーディング規約 - 例外処理](coding-rules/backend-rules.md#6-例外処理規約)
- 📘 [API仕様書](../../backend/src/main/resources/api-docs.yaml)（作成予定）