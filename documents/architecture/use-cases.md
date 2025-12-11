# ユースケース

[PROJECT_NAME]の主要なユースケースとユーザーシナリオを定義します。

## ペルソナ定義

### 1. 新規チャンネル開設者（田中さん）
- **属性**: 30代、中小企業のマーケティング担当者
- **目的**: 自社サービスの集客チャンネルを開設
- **課題**: YouTube運用経験なし、企画アイデアが思いつかない
- **期待**: AIがチャンネルの方向性から企画まで提案してくれる

### 2. 既存チャンネル運用者（山田さん）
- **属性**: 40代、人材紹介会社の採用担当者
- **目的**: 既存チャンネルの運用効率化
- **課題**: 毎週の企画作成に時間がかかる、ネタ切れ
- **期待**: 既存チャンネルの方向性を維持しつつ新しい企画を生成

### 3. 運用代行業者（鈴木さん）
- **属性**: 20代後半、YouTube運用代行会社のディレクター
- **目的**: 複数クライアントのチャンネル運用
- **課題**: クライアントごとの企画管理が煩雑
- **期待**: 効率的な企画生成と管理機能

### 4. システム管理者
- **属性**: サービス運営側
- **目的**: サービスの安定運用とユーザーサポート
- **権限**: お知らせ配信、ユーザー管理

## 主要ユースケース図

```plantuml
@startuml
left to right direction
skinparam actorStyle awesome
skinparam backgroundColor #FEFEFE
skinparam usecase {
  BackgroundColor #E3F2FD
  BorderColor #1976D2
}

title [PROJECT_NAME] - ユースケース図

actor "新規チャンネル\n開設者" as NewUser
actor "既存チャンネル\n運用者" as ExistingUser
actor "運用代行業者" as Agency
actor "管理者" as Admin
actor "Mastra AI" as AI
actor "YouTube API" as YouTube
actor "決済サービス" as Payment

rectangle "[PROJECT_NAME]" {
  ' 認証系
  usecase "Googleログイン" as UC_Login
  usecase "ログアウト" as UC_Logout
  
  ' チャンネル設計系
  usecase "チャンネルコンセプト設計" as UC_Concept
  usecase "ペルソナ生成" as UC_Persona
  usecase "キーワード生成" as UC_Keyword
  
  ' 企画作成系
  usecase "長尺動画企画作成" as UC_LongContent
  usecase "短尺動画企画作成" as UC_ShortContent
  usecase "台本生成" as UC_Script
  
  ' 管理系
  usecase "企画フォルダ管理" as UC_Folder
  usecase "ステータス管理" as UC_Status
  
  ' 分析系
  usecase "ダッシュボード表示" as UC_Dashboard
  usecase "YouTube連携設定" as UC_YouTubeConnect
  
  ' 決済系
  usecase "無料体験利用" as UC_FreeTrial
  usecase "プラン契約" as UC_Subscribe
  usecase "決済処理" as UC_Payment
  
  ' 管理者機能
  usecase "お知らせ配信" as UC_Notice
  usecase "ユーザー管理" as UC_UserMgmt
  
  ' サポート系
  usecase "チュートリアル表示" as UC_Tutorial
  usecase "お問い合わせ" as UC_Contact
}

' アクター関連付け
NewUser --> UC_Login
NewUser --> UC_Concept
NewUser --> UC_LongContent
NewUser --> UC_FreeTrial

ExistingUser --> UC_Login
ExistingUser --> UC_YouTubeConnect
ExistingUser --> UC_Dashboard
ExistingUser --> UC_LongContent
ExistingUser --> UC_ShortContent

Agency --> UC_Folder
Agency --> UC_Status
Agency --> UC_Subscribe

Admin --> UC_Notice
Admin --> UC_UserMgmt

' 依存関係
UC_Concept ..> UC_Persona : <<include>>
UC_Concept ..> UC_Keyword : <<include>>
UC_LongContent ..> UC_Script : <<include>>
UC_ShortContent ..> UC_Script : <<include>>
UC_FreeTrial ..> UC_Subscribe : <<extend>>

' 外部連携
UC_Persona --> AI
UC_Keyword --> AI
UC_Script --> AI
UC_YouTubeConnect --> YouTube
UC_Dashboard --> YouTube
UC_Payment --> Payment

@enduml
```

## ユーザーシナリオ

### シナリオ1: 新規チャンネル開設（田中さん）

1. **初回ログイン**
   - Googleアカウントでログイン
   - 「新規チャンネル作成」を選択
   - チュートリアル表示

2. **コンセプト設計**
   - チャンネルの目的を自由記述で入力
   - AIがペルソナとゴールイメージを生成
   - 10個のコンセプト案から選択
   - 30個のキーワード（検索ボリューム付き）を生成

3. **初回企画作成**
   - キーワードから1つ選択
   - AIが競合分析・タイトル案5個生成
   - タイトル選択後、台本生成
   - 企画を保存

### シナリオ2: 既存チャンネル効率化（山田さん）

1. **YouTube連携**
   - 設定画面でYouTube OAuth認証
   - チャンネル情報を自動取得

2. **定期的な企画作成**
   - 週1回ダッシュボードから企画作成
   - AIが新しい切り口の企画を生成

## 関連ドキュメント

- [機能一覧](./feature-list.md)
- [機能概要](./feature-details.md)
- [システムアーキテクチャ](./system-architecture.md)
