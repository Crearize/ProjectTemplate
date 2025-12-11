# 🤖 AI 指示チェックリスト

AI ツール（ClaudeCode、Cursor 等）に作業を依頼する際の簡易チェックリストです。

## 📋 作業依頼前の確認（必須）

### Level 1: 絶対に確認すべき項目

- [ ] **CLAUDE.md** - 最重要ルールを確認
- [ ] **現在のブランチ** - main ブランチでないことを確認
- [ ] **Issue 番号** - ブランチ名に含める番号を取得済み

### Level 2: 作業内容に応じて確認

- [ ] **機能開発時**: `documents/features/[機能名]/specification.md` - 仕様書確認
- [ ] **DB 設計時**: `documents/architecture/database-design.md` - 既存設計確認
- [ ] **エラー実装時**: `documents/development/error-codes.md` - エラーコード一覧確認

## ✅ 作業完了後の確認（必須）

### Level 1: 絶対に確認すべき項目

- [ ] **新規エラーコード実装時**: `documents/development/error-codes.md`に追記済み
- [ ] **DB 設計変更時**: `documents/architecture/database-design.md`に更新済み
- [ ] **機能仕様書作成時**: 関連ドキュメントの整合性確認済み

### Level 2: 重要確認項目

- [ ] **コーディング規約準拠**: 該当する規約ファイルに従って実装済み
- [ ] **テスト実装**: 単体テスト 80%以上で実装済み
- [ ] **PR 作成**: 正しいブランチ名と Issue 番号で作成済み

## 🔄 定期的な整合性チェック

### 月次チェック（重要）

- [ ] **database-design.md**が実際の DB 構造と一致しているか
- [ ] **error-codes.md**に実装済みエラーが全て記載されているか
- [ ] 機能仕様書のテーブル定義が database-design.md に反映されているか

### リリース前チェック

- [ ] Phase 1 の全機能の仕様書が完成しているか
- [ ] 全ドキュメント間でリンクが有効か
- [ ] 技術的決定事項が全て文書化されているか

## 📚 主要ドキュメント

| ドキュメント       | 役割                | 更新タイミング                  |
| ------------------ | ------------------- | ------------------------------- |
| CLAUDE.md          | AI 初期読み込み設定 | プロジェクト基本情報変更時      |
| database-design.md | 全体 DB 設計        | テーブル追加・変更時（🚨 必須） |
| error-codes.md     | エラーコード一覧    | 新規エラー実装時（必須）        |
| feature 仕様書     | 個別機能の詳細設計  | 機能開発開始前                  |

## 🔗 関連ドキュメント

- [開発ガイドライン](./development-policy.md)
- [エラーコード一覧](./error-codes.md)
- [データベース設計](../architecture/database-design.md)
