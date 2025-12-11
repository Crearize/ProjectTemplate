# MovieMarketer - ClaudeCode 設定

## ClaudeCode Skills システム

MovieMarketerプロジェクトでは、**ClaudeCode Skills**システムを採用しています。

### スキルシステムとは

ClaudeCode Skillsは、開発タスクを自動化するための専門スキル集です。17種類のスキルが、要件分析から実装、テスト、レビュー、PR作成まで、完全な開発フローをカバーしています。

### スキル一覧

詳細は [skills/README.md](skills/README.md) を参照してください。

#### 主要スキル

- **create-feature**: 新機能開発の全工程を自動化
- **fix-bug**: バグ修正の全工程を自動化
- **develop-backend**: バックエンド開発
- **develop-frontend**: フロントエンド開発
- **test-backend**: バックエンドテスト自動生成
- **test-frontend**: フロントエンドテスト自動生成
- **qa-check**: 品質保証チェック
- **review-architecture**: アーキテクチャレビュー
- **refactor-code**: リファクタリング
- **guard-regression**: デグレーション監視

### 使い方

```markdown
# 新機能開発（全自動）
/create-feature feature_name="user-profile" issue_number=123

# バグ修正（全自動）
/fix-bug bug_description="ログインエラー" issue_number=456

# 個別実行
/develop-backend feature_name="api" issue_number=789
/qa-check
/create-pr issue_number=789
```

### ディレクトリ構成

```
.claude/
├── README.md          # このファイル
└── skills/            # スキルシステム
    ├── README.md      # スキル詳細ガイド
    ├── analyze-requirements/
    ├── develop-backend/
    ├── develop-frontend/
    ├── test-backend/
    ├── test-frontend/
    ├── qa-check/
    ├── review-architecture/
    ├── refactor-code/
    ├── guard-regression/
    ├── create-feature/
    ├── fix-bug/
    ├── pre-commit-check/
    ├── create-pr/
    ├── setup-dev-env/
    ├── generate-api-client/
    ├── update-docs/
    └── check-migration/
```

## エージェントシステムからの移行

以前は `.claude/agents/` にエージェントシステムがありましたが、ClaudeCode Skills に統一しました。

### 移行対応表

| 旧エージェント | 新スキル |
|--------------|---------|
| requirements-analyst | analyze-requirements |
| backend-developer | develop-backend |
| frontend-developer | develop-frontend |
| qa-engineer | qa-check |
| architect-reviewer | review-architecture |
| refactoring-specialist | refactor-code |
| regression-guardian | guard-regression |

### 移行の利点

- **パラメータの明示化**: skill.jsonでパラメータを定義
- **ユーザーガイド**: 各スキルにREADME.mdを完備
- **統合フロー**: create-feature/fix-bugで全工程を自動化
- **メンテナンス性**: 一元管理で更新が容易

## 詳細ドキュメント

- **スキル詳細**: [skills/README.md](skills/README.md)
- **開発ガイドライン**: [../documents/development/development-policy.md](../documents/development/development-policy.md)
- **コーディング規約**: [../documents/development/coding-rules/](../documents/development/coding-rules/)
- **プロジェクト概要**: [../CLAUDE.md](../CLAUDE.md)

## サポート

質問や問題がある場合は、以下を参照してください：

1. [skills/README.md](skills/README.md) - スキルの使用方法
2. 各スキルの `README.md` - 個別スキルの詳細
3. [../documents/development/development-policy.md](../documents/development/development-policy.md) - 開発ガイドライン

---

**ClaudeCode Skillsで、開発フローを完全自動化しましょう！** 🚀
