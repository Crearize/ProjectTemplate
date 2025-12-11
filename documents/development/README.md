# 🛠️ 開発ドキュメント

[PROJECT_NAME]プロジェクトの開発ガイドライン、コーディング規約、エラーコード管理などの開発関連ドキュメントを管理するディレクトリです。

## 📌 概要

このディレクトリは、開発チーム（人間およびAI）が一貫した品質でコードを実装するためのガイドラインを提供します。
すべての開発者はこれらのドキュメントに従って開発を進めてください。

## 📂 ドキュメント構成

```
development/
├── README.md                        # このファイル
├── development-policy.md           # 統合開発ガイドライン
├── error-codes.md                  # エラーコード一覧
└── coding-rules/                   # コーディング規約
    ├── backend-rules.md            # バックエンド規約
    ├── frontend-rules.md           # フロントエンド規約
    └── common-rules.md             # 共通規約
```

## 📚 ドキュメント一覧

### 🎯 [統合開発ガイドライン](development-policy.md)
プロジェクト全体の開発方針、プロセス、技術的な設計原則を定義した包括的なガイドライン。

**主な内容：**
- AI駆動開発の方針
- リポジトリ構造（モノレポ）
- ブランチ戦略（GitHub Flow）
- API設計原則（RESTful）
- データベース設計原則
- エラーハンドリング設計
- ログ設計（Datadog連携）
- テスト戦略
- デプロイメントパイプライン

### 📋 [エラーコード一覧](error-codes.md)
プロジェクト全体で使用するエラーコードを一元管理するドキュメント。

**主な内容：**
- エラーコード命名規則
- 機能別エラーコード一覧
- HTTPステータスコードマッピング
- エラーコード追加手順

**⚠️ 重要：** 新規エラーコードを実装した際は必ずこの一覧に追記すること

### 📝 コーディング規約

#### [バックエンド規約](coding-rules/backend-rules.md)
[技術スタック](../architecture/tech-stack.md#バックエンド)に基づいたバックエンド開発の規約。

**主な内容：**
- Google Java Style Guide準拠
- Spring Boot規約（パッケージ構成、DI、サービス層）
- OpenAPI仕様書（YAML管理）
- MyBatis規約
- テスト規約（日本語メソッド名）
- 例外処理規約

#### [フロントエンド規約](coding-rules/frontend-rules.md)
[技術スタック](../architecture/tech-stack.md#フロントエンド)に基づいたフロントエンド開発の規約。

**主な内容：**
- TypeScript規約（strict mode）
- React Hooks規約
- Next.js App Router規約
- shadcn/ui規約
- タブレットファースト設計

#### [共通規約](coding-rules/common-rules.md)
フロントエンド・バックエンド共通の開発規約。

**主な内容：**
- Git/GitHub規約（コミットメッセージ、PR）
- ファイル命名規則
- コメント規約（JavaDoc/JSDoc）
- 環境変数規約
- セキュリティ規約
- パフォーマンス規約

## 🚀 クイックリンク

### 開発を始める前に
1. 📘 [AI駆動開発の方針](development-policy.md#1-ai駆動開発の方針)
2. 🌿 [ブランチ戦略](development-policy.md#3-ブランチ戦略github-flow)
3. 📝 [コミットメッセージ規約](coding-rules/common-rules.md#11-コミットメッセージ)

### 実装時の参照
- 🔌 [API設計原則](development-policy.md#4-api設計原則restful)
- 🗄️ [データベース設計](development-policy.md#5-データベース設計原則)
- ⚠️ [エラーハンドリング](development-policy.md#6-エラーハンドリング設計)
- 📊 [ログ設計](development-policy.md#7-ログ設計)

### テスト・デプロイ
- 🧪 [テスト戦略](development-policy.md#8-テスト戦略)
- 🚢 [デプロイメント](development-policy.md#9-デプロイメントパイプライン)

## 📋 開発チェックリスト

### 新機能開発時
- [ ] ドキュメント更新
- [ ] コーディング規約の確認
- [ ] エラーコード設計と一覧への追記
- [ ] テストコード作成
- [ ] ログ出力実装

### PR作成時
- [ ] コミットメッセージが規約に準拠
- [ ] テストがすべてパス
- [ ] エラーコード一覧を更新（新規エラーコード実装時）
- [ ] コーディング規約チェックリスト確認

## 🔗 関連リンク

### プロジェクト全体
- 📖 [プロジェクトREADME](../../README.md)
- 📚 [ドキュメントルート](../README.md)
- 🤖 [AI開発設定（CLAUDE.md）](../../CLAUDE.md)

### アーキテクチャ
- 📐 [システムアーキテクチャ](../architecture/system-architecture.md)
- 🛠 [技術スタック](../architecture/tech-stack.md)
- 🗄️ [データベース設計](../architecture/database-design.md)

### 各サービス
- 🔧 [バックエンドREADME](../../backend/README.md)
- 🌐 [フロントエンドREADME](../../frontend/README.md)

---

*これらのドキュメントは継続的に更新されます。開発前に最新の内容を確認してください。*