# 🎯 機能一覧

[PROJECT_NAME]の全機能一覧と概要、フェーズ分けを定義します。

## 📋 機能一覧表

| No | 機能名 | 概要 | フェーズ | 詳細仕様書 |
|----|--------|------|----------|-----------|
| 1 | ユーザー認証機能 | Google OAuth 2.0による認証・JWTトークン管理・RBAC | Phase 1（実装済） | [仕様書](../features/authentication/specification.md) |
| 2 | ダッシュボード機能 | YouTube Analytics連携、チャンネル分析、企画パイプライン管理 | Phase 1（実装済） | [仕様書](../features/dashboard/specification.md) |
| 3 | YouTube SEO分析機能 | キーワード検索、競合動画分析、AIコメント分析 | Phase 1（実装済） | [仕様書](../features/youtube-seo/specification.md) |
| 4 | チャンネルコンセプト設計機能 | AIによるチャンネルコンセプト・ペルソナ・キーワード生成 | Phase 1（実装済） | [仕様書](../features/channel-concept-design/specification.md) |
| 5 | 企画作成機能（長尺） | 15-20分程度の動画企画・台本をAIで生成 | Phase 1（実装済） | [仕様書](../features/content-planning-long-form/specification.md) |
| 6 | 企画作成機能（短尺） | 60秒以下のショート動画企画・台本をAIで生成 | Phase 1 | - |
| 7 | 企画管理機能 | 生成された企画の整理・ステータス管理 | Phase 1 | [仕様書](../features/project-management/specification.md) |
| 8 | お問い合わせ機能 | ユーザーサポート対応 | Phase 1（実装済） | [仕様書](../features/contact/specification.md) |
| 9 | 認可機能 | ロールベースアクセス制御（GUEST/USER/ADMIN）・無料体験機能（AI呼び出し12回まで）・ADMIN管理API | Phase 1 | [仕様書](../features/authorization/specification.md) |
| 10 | 決済機能 | 月額サブスクリプション課金・請求書発行・GUEST→USER昇格連携 | Phase 2 | - |
| 11 | 設定機能 | YouTubeチャンネル連携・APIキー設定 | Phase 2 | - |
| 12 | チュートリアル機能 | 初回利用ガイド・ヘルプ表示 | Phase 2 | - |
| 13 | お知らせ機能 | アップデート情報等の通知配信（管理機能含む） | Phase 2 | - |
| 14 | 関連流入元分析機能 | YouTube関連動画流入元のCSV分析・コラボマッチング・AI戦略提案 | Phase 1（実装済） | [仕様書](../features/related-inflow-analysis/specification.md) |

## 📊 フェーズ別実装計画

### Phase 1（MVP）
サービスの核となる基本機能群。

- **認証・基盤**: ユーザー認証機能、認可機能（無料体験含む）
- **分析機能**: ダッシュボード機能、YouTube SEO分析機能、関連流入元分析機能
- **コンテンツ作成**: チャンネルコンセプト設計、企画作成（長尺）、企画管理
- **サポート**: お問い合わせ機能

### Phase 2（今後の実装予定）
サービス運用・拡張に必要な機能。

- **コンテンツ作成**: 企画作成機能（短尺）
- **ビジネス**: 決済機能（GUEST→USER昇格連携）
- **UX**: 設定機能、チュートリアル機能
- **運用**: お知らせ機能、監査ログ機能

## 🏗️ 主要な技術スタック

### バックエンド
- **フレームワーク**: Spring Boot 3.4.1
- **認証**: OAuth2（Google）、JWT
- **データベース**: PostgreSQL
- **外部API連携**: YouTube Data API v3、YouTube Analytics API、Gemini API

### フロントエンド
- **フレームワーク**: Next.js 15（App Router）
- **言語**: TypeScript
- **スタイリング**: Tailwind CSS
- **状態管理**: React Context API、React Query

### インフラ
- **コンテナ**: Docker、Docker Compose
- **CI/CD**: GitHub Actions（予定）

## 🔗 関連ドキュメント

### アーキテクチャ
- [技術スタック](./tech-stack.md) - 使用技術の詳細
- [システムアーキテクチャ](./system-architecture.md) - システム構成図
- [データベース設計](./database-design.md) - ER図・テーブル定義

### 開発ガイド
- [開発ポリシー](../development/development-policy.md) - 開発方針・ルール
- [コーディング規約](../development/coding-rules/) - コーディングルール
- [エラーコード一覧](../development/error-codes.md) - エラーコード定義

### 機能仕様書
各機能の詳細は上記の機能一覧表から該当する仕様書を参照してください。