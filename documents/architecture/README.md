# 🏗️ アーキテクチャ設計

このディレクトリには、[PROJECT_NAME]システムのアーキテクチャ設計に関するドキュメントを配置します。

## 📂 ドキュメント一覧

| ドキュメント | 説明 |
|-------------|------|
| [system-architecture.md](system-architecture.md) | システム構成図と設計方針、技術選定の理由 |
| [feature-list.md](feature-list.md) | 全機能の一覧とフェーズ分け、開発優先度 |
| [feature-details.md](feature-details.md) | 各機能の詳細説明と業務フロー |
| [tech-stack.md](tech-stack.md) | 使用技術の詳細とバージョン情報 |
| [database-design.md](database-design.md) | ER図とテーブル定義、インデックス設計 |
| [infrastructure-design.md](infrastructure-design.md) | Renderベースのインフラ設計とデプロイ戦略 |
| [use-cases.md](use-cases.md) | ペルソナ別のユーザーシナリオと要求仕様 |

## 📋 各ドキュメントの役割

### system-architecture.md
- システム全体の構成図（フロントエンド、バックエンド、外部API連携）
- コンポーネント間の通信フロー
- 技術選定の根拠と制約事項
- 非機能要件（パフォーマンス、セキュリティ、可用性）の実現方法

### feature-list.md
- 全機能の階層的な一覧表示
- フェーズごとの開発計画（Phase1〜Phase3）
- 機能間の依存関係
- 開発優先度とビジネス価値

### feature-details.md
- 各機能の詳細な仕様説明
- ユーザーストーリーと受け入れ条件
- 画面遷移とUIモックアップ
- APIエンドポイントの概要

### tech-stack.md
- フロントエンド技術スタック（Next.js、TypeScript、Tailwind CSS等）
- バックエンド技術スタック（Spring Boot、Java、MyBatis等）
- インフラ・ミドルウェア（PostgreSQL、Docker、Render等）
- 外部サービス連携（YouTube API、Gemini API、Stripe等）

### database-design.md
- 論理データモデル（ER図）
- 物理データモデル（テーブル定義）
- インデックス設計とパフォーマンス考慮
- データ移行・バックアップ戦略

### infrastructure-design.md
- Renderを使用したPaaS構成
- 環境構成（開発、ステージング、本番）
- CI/CDパイプライン（GitHub Actions連携）
- 監視・ログ設計（Datadog連携）

### use-cases.md
- ターゲットペルソナの定義
- ペルソナごとのユーザーシナリオ
- 機能要求と非機能要求のマッピング
- ユーザー体験の最適化ポイント

## 🔄 更新ルール

1. **新規ドキュメント追加時**
   - このREADME.mdのドキュメント一覧に追加
   - 関連ドキュメントとの相互参照を設定
   - [AI指示チェックリスト](../development/ai-instruction-checklist.md)で整合性確認

2. **既存ドキュメント更新時**
   - 変更履歴をドキュメント内に記載
   - 関連ドキュメントへの影響を確認
   - 必要に応じて他のドキュメントも更新

3. **命名規則**
   - ファイル名は`kebab-case`を使用
   - 機能に関するものは`feature-`プレフィックス
   - 設計に関するものは`-design`サフィックス

## 📌 参照情報

- 開発方針の詳細は[開発ポリシー](../development/development-policy.md)を参照
- 機能仕様書の詳細は[features](../features/)ディレクトリを参照
- プロジェクト全体の概要は[プロジェクトREADME](../../README.md)を参照