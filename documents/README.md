# 📚 プロジェクトドキュメント

このディレクトリには、[PROJECT_NAME]プロジェクトの技術文書、設計書、開発ガイドラインなどが格納されています。
AI開発ツール（Claude Code等）が効率的に情報を理解・活用できるよう、構造化されたドキュメントを配置しています。

## 📂 ディレクトリ構成

```
documents/
├── README.md                        # このファイル（ドキュメント構成のインデックス）
├── architecture/                    # 全体設計
│   ├── system-architecture.md      # システムアーキテクチャ
│   ├── tech-stack.md               # 技術スタック
│   ├── database-design.md          # データベース設計
│   └── use-cases.md                # ユースケース
├── development/                     # 開発標準・ルール
│   ├── development-policy.md      # 統合開発ガイドライン
│   └── coding-rules/              # コーディング規約
│       ├── backend-rules.md       # バックエンド規約
│       ├── frontend-rules.md      # フロントエンド規約
│       └── common-rules.md        # 共通規約
├── features/                       # 機能設計
│   └── README.md                   # 機能設計の概要
└── templates/                      # テンプレート
    └── feature-specification-template.md  # 機能仕様書テンプレート（API設計・DBスキーマ含む）
```

## 📝 ドキュメント作成ガイドライン

### AI最適化のための記述ルール

1. **明確な構造化**
   - 階層的な見出しを使用（#, ##, ###）
   - 箇条書きと番号付きリストを活用
   - コードブロックには言語を明記

2. **コンテキストの明示**
   - 各ドキュメントの冒頭に概要と目的を記載
   - 前提条件や依存関係を明記
   - 関連ドキュメントへのリンクを提供

3. **具体的な記述**
   - 抽象的な表現を避け、具体例を含める
   - 技術スタックとバージョンを明記
   - 実装例やサンプルコードを提供

### ドキュメントの命名規則

- **ファイル名**: kebab-case（例：user-authentication.md）
- **言語**: 日本語（技術用語は英語可）

## 🤖 AI開発ツールへの指示

このディレクトリのドキュメントを参照する際は、以下の優先順位で確認してください：

1. **development/development-policy.md** - 開発方針と標準を理解
2. **architecture/** - システム全体の設計を理解
3. **development/coding-rules/** - コーディング規約を確認
4. **features/** - 実装する機能の詳細を確認
5. **templates/** - 新規ドキュメント作成時のテンプレートを活用

## 📊 ドキュメント構成

| カテゴリ | 用途 | 主要ファイル |
|---------|------|-------------|
| architecture | システム設計、技術選定、DB設計、ユースケース | system-architecture.md, tech-stack.md, database-design.md, use-cases.md |
| development | 開発方針、標準、プロセス、コーディング規約 | development-policy.md, coding-rules/* |
| features | 機能仕様、業務フロー、UI/UX設計、API設計、DBスキーマ | 各機能ごとのディレクトリで管理 |
| templates | 機能仕様書作成用テンプレート（API設計・DBスキーマ定義を含む） | feature-specification-template.md |

## 🔗 関連リソース

### プロジェクト設定
- Claude Code設定: `/.claude/settings.json`
- GitHub Actions: `/.github/workflows/ai-review.yml`
- AI初期読み込みファイル: `/CLAUDE.md`

### API仕様
API仕様は OpenAPI (Swagger) 形式で管理されます：
- `backend/src/main/resources/api-docs.yaml`（作成予定）

### その他のドキュメント
- プロジェクト概要: `/README.md`
- バックエンド詳細: `/backend/README.md`（作成予定）
- フロントエンド詳細: `/frontend/README.md`（作成予定）