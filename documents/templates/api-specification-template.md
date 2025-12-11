# [機能名] API仕様書

> MastraAI開発チーム向け: どんなリクエストを送って、どんなレスポンスが返るかを記載したドキュメントです。

---

## 1. Geminiモデル選択ガイド（MastraAI開発チーム向け）

[PROJECT_NAME]の各APIエンドポイントで使用すべきGeminiモデルを以下に示します。
MastraAI側でAgent作成時に適切なモデルを選択してください。

### モデル選択マッピング

| Agent名 | 推奨モデル | 理由 |
|--------|----------|------|
| **[Agent名]** (`agent-name`) | **Pro** (`google/gemini-2.5-pro`) | 複雑な思考・詳細な文章生成が必要 |
| **[Agent名]** (`agent-name`) | **Lite** (`google/gemini-2.5-flash-lite`) | 単純なキーワード抽出・検索ボリューム推定 |

---

## 2. AI生成系エンドポイント一覧

| メソッド | パス | 説明 | 推奨モデル |
|---------|------|------|----------|
| POST | `/api/agents/[agent-name]/generate` | [説明] | Pro/Lite |

**例**:
| メソッド | パス | 説明 | 推奨モデル |
|---------|------|------|----------|
| POST | `/api/agents/content-generator/generate` | コンテンツ生成 | Pro |
| POST | `/api/agents/keyword-extractor/generate` | キーワード抽出 | Lite |

---

## 3. 詳細仕様

### 3.1 [エンドポイント名]

**POST** `/api/agents/[agent-name]/generate`

**詳細仕様:**
- [AI生成の目的や処理内容を記載]
- [PROJECT_NAME]バックエンドが `channelConceptSettingId` からチャンネルコンセプトデータを取得し、`channelConcept` オブジェクトとして送信（必要に応じて）
- [PROJECT_NAME]バックエンドがセッション等から企画ペルソナを取得し、`planningPersonas` 配列として送信（必要に応じて）

**パラメータ:**
- `[paramName]`: [説明]（必須/オプション、制約条件）
- `channelConcept`: チャンネルコンセプト情報（必要に応じて）
  - `title`: チャンネルタイトル
  - `description`: チャンネル説明
  - `youtubePurpose`: YouTube開設目的
  - `serviceDetails`: サービス詳細

**リクエスト**:
```json
{
  "field1": "value1",
  "channelConcept": {
    "title": "サンプルチャンネル",
    "description": "サンプルの説明",
    "youtubePurpose": "サンプル目的",
    "serviceDetails": "サンプル詳細"
  }
}
```

**レスポンス**:
```json
{
  "result": {
    "data": "sample"
  }
}
```

**注意事項:**（必要に応じて追加）
- [レスポンス形式の補足説明や制約事項を記載]
- [例: フィールドの詳細説明、データ件数、形式など]

---

### 3.2 [エンドポイント名2]

**POST** `/api/agents/[agent-name]/generate`

**詳細仕様:**
- [AI生成の目的や処理内容を記載]

**パラメータ:**
- `[paramName]`: [説明]（必須/オプション）

**リクエスト**:
```json
{
  "field1": "value1"
}
```

**レスポンス**:
```json
{
  "items": [
    {
      "id": "123",
      "name": "sample"
    }
  ]
}
```

---

**ドキュメント作成日**: [作成日]
**最終更新日**: [更新日]
**バージョン**: [バージョン]
