# 📊 データベース設計

[PROJECT_NAME]の全体的なデータベース設計を管理するドキュメントです。
各機能仕様書で定義されたテーブル設計・ER図を統合し、システム全体のデータ構造を定義します。

## 🔍 概要

このドキュメントは、個別の機能仕様書で定義されたデータベース設計を統合し、
システム全体の観点から整合性を保つための中央管理ドキュメントです。

### 基本方針
- **データベース**: PostgreSQL（バージョンは[技術スタック](./tech-stack.md#データベース)参照）
- **命名規則**: snake_case
- **必須カラム**: id, created_at, updated_at, deleted_at（論理削除）
- **文字エンコーディング**: UTF-8
- **タイムゾーン**: UTC

### エンティティ設計
- **BaseEntity**: 共通項目（id, created_at, updated_at, deleted_at）を提供するベースクラス
- **継承構造**: Channel, Keywordエンティティ等がBaseEntityを継承
- **対象外**: Userエンティティは特殊な日時フィールド構成のため独立

### Phase 1認証設計の注意事項
- **refresh_tokens**テーブルと**user_sessions**テーブルは**Phase 1では実装しません**
- Phase 1はステートレスな認証方式（トークンDB保存なし）
- Phase 2（本格運用前）でPKCE方式への移行時に追加予定

## 📐 全体ER図

システム全体のエンティティ関連図を記載します。

```plantuml
@startuml
' 認証系エンティティ（Phase 1）
entity "users" as users {
  * id : UUID <<PK>>
  --
  * google_id : VARCHAR(255) <<UNIQUE>>
  * email : VARCHAR(255) <<UNIQUE>>
  * name : VARCHAR(100)
  * role : VARCHAR(20) <<DEFAULT 'GUEST'>>
  * trial_api_call_count : INT <<DEFAULT 0>>
  * created_at : TIMESTAMP <<DEFAULT CURRENT_TIMESTAMP>>
  last_login_at : TIMESTAMP
}

note right of users
  role: GUEST（無料体験）, USER（有料会員）, ADMIN（管理者）
  trial_api_call_count: AI呼び出し回数（合計12回まで）
  ※企画作成（長尺）1機能実行 = AI呼び出し4回分
  新規登録時はGUEST、決済完了でUSERに昇格
  refresh_tokens, user_sessionsはPhase 2で追加予定
end note

' 退会済みGoogle IDハッシュ管理系エンティティ（無料枠再利用防止）
entity "withdrawn_google_accounts" as withdrawn_google_accounts {
  * id : UUID <<PK>>
  --
  * google_id_hash : VARCHAR(64) <<UNIQUE>>
  * withdrawn_at : TIMESTAMP <<DEFAULT CURRENT_TIMESTAMP>>
}

note right of withdrawn_google_accounts
  退会済みGoogle IDをSHA-256でハッシュ化して記録
  無料枠（AI呼び出し12回）の再利用を防止
  GDPR準拠: 個人情報を直接保存せずハッシュのみ記録
end note

' チャンネル管理系エンティティ（統合済み）

entity "channels" as channels {
  * id : UUID <<PK>>
  --
  * user_id : UUID <<FK>>
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

entity "channel_inputs" as channel_inputs {
  * id : UUID <<PK>>
  --
  * channel_id : UUID <<FK,UNIQUE>>
  channel_setup_id : UUID <<FK>>
  * channel_purpose : TEXT
  products : VARCHAR(500)
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

entity "channel_concept_settings" as channel_concept_settings {
  * id : UUID <<PK>>
  --
  * user_id : UUID <<FK>>
  * youtube_purpose : TEXT
  * service_details : TEXT
  service_analysis : TEXT
  * channel_type : VARCHAR(20)
  hearing_analysis_theme : TEXT
  hearing_analysis_target_audience : TEXT
  hearing_analysis_service : TEXT
  hearing_analysis_core_message : TEXT
  title : VARCHAR(255)
  description : TEXT
  target_keywords : JSONB
  target_persona_identifier : VARCHAR(50)
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

entity "personas" as personas {
  * id : UUID <<PK>>
  --
  * channel_concept_setting_id : UUID <<FK>>
  * persona_identifier : VARCHAR(50)
  * description : TEXT
  persona_name : VARCHAR(100)
  age : VARCHAR(20)
  gender : VARCHAR(20)
  attribute : VARCHAR(50)
  occupation_detail : VARCHAR(100)
  challenges : TEXT
  search_keywords : VARCHAR(1000)
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

entity "common_goals" as common_goals {
  * id : UUID <<PK>>
  --
  * channel_concept_setting_id : UUID <<FK>>
  * title : VARCHAR(255)
  description : TEXT
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

entity "keywords" as keywords {
  * id : UUID <<PK>>
  --
  * channel_id : UUID <<FK>>
  * keyword : VARCHAR(255)
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

entity "selected_channel_names" as selected_channel_names {
  * id : UUID <<PK>>
  --
  * channel_id : UUID <<FK,UNIQUE>>
  * channel_name : VARCHAR(255)
  description : TEXT
  * selected_at : TIMESTAMP
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

' YouTube連携系エンティティ
entity "youtube_channels" as youtube_channels {
  * id : UUID <<PK>>
  --
  * channel_concept_setting_id : UUID <<FK,UNIQUE>>
  * youtube_channel_id : VARCHAR(100)
  channel_title : VARCHAR(255)
  channel_description : TEXT
  thumbnail_url : VARCHAR(500)
  subscriber_count : BIGINT
  video_count : INTEGER
  view_count : BIGINT
  * connected_at : TIMESTAMP
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

note right of youtube_channels
  チャンネルコンセプトとYouTubeチャンネルの1:1紐付け
  youtube_channel_id: UCxxxxxxxxx形式のYouTubeチャンネルID
  連携時の統計情報をスナップショットとして保存
  oauth2_tokensテーブルでアクセストークンを管理
end note

' リレーション定義
' Phase 1: refresh_tokens, user_sessionsとのリレーションなし
users ||--o{ channel_concept_settings : "creates initial setup"
users ||--o{ channels : "has"

channels ||--|| channel_inputs : "has"
channels ||--o{ keywords : "has"
channels ||--|| selected_channel_names : "has"

channel_concept_settings ||--o{ personas : "has"
channel_concept_settings ||--o{ common_goals : "has"
channel_concept_settings ||--o| youtube_channels : "connects to"

' 企画作成機能エンティティ（段階的保存対応）
entity "content_plans" as content_plans {
  * id : UUID <<PK>>
  --
  * user_id : UUID <<FK>>
  * channel_id : UUID <<FK>>
  * content_type : VARCHAR(20)
  selected_keyword : VARCHAR(255)
  script_content : TEXT
  metadata : JSONB
  status : VARCHAR(50)
  status_changed_at : TIMESTAMP
  published_at : TIMESTAMP
  youtube_video_id : VARCHAR(100)
  youtube_video_url : VARCHAR(500)
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
  discarded_at : TIMESTAMP
}

entity "content_plan_personas" as content_plan_personas {
  * id : UUID <<PK>>
  --
  * content_plan_id : UUID <<FK>>
  * persona_name : VARCHAR(100)
  * age : VARCHAR(50)
  * gender : VARCHAR(20)
  * occupation : VARCHAR(200)
  * features : TEXT
  * interests : TEXT
  * challenges : TEXT
  * difference_from_channel : TEXT
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

entity "content_plan_selected_titles" as content_plan_selected_titles {
  * id : UUID <<PK>>
  --
  * content_plan_id : UUID <<FK>>
  * title : VARCHAR(100)
  * evaluation_score : DECIMAL(3,1)
  * title_impact : INTEGER
  * persona_match : INTEGER
  * trendiness : INTEGER
  * strategy_type : VARCHAR(20)
  * is_recommended : BOOLEAN
  * strengths : TEXT
  * weaknesses : TEXT
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

entity "content_planning_sessions" as content_planning_sessions {
  * id : UUID <<PK>>
  --
  project_id : UUID <<FK>>
  * user_id : UUID <<FK>>
  * channel_id : UUID <<FK>>
  * content_type : VARCHAR(20)
  * session_data : JSONB
  * is_edit_mode : BOOLEAN
  * status : VARCHAR(20)
  * expires_at : TIMESTAMP
  * created_at : TIMESTAMP
  * updated_at : TIMESTAMP
  deleted_at : TIMESTAMP
}

users ||--o{ content_plans : "has"
users ||--o{ content_planning_sessions : "has"
channels ||--o{ content_plans : "has"
channels ||--o{ content_planning_sessions : "has"
content_plans ||--o{ content_plan_personas : "has"
content_plans ||--o| content_plan_selected_titles : "has"
content_planning_sessions }o--|| content_plans : "belongs to"

' 他のエンティティはここに追加予定
' contents, etc.

@enduml
```

## 📋 テーブル一覧

### ユーザー管理系

> **📋 詳細設計**: ユーザー認証関連テーブルの詳細な仕様（DDL、インデックス、制約、クリーンアップ設計等）は [ユーザー認証機能仕様書](../features/authentication/specification.md#7-データベース設計) を参照

#### users テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | ユーザーID |
| google_id | VARCHAR(255) | UNIQUE, NOT NULL | Google アカウントID |
| email | VARCHAR(255) | UNIQUE, NOT NULL | メールアドレス |
| name | VARCHAR(100) | NOT NULL | 表示名 |
| role | VARCHAR(20) | NOT NULL, DEFAULT 'GUEST' | ユーザーロール（GUEST/USER/ADMIN） |
| trial_api_call_count | INT | NOT NULL, DEFAULT 0 | AI呼び出し回数（合計12回まで。企画作成1回=4回） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| last_login_at | TIMESTAMP | - | 最終ログイン日時 |


### OAuth2トークン管理系

#### oauth2_tokens テーブル

OAuth2認証トークンをチャンネルコンセプト単位で管理するテーブル。

| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | トークンID |
| user_id | UUID | FK, NOT NULL | ユーザーID（users.id参照） |
| provider | VARCHAR(50) | NOT NULL | プロバイダー名（google, youtube等） |
| channel_concept_setting_id | UUID | FK | チャンネルコンセプト設定ID（channel_concept_settings.id参照）<br>NULL: Google One Tap認証（ユーザー単位）<br>NOT NULL: YouTube OAuth認証（チャンネル単位） |
| refresh_token | TEXT | NOT NULL | リフレッシュトークン（暗号化保存） |
| scope | VARCHAR(500) | | OAuth2スコープ |
| token_type | VARCHAR(20) | NOT NULL, DEFAULT 'Bearer' | トークンタイプ |
| expires_at | TIMESTAMP | NOT NULL | 有効期限 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | | 削除日時（論理削除） |

**インデックス**:
- `uk_oauth2_tokens_user_provider_channel_concept`: UNIQUE NULLS NOT DISTINCT (user_id, provider, channel_concept_setting_id)
  - PostgreSQLの`NULLS NOT DISTINCT`制約により、NULLを含む組み合わせも一意性を保証
  - Google One Tap（channel_concept_setting_id=NULL）とYouTube OAuth（channel_concept_setting_id≠NULL）を同一テーブルで管理
- `idx_oauth2_tokens_user_id`: (user_id)
- `idx_oauth2_tokens_channel_concept_setting_id`: (channel_concept_setting_id)
- `idx_oauth2_tokens_expires_at`: (expires_at)
- `idx_oauth2_tokens_deleted_at`: (deleted_at)

**外部キー制約**:
- `fk_oauth2_tokens_user_id`: user_id → users(id) ON DELETE CASCADE
- `fk_oauth2_tokens_channel_concept_setting_id`: channel_concept_setting_id → channel_concept_settings(id) ON DELETE CASCADE

**セキュリティ設計**:
- アクセストークンはメモリキャッシュで管理（DBには保存しない）
- リフレッシュトークンのみDBに暗号化して保存
- 有効期限切れトークンは自動クリーンアップ対象

### ダッシュボード管理系

> **📋 詳細設計**: ダッシュボード関連テーブルの詳細な仕様（DDL、インデックス、制約等）は [ダッシュボード機能仕様書](../features/dashboard/specification.md#7-テーブル設計) を参照

> **📋 注記**: ダッシュボード機能はデータベースキャッシュを使用せず、Spring Cache（Caffeine）によるインメモリキャッシュを実装しています。
> 詳細は [ダッシュボード機能仕様書](../features/dashboard/specification.md#9-キャッシュ機構) を参照してください。

**使用テーブル**:
- 既存の`users`テーブル: ユーザー認証情報
- 既存の`oauth2_tokens`テーブル: OAuth2認証トークン（詳細は[OAuth2トークン管理系](#oauth2トークン管理系)参照）

**キャッシュ方式**:
- Spring Cache（Caffeine）によるインメモリキャッシュ
- DBテーブルは使用しない

### チャンネル管理系

#### ~~channel_setups テーブル~~ **[削除済み - channel_concept_settingsに統合]**

**注意**: このテーブルは`channel_concept_settings`テーブルに統合されました。

#### channel_concept_settings テーブル **[統合済み]**
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | 主キー |
| user_id | UUID | FK, NOT NULL | ユーザーID（直接参照） |
| youtube_purpose | TEXT | NOT NULL | YouTubeでやりたいこと（初期設定、1000文字以内） |
| service_details | TEXT | NOT NULL | サービス詳細（初期設定、2000文字以内） |
| channel_type | VARCHAR(20) | NOT NULL CHECK(channel_type IN ('new', 'existing')) | チャンネルタイプ（初期設定、"new": 新規チャンネル、"existing": 既存チャンネル） |
| channel_name | VARCHAR(255) | - | チャンネル名（CONCEPT-005で設定、NULL可） |
| hearing_analysis_theme | TEXT | - | ヒアリング分析 - テーマ・ジャンル（AI生成、NULL可） |
| hearing_analysis_target_audience | TEXT | - | ヒアリング分析 - 想定ターゲット（AI生成、NULL可） |
| hearing_analysis_service | TEXT | - | ヒアリング分析 - 商材・サービス（AI生成、NULL可） |
| hearing_analysis_core_message | TEXT | - | ヒアリング分析 - やりたいことの要約（AI生成、NULL可） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除用） |

**運用上の制約**:
- ユーザーが保有する最後の1つのチャンネルは削除できない
- 削除時はアプリケーション層でチャンネル数をカウントし、1件以下の場合はエラーとする（`CANNOT_DELETE_LAST_CHANNEL`）

#### channels テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | チャンネル内部ID |
| user_id | UUID | FK, NOT NULL | ユーザーID |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除用） |

#### channel_inputs テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | 主キー |
| channel_id | UUID | FK, UNIQUE | チャンネルID（1対1関係） |
| channel_setup_id | UUID | FK | チャンネル初期設定ID |
| channel_purpose | TEXT | NOT NULL | チャンネル運用の目的（1000文字以内） |
| products | TEXT | - | 商品・サービス（2000文字以内、任意） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除用） |

#### selected_concepts テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | 主キー |
| channel_id | UUID | FK, UNIQUE | チャンネルID（1対1関係） |
| title | VARCHAR(255) | NOT NULL | 選択されたコンセプトタイトル |
| description | TEXT | NOT NULL | 詳細説明 |
| target_keywords | JSONB | NOT NULL | ターゲットキーワード配列 |
| target_persona_identifier | VARCHAR(50) | NOT NULL | 対象ペルソナ識別子（persona_1等） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除用） |

#### personas テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | ペルソナID |
| channel_concept_setting_id | UUID | FK, NOT NULL | チャンネルコンセプト設定ID（channel_concept_settings.id参照） |
| persona_identifier | VARCHAR(50) | NOT NULL | ペルソナ識別子（persona_1, persona_2, persona_3） |
| persona_name | VARCHAR(100) | NOT NULL | ペルソナの具体的な名前（例: "中村 美咲"） |
| age | VARCHAR(20) | NOT NULL | 具体的な年齢（例: "35歳"） |
| gender | VARCHAR(20) | - | 性別（例: "男性"、"女性"） |
| attribute | VARCHAR(50) | NOT NULL | 職業・属性（例: "会社員"、"主婦"、"大学生"） |
| occupation_detail | VARCHAR(100) | NOT NULL | 職業の詳細情報（例: "営業職"、"パート勤務（事務）"、"経済学部"） |
| challenges | TEXT | NOT NULL | ペルソナの悩みや特徴の詳細 |
| search_keywords | VARCHAR(1000) | NOT NULL | 検索キーワードのリスト（カンマ区切り） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除用） |

#### keywords テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | 主キー |
| channel_concept_setting_id | UUID | FK | チャンネルコンセプト設定ID |
| keyword | VARCHAR(255) | NOT NULL | キーワード文字列 |
| search_volume | INTEGER | - | 月間検索ボリューム（NULL可） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除用） |

#### selected_channel_names テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | 主キー |
| channel_id | UUID | FK, UNIQUE | チャンネルID（1対1関係） |
| channel_name | VARCHAR(255) | NOT NULL | 選択されたチャンネル名 |
| description | TEXT | - | チャンネル説明 |
| selected_at | TIMESTAMP | NOT NULL | ユーザー選択日時 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除用） |

#### channel_concepts テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | コンセプトID |
| channel_concept_setting_id | UUID | FK, NOT NULL | チャンネルコンセプト設定ID（channel_concept_settings.id参照） |
| title | VARCHAR(200) | NOT NULL | コンセプトタイトル |
| description | VARCHAR(500) | NOT NULL | コンセプトの簡潔な説明 |
| detailed_description | TEXT | - | コンセプトの詳細説明 |
| target_match_rate | INTEGER | NOT NULL | ターゲット適合率（0-100%） |
| differentiation_point | VARCHAR(500) | - | 差別化ポイント |
| strength | VARCHAR(500) | - | 最大の強み |
| weakness | VARCHAR(500) | - | 最大の弱み |
| difficulty_level | INTEGER | - | 実現難易度（1-5） |
| competitive_advantage | VARCHAR(500) | - | 競合優位性 |
| search_keywords | VARCHAR(1000) | NOT NULL | このコンセプトに関連する検索キーワード（カンマ区切り） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除） |

#### common_goals テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | 共通ゴールID |
| channel_concept_setting_id | UUID | FK, NOT NULL | チャンネルコンセプト設定ID（channel_concept_settings.id参照） |
| title | VARCHAR(255) | NOT NULL | ゴールのタイトル |
| description | TEXT | - | ゴールの詳細説明 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除） |

### YouTube連携系

#### youtube_channels テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | プライマリキー |
| channel_concept_setting_id | UUID | FK, UNIQUE, NOT NULL | チャンネルコンセプト設定ID（1:1関係） |
| youtube_channel_id | VARCHAR(100) | NOT NULL | YouTubeチャンネルID（UCxxxxxxxxx形式） |
| channel_title | VARCHAR(255) | - | YouTubeチャンネル名 |
| channel_description | TEXT | - | チャンネル説明 |
| thumbnail_url | VARCHAR(500) | - | チャンネルサムネイルURL |
| subscriber_count | BIGINT | - | 登録者数（連携時のスナップショット） |
| video_count | INTEGER | - | 動画数（連携時のスナップショット） |
| view_count | BIGINT | - | 総視聴回数（連携時のスナップショット） |
| connected_at | TIMESTAMP | NOT NULL | YouTube連携日時 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除） |

**インデックス**:
- `idx_youtube_channels_channel_concept_setting_id` (channel_concept_setting_id)
- `idx_youtube_channels_youtube_channel_id` (youtube_channel_id)
- `idx_youtube_channels_deleted_at` (deleted_at)

**外部キー制約**:
- `fk_youtube_channels_channel_concept_setting`: channel_concept_setting_id → channel_concept_settings(id) ON DELETE CASCADE

**関連テーブル**:
- YouTube API認証トークンは`oauth2_tokens`テーブルで管理（channel_concept_setting_idカラムで紐付け）

### コンテンツ管理系

#### content_plans テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | 企画ID |
| user_id | UUID | FK, NOT NULL | ユーザーID（users.id参照） |
| channel_concept_setting_id | UUID | FK, NOT NULL | チャンネルコンセプト設定ID（channel_concept_settings.id参照） |
| content_type | VARCHAR(20) | NOT NULL, DEFAULT 'long_form' | コンテンツタイプ（long_form/short_form） |
| selected_keyword | VARCHAR(255) | - | 選択されたキーワード（段階的保存対応：NULL許可） |
| keyword_search_volume | INTEGER | - | キーワードの月間検索ボリューム（NULL許可：既存レコードおよびボリューム未取得時） |
| script_content | TEXT | - | 生成された台本内容（段階的保存対応：NULL許可） |
| script_type | VARCHAR(50) | - | 台本の型（解説直視型/ロードマップ型/共感直視型/PASTORフォーミュラ型/掛け合い型、段階的保存対応：NULL許可） |
| status | VARCHAR(50) | DEFAULT 'planning' | 企画ステータス（planning/keyword_selected/persona_generated/title_selected/planning_completed/shooting_completed/posting_completed/discarded） |
| status_changed_at | TIMESTAMP | - | ステータス変更日時 |
| published_at | TIMESTAMP | - | YouTube投稿日時 |
| youtube_video_id | VARCHAR(100) | - | YouTube動画ID |
| youtube_video_url | VARCHAR(500) | - | YouTube動画URL |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除） |
| discarded_at | TIMESTAMP | - | ゴミ箱移動日時（NULL=通常、NOT NULL=ゴミ箱。30日以内であれば復元可能） |

#### content_plan_personas テーブル

企画作成時に選択された3人のペルソナ情報を保存する正規化テーブル。
旧: persona_data_json（JSON形式）から移行。

| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | ペルソナID |
| content_plan_id | UUID | FK, NOT NULL | 企画ID（content_plans.id参照） |
| persona_name | VARCHAR(100) | NOT NULL | ペルソナ名（例: "田中太郎"） |
| age | VARCHAR(50) | NOT NULL | 年齢（例: "35歳"） |
| gender | VARCHAR(20) | NOT NULL | 性別（例: "男性"） |
| occupation | VARCHAR(200) | NOT NULL | 職業（例: "会社員（マーケティング担当）"） |
| features | TEXT | NOT NULL | 特徴 |
| interests | TEXT | NOT NULL | 興味・関心 |
| challenges | TEXT | NOT NULL | 課題 |
| difference_from_channel | TEXT | NOT NULL | チャンネルペルソナとの差異 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 論理削除日時 |

**外部キー制約**:
- `content_plan_id` → `content_plans(id)` ON DELETE CASCADE

**インデックス**:
- `idx_content_plan_personas_content_plan_id` (content_plan_id)
- `idx_content_plan_personas_deleted_at` (deleted_at) WHERE deleted_at IS NULL

**備考**:
- 1企画につき最大3人のペルソナを保存
- V029マイグレーションで作成
- 旧persona_data_json（JSON形式）から正規化テーブルに移行
- BaseEntity継承（id, created_at, updated_at, deleted_at）

#### content_plan_selected_titles テーブル

タイトルデータを正規化テーブルで管理。旧: selected_title（JSON形式）から移行。

| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | タイトルID |
| content_plan_id | UUID | FK, NOT NULL, UNIQUE | コンテンツ企画ID（content_plans.id参照） |
| title | VARCHAR(100) | NOT NULL | 選択されたタイトル文字列 |
| evaluation_score | DECIMAL(3,1) | - | 総合評価スコア（0.0〜10.0） |
| title_impact | INTEGER | CHECK (0-100) | タイトルインパクト（0〜100） |
| persona_match | INTEGER | CHECK (0-100) | ペルソナ適合度（0〜100） |
| trendiness | INTEGER | CHECK (0-100) | トレンド性（0〜100） |
| strategy_type | VARCHAR(20) | CHECK | 戦略タイプ（CLICK_OPTIMIZED / SEARCH_OPTIMIZED / BRAND_SAFE） |
| is_recommended | BOOLEAN | NOT NULL DEFAULT FALSE | AI推奨フラグ |
| strengths | TEXT | - | タイトルの強み（改行区切り） |
| weaknesses | TEXT | - | タイトルの弱み（改行区切り） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除） |

**外部キー制約**:
- `content_plan_id` → `content_plans(id)` ON DELETE CASCADE

**インデックス**:
- `idx_content_plan_selected_titles_content_plan_id` (content_plan_id)
- `idx_content_plan_selected_titles_deleted_at` (deleted_at)
- `idx_content_plan_selected_titles_unique_active` UNIQUE (content_plan_id) WHERE deleted_at IS NULL

**備考**:
- 1企画につき1つのタイトル情報を保存
- V039マイグレーションで作成
- 旧selected_title（JSON形式）から正規化テーブルに移行
- タイトル候補（title_candidates_json）は保存せず、再選択時にAPI再呼び出し
- BaseEntityパターンに準拠（id, created_at, updated_at, deleted_at）

#### content_planning_sessions テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | UUID | PK | セッションID |
| project_id | UUID | FK | 企画ID（編集時は最初から設定、新規作成時は完了後に設定） |
| user_id | UUID | FK, NOT NULL | ユーザーID（users.id参照） |
| channel_id | UUID | FK, NOT NULL | チャンネルID（channels.id参照） |
| content_type | VARCHAR(20) | NOT NULL, DEFAULT 'long_form' | コンテンツタイプ（long_form/short_form） |
| session_data | JSONB | NOT NULL | 作業中のデータ |
| is_edit_mode | BOOLEAN | NOT NULL, DEFAULT false | 編集モードフラグ |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'in_progress' | ステータス（in_progress/completed/expired） |
| expires_at | TIMESTAMP | NOT NULL | セッション有効期限（24時間） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |
| deleted_at | TIMESTAMP | - | 削除日時（論理削除） |

#### contents テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| | | | |

#### content_scripts テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| | | | |

#### folders テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| | | | |

### 決済管理系

#### subscriptions テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| | | | |

#### payments テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| | | | |

### システム管理系

#### withdrawn_google_accounts テーブル

退会済みGoogle IDハッシュを記録し、無料枠の再利用を防止するためのテーブル。

| カラム名 | データ型 | 制約 | 説明 |
|--------|---------|------|------|
| id | UUID | PK, DEFAULT gen_random_uuid() | 退会記録ID |
| google_id_hash | VARCHAR(64) | UNIQUE, NOT NULL | Google IDのSHA-256ハッシュ |
| withdrawn_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 退会日時 |

**インデックス**:
```sql
CREATE INDEX idx_withdrawn_google_id_hash ON withdrawn_google_accounts(google_id_hash);
```

**設計の根拠**:
- **Google IDをハッシュ化**: 個人情報を保護（GDPR準拠）
- **物理削除ではなく記録**: 無料枠再利用防止のため履歴を保持
- **最小限のカラム**: 統計データは不要（必要に応じて将来追加可能）
- **関連機能**: [ユーザー設定機能仕様書](../features/user-settings/specification.md) SETTINGS-002A参照

#### notifications テーブル
| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| | | | |

#### contacts テーブル
> **📋 注記**: お問い合わせ機能はメール送信のみでデータベース保存は行いません。
> 詳細は[お問い合わせ機能仕様書](../features/contact/specification.md)を参照してください。

| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| - | - | - | 使用しません |

## 🗂️ テーブル定義（DDL）

### ユーザー管理系

```sql
-- users テーブル（Phase 1）
CREATE TABLE users (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    google_id               VARCHAR(255) NOT NULL UNIQUE,
    email                   VARCHAR(255) NOT NULL UNIQUE,
    name                    VARCHAR(100) NOT NULL,
    role                    VARCHAR(20) NOT NULL DEFAULT 'GUEST',
    trial_api_call_count    INT NOT NULL DEFAULT 0,
    created_at              TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    last_login_at           TIMESTAMP
);

-- インデックス（PostgreSQL形式）
CREATE INDEX idx_users_google_id ON users(google_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_trial_api_call_count ON users(trial_api_call_count);
CREATE INDEX idx_users_last_login_at ON users(last_login_at);

-- カラムコメント
COMMENT ON COLUMN users.role IS 'ユーザーロール: GUEST（無料体験）, USER（有料会員）, ADMIN（管理者）';
COMMENT ON COLUMN users.trial_api_call_count IS 'AI呼び出し回数（合計12回まで。企画作成1回=4回カウント）';
```

### OAuth2トークン管理系

```sql
-- oauth2_tokens テーブル
CREATE TABLE oauth2_tokens (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id                     UUID NOT NULL,
    provider                    VARCHAR(50) NOT NULL,
    channel_concept_setting_id  UUID,
    refresh_token               TEXT NOT NULL,
    scope                       VARCHAR(500),
    token_type                  VARCHAR(20) NOT NULL DEFAULT 'Bearer',
    expires_at                  TIMESTAMP NOT NULL,
    created_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at                  TIMESTAMP,

    -- 外部キー制約
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (channel_concept_setting_id)
        REFERENCES channel_concept_settings(id) ON DELETE CASCADE
);

-- UNIQUE制約（PostgreSQL 15+ の NULLS NOT DISTINCT 対応）
CREATE UNIQUE INDEX uk_oauth2_tokens_user_provider_channel_concept
    ON oauth2_tokens(user_id, provider, channel_concept_setting_id)
    NULLS NOT DISTINCT
    WHERE deleted_at IS NULL;

-- インデックス
CREATE INDEX idx_oauth2_tokens_user_id ON oauth2_tokens(user_id);
CREATE INDEX idx_oauth2_tokens_channel_concept_setting_id
    ON oauth2_tokens(channel_concept_setting_id);
CREATE INDEX idx_oauth2_tokens_expires_at ON oauth2_tokens(expires_at);
CREATE INDEX idx_oauth2_tokens_deleted_at ON oauth2_tokens(deleted_at);

-- カラムコメント
COMMENT ON COLUMN oauth2_tokens.channel_concept_setting_id IS
    'チャンネルコンセプト設定ID。NULL: Google One Tap認証（ユーザー単位）、NOT NULL: YouTube OAuth認証（チャンネル単位）';
COMMENT ON COLUMN oauth2_tokens.refresh_token IS
    'リフレッシュトークン（暗号化保存）。アクセストークンはメモリキャッシュで管理';

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_oauth2_tokens_updated_at
BEFORE UPDATE ON oauth2_tokens
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### ダッシュボード管理系

> **📋 注記**: ダッシュボード機能はデータベースキャッシュテーブルを使用していません。
> すべてのキャッシュはSpring Cache（Caffeine）によるインメモリで管理されます。
>
> **使用するテーブル**:
> - `users` テーブル: ユーザー認証情報
> - `oauth2_tokens` テーブル（別途定義）: YouTube API認証トークン
>
> **キャッシュ実装**:
> - 実装場所: `backend/src/main/java/product/config/CacheConfig.java`
> - TTL: 1日（24時間）
> - 最大エントリ数: 2000
> - プロバイダー: Caffeine

### チャンネル管理系

```sql
-- channel_concept_settings テーブル [統合済み]
CREATE TABLE channel_concept_settings (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL,
    -- 初期設定フィールド
    youtube_purpose TEXT NOT NULL CHECK (char_length(youtube_purpose) <= 1000),
    service_details TEXT NOT NULL CHECK (char_length(service_details) <= 2000),
    service_analysis TEXT,
    channel_type VARCHAR(20) NOT NULL CHECK(channel_type IN ('new', 'existing')),
    channel_name VARCHAR(255),
    -- ヒアリング分析結果フィールド（AI生成）
    hearing_analysis_theme TEXT,
    hearing_analysis_target_audience TEXT,
    hearing_analysis_service TEXT,
    hearing_analysis_core_message TEXT,
    -- コンセプト設計フィールド
    title VARCHAR(255),
    description TEXT,
    target_keywords JSONB,
    target_persona_identifier VARCHAR(50),
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at  TIMESTAMP,

    -- 外部キー制約
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- インデックス
CREATE INDEX idx_channel_concept_settings_user_id ON channel_concept_settings(user_id);
CREATE INDEX idx_channel_concept_settings_deleted_at ON channel_concept_settings(deleted_at);

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_channel_concept_settings_updated_at
BEFORE UPDATE ON channel_concept_settings
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- channels テーブル
CREATE TABLE channels (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL,
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at  TIMESTAMP,
    
    -- 外部キー制約
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- インデックス
CREATE INDEX idx_channels_user_id ON channels(user_id);
CREATE INDEX idx_channels_deleted_at ON channels(deleted_at);

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_channels_updated_at 
BEFORE UPDATE ON channels
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- channel_inputs テーブル（ユーザー入力情報）
CREATE TABLE channel_inputs (
    id                       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    channel_id               UUID UNIQUE NOT NULL,
    channel_setup_id         UUID,
    channel_purpose          TEXT NOT NULL CHECK (char_length(channel_purpose) <= 200),
    products                VARCHAR(500) CHECK (char_length(products) <= 150),
    created_at              TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at              TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at              TIMESTAMP,
    
    -- 外部キー制約
    FOREIGN KEY (channel_id) REFERENCES channels(id) ON DELETE CASCADE,
    -- FOREIGN KEY (channel_setup_id) REFERENCES channel_setups(id) ON DELETE SET NULL -- [削除済み: channel_setupsテーブル統合により不要]
);

-- インデックス
CREATE UNIQUE INDEX idx_channel_inputs_channel_id ON channel_inputs(channel_id);
CREATE INDEX idx_channel_inputs_deleted_at ON channel_inputs(deleted_at);

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_channel_inputs_updated_at 
BEFORE UPDATE ON channel_inputs
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- selected_concepts テーブル（選択確定されたコンセプト）
CREATE TABLE selected_concepts (
    id                        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    channel_id                UUID UNIQUE NOT NULL,
    title                     VARCHAR(255) NOT NULL,
    description               TEXT NOT NULL,
    target_keywords           JSONB NOT NULL,
    target_persona_identifier VARCHAR(50) NOT NULL,
    created_at                TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at                TIMESTAMP,
    
    -- 外部キー制約
    FOREIGN KEY (channel_id) REFERENCES channels(id) ON DELETE CASCADE
);

-- インデックス
CREATE UNIQUE INDEX idx_selected_concepts_channel_id ON selected_concepts(channel_id);
CREATE INDEX idx_selected_concepts_deleted_at ON selected_concepts(deleted_at);

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_selected_concepts_updated_at 
BEFORE UPDATE ON selected_concepts
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- personas テーブル（ペルソナ情報）
CREATE TABLE personas (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    channel_concept_setting_id  UUID NOT NULL,
    persona_identifier          VARCHAR(50) NOT NULL,
    persona_name                VARCHAR(100) NOT NULL DEFAULT '',
    age                         VARCHAR(20) NOT NULL DEFAULT '',
    gender                      VARCHAR(20),
    attribute                   VARCHAR(50) NOT NULL DEFAULT '',
    occupation_detail           VARCHAR(100) NOT NULL DEFAULT '',
    challenges                  TEXT NOT NULL DEFAULT '',
    search_keywords             VARCHAR(1000) NOT NULL DEFAULT '',
    created_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at                  TIMESTAMP,

    -- 外部キー制約
    FOREIGN KEY (channel_concept_setting_id) REFERENCES channel_concept_settings(id) ON DELETE CASCADE
);

-- カラムコメント
COMMENT ON COLUMN personas.persona_name IS 'ペルソナの具体的な名前（例: 中村 美咲）';
COMMENT ON COLUMN personas.age IS '具体的な年齢（例: 35歳）';
COMMENT ON COLUMN personas.gender IS '性別（例: 男性、女性、その他）';
COMMENT ON COLUMN personas.attribute IS '職業・属性（例: 会社員、主婦）';
COMMENT ON COLUMN personas.occupation_detail IS '職業の詳細情報（例: 営業職、パート勤務（事務））';
COMMENT ON COLUMN personas.challenges IS 'ペルソナの悩みや特徴の詳細';
COMMENT ON COLUMN personas.search_keywords IS '検索キーワードのリスト（カンマ区切り）';

-- インデックス
CREATE INDEX idx_personas_channel_concept_setting_id ON personas(channel_concept_setting_id);
CREATE INDEX idx_personas_persona_identifier ON personas(persona_identifier);
CREATE INDEX idx_personas_persona_name ON personas(persona_name);
CREATE INDEX idx_personas_gender ON personas(gender);
CREATE INDEX idx_personas_occupation_detail ON personas(occupation_detail);
CREATE INDEX idx_personas_deleted_at ON personas(deleted_at);

-- 複合インデックス（チャンネルコンセプト設定IDとペルソナ識別子）
CREATE UNIQUE INDEX idx_personas_channel_concept_persona ON personas(channel_concept_setting_id, persona_identifier) WHERE deleted_at IS NULL;

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_personas_updated_at 
BEFORE UPDATE ON personas
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- keywords テーブル（キーワード管理）
CREATE TABLE keywords (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    channel_concept_setting_id  UUID NOT NULL,
    keyword                     VARCHAR(255) NOT NULL,
    search_volume               INTEGER,
    created_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at                  TIMESTAMP,

    -- 外部キー制約
    FOREIGN KEY (channel_concept_setting_id) REFERENCES channel_concept_settings(id) ON DELETE CASCADE
);

-- インデックス
CREATE INDEX idx_keywords_channel_concept_setting_id ON keywords(channel_concept_setting_id);
CREATE INDEX idx_keywords_keyword ON keywords(keyword);
CREATE INDEX idx_keywords_deleted_at ON keywords(deleted_at);

-- 複合インデックス（重複キーワード防止用）
CREATE INDEX idx_keywords_channel_concept_keyword ON keywords(channel_concept_setting_id, keyword) WHERE deleted_at IS NULL;

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_keywords_updated_at
BEFORE UPDATE ON keywords
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- カラムコメント
COMMENT ON COLUMN keywords.id IS 'キーワードID（UUID）';
COMMENT ON COLUMN keywords.channel_concept_setting_id IS 'チャンネルコンセプト設定ID（channel_concept_settingsテーブルの外部キー）';
COMMENT ON COLUMN keywords.keyword IS 'キーワード文字列';
COMMENT ON COLUMN keywords.search_volume IS '検索ボリューム（月間検索数）';

-- selected_channel_names テーブル（選択されたチャンネル名）
CREATE TABLE selected_channel_names (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    channel_id    UUID UNIQUE NOT NULL,
    channel_name  VARCHAR(255) NOT NULL,
    description   TEXT,
    selected_at   TIMESTAMP NOT NULL,
    created_at    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at    TIMESTAMP,
    
    -- 外部キー制約
    FOREIGN KEY (channel_id) REFERENCES channels(id) ON DELETE CASCADE
);

-- インデックス
CREATE UNIQUE INDEX idx_selected_channel_names_channel_id ON selected_channel_names(channel_id);
CREATE INDEX idx_selected_channel_names_channel_name ON selected_channel_names(channel_name);
CREATE INDEX idx_selected_channel_names_deleted_at ON selected_channel_names(deleted_at);

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_selected_channel_names_updated_at
BEFORE UPDATE ON selected_channel_names
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- common_goals テーブル（共通ゴール）
CREATE TABLE common_goals (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    channel_concept_setting_id  UUID NOT NULL,
    title                       VARCHAR(255) NOT NULL,
    description                 TEXT,
    created_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at                  TIMESTAMP,

    -- 外部キー制約
    FOREIGN KEY (channel_concept_setting_id) REFERENCES channel_concept_settings(id) ON DELETE CASCADE
);

-- カラムコメント
COMMENT ON COLUMN common_goals.title IS 'ゴールのタイトル';
COMMENT ON COLUMN common_goals.description IS 'ゴールの詳細説明';

-- インデックス
CREATE INDEX idx_common_goals_channel_concept_setting_id ON common_goals(channel_concept_setting_id);
CREATE INDEX idx_common_goals_deleted_at ON common_goals(deleted_at);

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_common_goals_updated_at
BEFORE UPDATE ON common_goals
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### コンテンツ管理系

```sql
-- content_plans テーブル（段階的保存対応の企画データベース保存）
CREATE TABLE content_plans (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id                     UUID NOT NULL,
    channel_concept_setting_id  UUID NOT NULL,
    content_type                VARCHAR(20) NOT NULL DEFAULT 'long_form' CHECK (content_type IN ('long_form', 'short_form')),
    selected_keyword            VARCHAR(255), -- NULL許可（段階的保存対応）
    keyword_search_volume       INTEGER, -- NULL許可（月間検索ボリューム）
    selected_title              TEXT, -- NULL許可（段階的保存対応、JSON形式で詳細情報を含む）
    script_content              TEXT, -- NULL許可（段階的保存対応）
    script_type                 VARCHAR(50), -- NULL許可（段階的保存対応）
    title_candidates_json       TEXT, -- NULL許可（段階的保存対応）
    status                      VARCHAR(30) NOT NULL DEFAULT 'planning', -- 企画ステータス（planning/keyword_selected/persona_generated/title_selected/planning_completed/shooting_completed/posting_completed/discarded）
    status_changed_at           TIMESTAMP, -- ステータス変更日時
    published_at                TIMESTAMP, -- YouTube投稿日時
    youtube_video_id            VARCHAR(50), -- YouTube動画ID
    youtube_video_url           TEXT, -- YouTube動画URL
    discarded_at                TIMESTAMP, -- ゴミ箱移動日時（NULL=通常、NOT NULL=ゴミ箱。30日以内であれば復元可能）
    created_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at                  TIMESTAMP, -- 論理削除

    -- 外部キー制約
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (channel_concept_setting_id) REFERENCES channel_concept_settings(id) ON DELETE CASCADE
);

-- インデックス
CREATE INDEX idx_content_plans_user_id ON content_plans(user_id);
CREATE INDEX idx_content_plans_channel_concept_setting_id ON content_plans(channel_concept_setting_id);
CREATE INDEX idx_content_plans_created_at ON content_plans(created_at);
CREATE INDEX idx_content_plans_deleted_at ON content_plans(deleted_at);
CREATE INDEX idx_content_plans_discarded_at ON content_plans(discarded_at) WHERE discarded_at IS NOT NULL;

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_content_plans_updated_at
    BEFORE UPDATE ON content_plans
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- content_plan_personas テーブル（企画ペルソナデータ正規化テーブル）
CREATE TABLE content_plan_personas (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_plan_id             UUID NOT NULL,
    persona_name                VARCHAR(100) NOT NULL,
    age                         VARCHAR(50) NOT NULL,
    gender                      VARCHAR(20) NOT NULL,
    occupation                  VARCHAR(200) NOT NULL,
    features                    TEXT NOT NULL,
    interests                   TEXT NOT NULL,
    challenges                  TEXT NOT NULL,
    difference_from_channel     TEXT NOT NULL,
    created_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at                  TIMESTAMP,

    -- 外部キー制約
    CONSTRAINT fk_content_plan_personas_content_plan_id
        FOREIGN KEY (content_plan_id) REFERENCES content_plans(id) ON DELETE CASCADE
);

-- インデックス
CREATE INDEX idx_content_plan_personas_content_plan_id ON content_plan_personas(content_plan_id);
CREATE INDEX idx_content_plan_personas_deleted_at ON content_plan_personas(deleted_at);

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_content_plan_personas_updated_at
    BEFORE UPDATE ON content_plan_personas
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- content_planning_sessions テーブル（作業セッション管理）
CREATE TABLE content_planning_sessions (
    id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id           UUID, -- 編集時は最初から設定、新規作成時は完了後に設定
    user_id              UUID NOT NULL,
    channel_id           UUID NOT NULL,
    content_type         VARCHAR(20) NOT NULL DEFAULT 'long_form',
    session_data         JSONB NOT NULL, -- 作業中のデータ
    is_edit_mode         BOOLEAN NOT NULL DEFAULT FALSE, -- 編集モードフラグ
    status               VARCHAR(20) NOT NULL DEFAULT 'in_progress',
    expires_at           TIMESTAMP NOT NULL DEFAULT (CURRENT_TIMESTAMP + INTERVAL '24 hours'),
    created_at           TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at           TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at           TIMESTAMP, -- 論理削除

    -- 外部キー制約
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (channel_id) REFERENCES channels(id) ON DELETE CASCADE,
    FOREIGN KEY (project_id) REFERENCES content_plans(id) ON DELETE SET NULL,

    -- 制約
    CHECK (status IN ('in_progress', 'completed', 'expired'))
);

-- インデックス
CREATE INDEX idx_planning_sessions_user_id ON content_planning_sessions(user_id);
CREATE INDEX idx_planning_sessions_channel_id ON content_planning_sessions(channel_id);
CREATE INDEX idx_planning_sessions_project_id ON content_planning_sessions(project_id);
CREATE INDEX idx_planning_sessions_status ON content_planning_sessions(status);
CREATE INDEX idx_planning_sessions_expires_at ON content_planning_sessions(expires_at);
CREATE INDEX idx_planning_sessions_deleted_at ON content_planning_sessions(deleted_at);

-- 更新日時の自動更新トリガー
CREATE TRIGGER update_content_planning_sessions_updated_at 
    BEFORE UPDATE ON content_planning_sessions 
    FOR EACH ROW 
    EXECUTE FUNCTION update_updated_at_column();

-- contents テーブル
CREATE TABLE contents (
    -- ここにDDLを記載
);

-- content_scripts テーブル
CREATE TABLE content_scripts (
    -- ここにDDLを記載
);

-- folders テーブル
CREATE TABLE folders (
    -- ここにDDLを記載
);
```

### 決済管理系

```sql
-- subscriptions テーブル
CREATE TABLE subscriptions (
    -- ここにDDLを記載
);

-- payments テーブル
CREATE TABLE payments (
    -- ここにDDLを記載
);
```

### システム管理系

```sql
-- withdrawn_google_accounts テーブル（無料枠再利用防止）
CREATE TABLE withdrawn_google_accounts (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    google_id_hash    VARCHAR(64) NOT NULL UNIQUE,
    withdrawn_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- インデックス
CREATE INDEX idx_withdrawn_google_id_hash ON withdrawn_google_accounts(google_id_hash);

-- カラムコメント
COMMENT ON TABLE withdrawn_google_accounts IS '退会済みGoogle IDハッシュを記録し、無料枠再利用を防止';
COMMENT ON COLUMN withdrawn_google_accounts.google_id_hash IS 'Google IDのSHA-256ハッシュ（64文字の16進数文字列）';
COMMENT ON COLUMN withdrawn_google_accounts.withdrawn_at IS '退会日時';

-- notifications テーブル
CREATE TABLE notifications (
    -- ここにDDLを記載
);

-- contacts テーブル
CREATE TABLE contacts (
    -- ここにDDLを記載
);
```

## 📑 インデックス設計

### パフォーマンス最適化のためのインデックス

#### 頻繁に検索される項目
```sql
-- ユーザー検索用（emailはUNIQUE制約で自動インデックス作成済み）

-- チャンネル検索用
CREATE INDEX idx_channels_user_id ON channels(user_id);
CREATE INDEX idx_channels_youtube_channel_id ON channels(youtube_channel_id);

-- コンテンツ検索用
CREATE INDEX idx_contents_channel_id ON contents(channel_id);
CREATE INDEX idx_contents_status ON contents(status);
CREATE INDEX idx_contents_created_at ON contents(created_at DESC);

-- その他のインデックスをここに記載
```

#### 複合インデックス
```sql
-- 複数カラムでの検索最適化
CREATE INDEX idx_contents_channel_status ON contents(channel_id, status);
CREATE INDEX idx_payments_user_status ON payments(user_id, status);

-- その他の複合インデックスをここに記載
```

## 🔄 データ整合性

### 外部キー制約
```sql
-- ユーザー関連
ALTER TABLE channels ADD CONSTRAINT fk_channels_user
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;

-- チャンネルコンセプト設定関連
ALTER TABLE content_plans ADD CONSTRAINT fk_content_plans_user
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;

ALTER TABLE content_plans ADD CONSTRAINT fk_content_plans_channel_concept_setting
    FOREIGN KEY (channel_concept_setting_id) REFERENCES channel_concept_settings(id) ON DELETE CASCADE;

-- チャンネル関連
ALTER TABLE contents ADD CONSTRAINT fk_contents_channel
    FOREIGN KEY (channel_id) REFERENCES channels(id) ON DELETE CASCADE;

-- その他の外部キー制約をここに記載
```

### ユニーク制約
```sql
-- ユーザー認証関連のユニーク制約
ALTER TABLE users ADD CONSTRAINT uk_users_email UNIQUE (email);

-- その他のユニーク制約をここに記載
```

## 📊 データ型の選定基準

### 文字列型
- **VARCHAR(n)**: 可変長文字列（最大長が明確な場合）
- **TEXT**: 長文テキスト（説明、台本など）

### 数値型
- **INTEGER**: 一般的な整数
- **BIGINT**: 大きな整数（IDなど）
- **DECIMAL(p,s)**: 金額など精度が必要な数値

### 日時型
- **TIMESTAMP**: 日時情報（UTC）
- **DATE**: 日付のみ

### その他
- **UUID**: 主キー（分散システム対応）
- **JSONB**: 構造化データ（設定値など）
- **BOOLEAN**: 真偽値


## 🧼 データベースクリーンアップ設計

**注記**:
- 認証トークンとセッションはiron-sessionで管理されるため、データベースクリーンアップは不要です。
- ダッシュボードキャッシュはSpring Cache（Caffeine）のインメモリキャッシュで管理されるため、データベースクリーンアップは不要です。

## 🎯 命名規則

### テーブル名
- 複数形を使用（users, channels, contents）
- snake_caseで記述
- 関連テーブルは「親_子」形式（channel_concepts）

### カラム名
- snake_caseで記述
- 外部キーは「テーブル名_id」形式（user_id, channel_id）
- 日時は「動詞_at」形式（created_at, updated_at）
- フラグは「is_」プレフィックス（is_active, is_published）

## 🔗 関連ドキュメント

- [システムアーキテクチャ](./system-architecture.md)
- [機能一覧](./feature-list.md)
- [機能概要](./feature-details.md)
- [開発ガイドライン](../development/development-policy.md)
- [機能仕様書一覧](../features/README.md)
EOF < /dev/null
