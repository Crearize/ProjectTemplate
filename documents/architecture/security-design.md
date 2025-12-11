# セキュリティ設計書

[PROJECT_NAME] プロジェクトにおけるセキュリティ設計方針とトークン管理戦略を定義します。

## 1. 認証・認可アーキテクチャ

### 1.1 OAuth2 + JWT による認証設計

```mermaid
graph LR
    A[ユーザー] --> B[Google OAuth2]
    B --> C[アクセストークン + リフレッシュトークン]
    C --> D[HttpOnly Cookie]
    D --> E[API アクセス]
```

#### 基本方針
- **OAuth2 Provider**: Google OAuth2 を利用
- **トークン形式**: JWT (JSON Web Token)
- **保存方式**: HttpOnly Cookie（XSS攻撃対策）
- **トークンペア**: アクセストークン + リフレッシュトークン

## 2. JWT トークン管理戦略

### 2.1 JWT 設計思想の遵守

#### JWT の本質的なセキュリティ特性
- **署名検証**: HMAC-SHA256 による改ざん検出
- **完全性保証**: トークン内容の真正性が暗号学的に保証される
- **自己完結性**: トークン自体が検証情報を含有

#### セキュリティ判断の根拠
```
JWTの署名 = HMAC-SHA256(header + payload, secret_key)
```

1. **改ざん検出**: ペイロード変更時に署名不一致で検出
2. **偽造防止**: 秘密鍵なしでは有効な署名を生成不可
3. **完全性**: RFC 7519 に準拠した暗号学的保証

### 2.2 リフレッシュトークンの保存戦略

#### 平文保存の技術的根拠

**✅ 採用理由**
- JWTの署名により完全性が既に保証済み
- 追加ハッシュ化はセキュリティ向上に寄与しない
- パフォーマンス最適化（O(1)検索）

**❌ 過剰なハッシュ化の問題点**
- セキュリティレイヤーの重複
- 計算コスト増大（BCrypt処理）
- 検索パフォーマンス劣化（O(n)スキャン）

#### データベース設計
```sql
-- refresh_tokens テーブル
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    token TEXT NOT NULL,              -- JWT平文保存
    expires_at TIMESTAMP NOT NULL,    -- 有効期限
    revoked_at TIMESTAMP,             -- 無効化日時
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- パフォーマンス最適化インデックス
CREATE UNIQUE INDEX idx_refresh_tokens_token ON refresh_tokens(token);
CREATE INDEX idx_refresh_tokens_expires_revoked ON refresh_tokens(expires_at, revoked_at);
```

### 2.3 トークンライフサイクル管理

#### アクセストークン
- **有効期限**: 15分（短期間）
- **用途**: API アクセス認証
- **保存場所**: HttpOnly Cookie
- **更新方式**: リフレッシュトークンによる自動更新

#### リフレッシュトークン
- **有効期限**: 30日（長期間）
- **用途**: アクセストークン更新
- **保存場所**: データベース（平文） + HttpOnly Cookie
- **ローテーション**: 使用時に新しいトークンを発行

#### トークンローテーション戦略
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Server
    participant D as Database
    
    C->>A: リフレッシュトークン送信
    A->>A: JWT署名検証
    A->>D: トークン存在確認
    A->>A: 新しいトークンペア生成
    A->>D: 古いトークン削除
    A->>D: 新しいリフレッシュトークン保存
    A->>C: 新しいトークンペア返却
```

## 3. セキュリティ対策実装

### 3.1 Cookie セキュリティ設定
```java
// HttpOnly Cookie設定例
Cookie cookie = new Cookie("access_token", token);
cookie.setHttpOnly(true);        // XSS攻撃対策
cookie.setSecure(true);          // HTTPS必須
cookie.setSameSite("Strict");    // CSRF攻撃対策
```

### 3.2 トークン検証フロー
```java
// JWT検証の多層防御
public boolean validateToken(String token) {
    try {
        // 1. 形式チェック
        Claims claims = jwtUtil.parseToken(token);
        
        // 2. 有効期限チェック
        if (claims.getExpiration().before(new Date())) {
            return false;
        }
        
        // 3. データベース存在確認（リフレッシュトークンのみ）
        if (isRefreshToken(token)) {
            return refreshTokenExists(token);
        }
        
        return true;
    } catch (JwtException e) {
        // 4. 署名不正・改ざん検出
        return false;
    }
}
```

### 3.3 セキュリティヘッダー設定
```yaml
# application.yml
server:
  servlet:
    session:
      cookie:
        http-only: true
        secure: true
        same-site: strict

# セキュリティヘッダー
spring:
  security:
    headers:
      content-security-policy: "default-src 'self'"
      x-frame-options: DENY
      x-content-type-options: nosniff
```

## 4. 脅威分析と対策

### 4.1 想定脅威モデル

| 脅威 | 対策 | 実装状況 |
|------|------|----------|
| XSS攻撃 | HttpOnly Cookie | ✅ 実装済み |
| CSRF攻撃 | SameSite Cookie | ✅ 実装済み |
| トークン盗取 | HTTPS必須 | ✅ 実装済み |
| トークン改ざん | JWT署名検証 | ✅ 実装済み |
| セッション固定 | ログイン時ローテーション | ✅ 実装済み |
| 総当たり攻撃 | トークンエントロピー確保 | ✅ 実装済み |

### 4.2 セキュリティ監視

#### ログ出力項目
- 認証成功・失敗イベント
- 異常なトークンアクセス
- 期限切れトークンアクセス
- 同一ユーザーの大量認証試行

#### アラート条件
- 短時間での大量認証失敗
- 期限切れトークンの継続使用
- 異常なリフレッシュトークン使用パターン

## 5. 運用・保守ガイドライン

### 5.1 トークン秘密鍵管理
- **生成**: 暗号学的に安全な乱数生成器使用
- **長さ**: 最小256bit（32文字以上）
- **形式**: Base64エンコード推奨
- **ローテーション**: 年次での鍵更新計画

### 5.2 監査ログ
```sql
-- 監査ログテーブル例
CREATE TABLE security_audit_logs (
    id UUID PRIMARY KEY,
    user_id UUID,
    action VARCHAR(50),      -- LOGIN, LOGOUT, TOKEN_REFRESH
    ip_address INET,
    user_agent TEXT,
    success BOOLEAN,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5.3 インシデント対応
1. **トークン漏洩時**: 該当ユーザーのトークン全削除
2. **秘密鍵漏洩時**: 緊急鍵ローテーション
3. **大量不正アクセス**: IP制限・レート制限強化

## 6. 開発ガイドライン

### 6.1 実装時の注意事項
- JWT秘密鍵をログに出力禁止
- トークンを平文でログ出力禁止
- デバッグ時のトークン表示は先頭10文字のみ
- テスト環境では専用の秘密鍵を使用

### 6.2 コードレビュー観点
- [ ] JWT署名検証の確実な実行
- [ ] トークン有効期限の適切なチェック
- [ ] セキュリティヘッダーの設定確認
- [ ] 機密情報のログ出力防止

---

**更新履歴**
- 2025-01-13: 初版作成（リフレッシュトークンハッシュ化削除対応）
- 今後の更新は本ドキュメントの履歴セクションに記載