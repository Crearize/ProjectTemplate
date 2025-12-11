# 🏗️ システムアーキテクチャ

[PROJECT_NAME]のシステム全体のアーキテクチャと構成を定義します。

## 📋 システム概要

[PROJECT_NAME]は、ビジネス向けYouTube運用を自動化するWebアプリケーションです。
AIを活用してチャンネルコンセプト設計から企画生成まで、YouTube運用の効率化を実現します。

### 基本構成
- **アーキテクチャパターン**: 3層アーキテクチャ
- **フロントエンド**: Next.js（React）
- **バックエンド**: Spring Boot（Java）
- **AI処理**: Mastra Framework（外部サービス）
- **インフラ**: Render（PaaS）

## 🗺️ システム構成図

```plantuml
@startuml
!define RECTANGLE class

skinparam componentStyle rectangle
skinparam backgroundColor #FEFEFE
skinparam component {
  BackgroundColor<<Frontend>> #E3F2FD
  BackgroundColor<<Backend>> #FFF3E0
  BackgroundColor<<External>> #F3E5F5
  BackgroundColor<<Database>> #E8F5E9
  BackgroundColor<<AI>> #FFF9C4
}

title [PROJECT_NAME] - システムアーキテクチャ

package "Client Layer" {
  component "Webブラウザ" as Browser <<Frontend>>
  component "Next.js Application\n(React + TypeScript)" as NextJS <<Frontend>>
}

package "Application Layer" {
  component "Spring Boot Application" as SpringBoot <<Backend>> {
    component "REST API Controller" as Controller
    component "Service Layer" as Service
    component "MyBatis Mapper" as Mapper
  }
}

package "Data Layer" {
  database "PostgreSQL" as DB <<Database>>
}

package "External Services" {
  component "Mastra AI Service" as Mastra <<AI>> {
    component "Gemini Pro 2.5" as Gemini
    component "AI Prompts" as Prompts
  }
  
  cloud "Google Services" as Google <<External>> {
    component "OAuth 2.0" as OAuth
    component "YouTube Data API" as YouTubeData
    component "YouTube Analytics API" as YouTubeAnalytics
  }
  
  component "Payment Service\n(DGフィナンシャル/Stripe)" as Payment <<External>>
}

' Relationships
Browser --> NextJS : HTTPS
NextJS --> SpringBoot : REST API\n(JSON)
Controller --> Service
Service --> Mapper
Mapper --> DB : SQL

Service --> Mastra : HTTP/REST\n(AI生成リクエスト)
Mastra --> Gemini : API呼び出し
Service --> OAuth : 認証
Service --> YouTubeData : チャンネル情報
Service --> YouTubeAnalytics : 分析データ\n(Phase 3)
Service --> Payment : 決済処理

note right of Mastra
  全てのAI生成処理は
  Mastra経由で実行
  - コンセプト生成
  - キーワード生成
  - 企画生成
  - 台本生成
end note

note bottom of DB
  主要テーブル:
  - users
  - channels
  - concepts
  - contents
  - payments
end note

@enduml
```

## 🔄 データフロー

### 1. 認証フロー
```
1. ユーザー → Next.js → Google OAuth
2. Google OAuth → コールバック → Spring Boot
3. Spring Boot → JWT生成 → Next.js
4. Next.js → ローカルストレージ保存
```

### 2. AI生成フロー
```
1. ユーザー → Next.js → 生成リクエスト
2. Next.js → Spring Boot（REST API）
3. Spring Boot → Mastra AI Service
4. Mastra → Gemini Pro 2.5 → AI生成
5. Mastra → Spring Boot → レスポンス整形
6. Spring Boot → PostgreSQL（結果保存）
7. Spring Boot → Next.js → 画面表示
```

### 3. YouTube連携フロー
```
1. ユーザー → 設定画面 → YouTube OAuth認証
2. Spring Boot → YouTube API → チャンネル情報取得
3. チャンネル情報 → PostgreSQL保存
4. ダッシュボード → 分析情報表示
```

## 🏛️ アーキテクチャの特徴

### マイクロサービスではない理由
- **モノレポ構成**: フロントエンドとバックエンドを単一リポジトリで管理
- **シンプルな構成**: 初期フェーズでは複雑性を避ける
- **開発効率**: 小規模チームでの開発に最適

### AI処理の外部化
- **Mastra Framework**: プロンプト管理とAI処理を外部サービス化
- **疎結合**: バックエンドはMastraのAPIを呼び出すのみ
- **柔軟性**: プロンプトの変更がアプリケーションに影響しない

### セキュリティ考慮
- **JWT認証**: ステートレスなセッション管理
- **HTTPS通信**: 全ての通信を暗号化
- **APIキー管理**: 環境変数での管理（or ユーザー管理）

## 🔌 API設計方針

### RESTful API
- **エンドポイント**: `/api/v1/resources`
- **HTTPメソッド**: 適切な動詞の使用（GET, POST, PUT, DELETE）
- **レスポンス**: JSON形式で統一

### エラーハンドリング
- **エラーコード**: 機能別にグループ化
- **HTTPステータス**: 適切なステータスコードを返却
- **エラーレスポンス**: 統一フォーマット

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "エラーメッセージ",
    "details": {}
  },
  "timestamp": "2025-01-01T00:00:00Z"
}
```

## 🔄 非同期処理

### AI生成処理
- **非同期実行**: 長時間かかるAI生成は非同期で処理
- **進捗表示**: WebSocketまたはSSEで進捗通知（将来実装）
- **タイムアウト**: 適切なタイムアウト設定

## 📊 スケーラビリティ

### 水平スケーリング
- **Render Auto-scaling**: 負荷に応じた自動スケーリング
- **ステートレス設計**: セッション情報はJWTで管理

### パフォーマンス最適化
- **キャッシュ戦略**: 
  - ブラウザキャッシュ（静的リソース）
  - APIレスポンスキャッシュ（React Query）
- **CDN利用**: 静的リソースのCDN配信

## 📋 非機能要件

### セキュリティ要件
- **認証・認可**: Google OAuth 2.0 + JWT
- **通信暗号化**: 全通信HTTPS/TLS 1.3
- **データ暗号化**: データベース暗号化（at rest）
- **APIキー管理**: 環境変数での管理、定期ローテーション
- **OWASP Top 10対策**: SQLインジェクション、XSS、CSRF等の対策実装
- **監査ログ**: 重要操作の履歴記録

### パフォーマンス要件
- **レスポンスタイム**: 
  - API応答: 95%tile < 1秒、99%tile < 2秒
  - AI生成処理: < 30秒（プログレス表示）
- **同時接続数**: 1,000ユーザー同時アクセス対応
- **スループット**: 100 req/sec

### データ管理要件
- **データ保持期間**: 
  - ユーザーデータ: 退会後90日
  - ログデータ: 30日
  - 決済データ: 7年（法定保存期間）
- **個人情報保護**: GDPR/個人情報保護法準拠
- **データエクスポート**: ユーザー要求に応じたデータ提供

### 互換性要件
- **ブラウザサポート**: 
  - Chrome（最新2バージョン）
  - Safari（最新2バージョン）
- **画面サイズ**: レスポンシブ対応（モバイル/タブレット/デスクトップ）
- **言語**: 日本語（将来的に英語対応）

## 🔗 関連ドキュメント

- [機能一覧](./feature-list.md)
- [機能概要](./feature-details.md)
- [技術スタック](./tech-stack.md)
- [インフラ構成](./infrastructure-design.md)
- [データベース設計](./database-design.md)