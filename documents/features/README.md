# 🎯 機能仕様書

[PROJECT_NAME]の各機能に関する詳細な仕様書を管理するディレクトリです。
機能開発はこれらの仕様書に基づいて実施されます。

## 📂 ディレクトリ構成ルール

### 基本構造
```
features/
├── README.md                             # このファイル
├── channel-concept-design/               # チャンネルコンセプト設計機能
│   └── specification.md
├── content-planning/                     # 企画作成機能
│   └── specification.md
├── folder-management/                    # 企画フォルダ管理機能
│   └── specification.md
├── dashboard/                            # ダッシュボード機能
│   └── specification.md
├── payment/                              # 決済機能
│   └── specification.md
├── authentication/                       # ログイン機能
│   └── specification.md
├── settings/                             # 設定機能
│   └── specification.md
├── contact/                              # お問い合わせ機能
│   └── specification.md
├── notification/                         # お知らせ機能
│   └── specification.md
├── free-trial/                          # 無料体験機能
│   └── specification.md
├── tutorial/                             # チュートリアル機能
│   └── specification.md
└── [機能名]/                              # 各機能ディレクトリ
    └── specification.md
```

### 命名規則
- **ディレクトリ名**: kebab-case使用（例: `channel-concept-design`, `folder-management`）
- **仕様書ファイル名**: 必ず `specification.md` とする
- **関連ドキュメント**: 必要に応じて同ディレクトリ内に配置

## 📝 機能一覧

詳細な機能説明は[機能概要](../architecture/feature-details.md)および[機能一覧](../architecture/feature-list.md)を参照してください。

| 機能名 | ディレクトリ名 | 概要 | フェーズ |
|--------|--------------|------|----------|
| [ログイン機能](../architecture/feature-details.md#1-ログイン機能) | authentication | Google OAuth 2.0による認証・認可 | Phase 1 |
| [ダッシュボード機能](../architecture/feature-details.md#2-ダッシュボード機能) | dashboard | チャンネル分析情報表示と各機能への導線提供 | Phase 1 |
| [チャンネルコンセプト設計](../architecture/feature-details.md#3-チャンネルコンセプト設計機能) | channel-concept-design | AIによるチャンネル戦略策定 | Phase 1 |
| チャンネル名アイディア | channel-name-ideas | チャンネルコンセプトに基づくネーミング案の自動生成 | Phase 1 |
| [企画作成（長尺）](../architecture/feature-details.md#4-企画作成機能長尺) | content-planning-long | 15-20分動画の企画・台本生成 | Phase 1 |
| [企画作成（短尺）](../architecture/feature-details.md#5-企画作成機能短尺) | content-planning-short | ショート動画の企画・台本生成 | Phase 1 |
| [企画フォルダ管理](../architecture/feature-details.md#6-企画フォルダ管理機能) | folder-management | 生成された企画の整理・ステータス管理 | Phase 1 |
| [無料体験機能](../architecture/feature-details.md#7-無料体験機能) | free-trial | 一定回数まで無料で機能利用可能 | Phase 1 |
| [決済機能](../architecture/feature-details.md#8-決済機能) | payment | 月額サブスクリプション課金 | Phase 1 |
| [設定機能](../architecture/feature-details.md#9-設定機能) | settings | YouTubeチャンネル連携・APIキー設定 | Phase 1 |
| [チュートリアル機能](../architecture/feature-details.md#10-チュートリアル機能) | tutorial | 初回利用ガイド・ヘルプ表示 | Phase 1 |
| [お問い合わせ機能](../architecture/feature-details.md#11-お問い合わせ機能) | contact | ユーザーサポート対応 | Phase 2 |
| [お知らせ機能](../architecture/feature-details.md#12-お知らせ機能) | notification | 通知配信（管理機能含む） | Phase 2 |

## 📋 機能仕様書の標準構成

各機能の`specification.md`は以下の構成で作成します：

### 1. 機能概要
- **目的**: 機能の存在理由と提供価値
- **ユーザーストーリー**: As a [role], I want [feature], so that [benefit]
- **スコープ**: 対象範囲と対象外の明確化

### 2. 機能要件
- **必須要件**: MVPに必要な最小限の機能
- **追加要件**: 将来的な拡張機能
- **制約事項**: 技術的/ビジネス的制約（要件として記載）

### 3. API設計
[開発ガイドライン](../development/development-policy.md#4-api設計原則restful)に準拠
- **エンドポイント一覧**: RESTful原則に基づく設計
- **リクエスト/レスポンス**: JSON形式のスキーマ定義
- **認証/認可**: 必要な権限レベル

### 4. データモデル
- **エンティティ定義**: ビジネスオブジェクトの構造
- **リレーション**: エンティティ間の関係性

### 5. 処理フロー
- **シーケンス図**: 処理の流れをPlantUMLで記述
- **状態遷移図**: 必要に応じて追加

### 6. エラーハンドリング設計
[エラーコード一覧](../development/error-codes.md)に準拠
- **エラーコード定義**: 機能固有のエラーコード
- **HTTPステータス**: 適切なステータスコードのマッピング
- **エラーメッセージ**: 日本語での明確なメッセージ

### 7. テーブル設計
[データベース設計原則](../development/development-policy.md#5-データベース設計原則)に準拠
- **DDL**: CREATE TABLE文
- **インデックス**: パフォーマンスを考慮した設計
- **制約**: 外部キー、ユニーク制約など
- **重要**: テーブル定義は[全体設計](../architecture/database-design.md)にも反映する

### 8. ER図
- **PlantUML形式**: バージョン管理可能な形式で記述
- **関連テーブル**: 機能で使用する全テーブルの関係
- **重要**: ER図は[全体設計](../architecture/database-design.md)にも反映する

## 🤖 AI向け仕様書作成ガイド

### 仕様書作成時の手順
1. [機能仕様書テンプレート](../templates/feature-specification-template.md)を参照
2. 対象機能の要件を理解
3. テンプレートの構成に従って仕様書を生成
4. `features/[機能名]/specification.md`として保存

### 注意事項
- AIツール（ClaudeCode、Cursor）が仕様書を作成する際は、テンプレートの構成を厳守する
- 開発ガイドラインとコーディング規約に準拠した内容を生成する
- 新規エラーコードは必ず[エラーコード一覧](../development/error-codes.md)に追記する
- **テーブル定義やER図を作成・変更した場合は、[全体設計のデータベース設計](../architecture/database-design.md)も同時に更新する**

## 📊 データベース設計の更新ルール

### データベース変更時の同期手順

機能仕様書でデータベース設計を行う際は、以下の手順で全体設計との同期を行うこと：

#### 1. 機能仕様書での設計
1. `features/[機能名]/specification.md`の「テーブル設計」セクションでDDLを定義
2. 「ER図」セクションでPlantUML形式のER図を作成
3. 必要なインデックスを設計

#### 2. 全体設計への反映
1. [データベース設計](../architecture/database-design.md)を開く
2. 以下の項目を更新：
   - **テーブル一覧**: 新規テーブルの概要を追加
   - **テーブル定義（DDL）**: CREATE文を追加
   - **全体ER図**: 新規エンティティと関連を追加
   - **インデックス設計**: パフォーマンス用インデックスを追加
   - **外部キー制約**: 他テーブルとの関連を定義

#### 3. 更新時の注意点
- **命名規則の統一**: snake_case、複数形を使用
- **必須カラムの確認**: id, created_at, updated_at, deleted_at
- **外部キー命名**: `テーブル名_id`形式
- **インデックス命名**: `idx_テーブル名_カラム名`形式

#### 4. レビューチェックリスト
- [ ] DDLがPostgreSQL 15の構文に準拠している
- [ ] 外部キー制約が適切に設定されている
- [ ] インデックスが検索性能を考慮して設計されている
- [ ] ER図が全体の関連を正しく表現している
- [ ] 全体設計ドキュメントに漏れなく反映されている

### 📝 アーキテクチャドキュメントの更新ルール

機能の詳細仕様を確定する際は、以下のドキュメントも併せて更新すること：

1. **技術的決定事項が確定した場合**
   - [機能一覧](../architecture/feature-list.md)の「実装上の注意事項」を更新
   - [機能概要](../architecture/feature-details.md)の該当セクションを更新
   
2. **更新が必要な項目例**
   - APIキー管理方式の決定（ユーザー管理 or 自社管理）
   - 決済サービスの選定（DGフィナンシャル or Stripe）
   - Mastra API仕様の確定
   - 無料体験の具体的な制限回数
   - その他の技術的実装方針

3. **更新タイミング**
   - 機能仕様書の作成・更新時
   - 技術的な実装方針が決定した時
   - 外部サービスとの連携仕様が確定した時

## 🔗 関連ドキュメント

- 📘 [開発ガイドライン](../development/development-policy.md)
- 📋 [エラーコード一覧](../development/error-codes.md)
- 📝 [機能仕様書テンプレート](../templates/feature-specification-template.md)
- 🏗️ [システムアーキテクチャ](../architecture/system-architecture.md)