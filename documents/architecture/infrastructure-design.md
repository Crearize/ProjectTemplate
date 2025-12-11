# インフラ構成設計

[PROJECT_NAME]のインフラストラクチャ構成と設計を定義します。

## 概要

Render（PaaS）を中心としたクラウドネイティブなインフラ構成を採用し、運用負荷を最小化しながら高可用性を実現します。

### 基本方針
- **PaaS優先**: インフラ管理の簡素化
- **マネージドサービス活用**: データベース、キャッシュ等
- **自動スケーリング**: 負荷に応じた柔軟な対応
- **セキュリティ重視**: HTTPS必須、適切なアクセス制御

## インフラ構成図

```plantuml
@startuml
!define RECTANGLE class

skinparam componentStyle rectangle
skinparam backgroundColor #FEFEFE

title [PROJECT_NAME] - インフラ構成図

cloud "Internet" {
  actor "エンドユーザー" as User
  actor "管理者" as Admin
}

rectangle "Render Platform" {
  
  rectangle "Web Services" {
    component "Next.js Service\n(Node.js)" as NextJS {
      component "Auto-scaling" as NextScaling
    }
    
    component "Spring Boot Service\n(Java)" as SpringBoot {
      component "Auto-scaling" as SpringScaling
    }
  }
  
  rectangle "Managed Database" {
    database "PostgreSQL\n(Primary)" as PostgresPrimary
    database "PostgreSQL\n(Read Replica)" as PostgresReplica
  }
  
  component "Environment Groups" as EnvVars
}

cloud "External Services" {
  component "Mastra AI\nFramework" as Mastra
  component "Google APIs" as GoogleAPIs
  component "Payment Service" as Payment
}

cloud "Monitoring" {
  component "Datadog" as Datadog
}

User --> NextJS : HTTPS
NextJS --> SpringBoot : REST API
SpringBoot --> PostgresPrimary : Read/Write
SpringBoot --> PostgresReplica : Read Only
SpringBoot --> Mastra : AI Processing
SpringBoot --> GoogleAPIs : OAuth/YouTube
SpringBoot --> Payment : Payment
NextJS --> Datadog : Metrics/Logs
SpringBoot --> Datadog : Metrics/Logs

@enduml
```

## 環境構成

### 環境の種類

| 環境 | 用途 | URL | 備考 |
|------|------|-----|------|
| **Production** | 本番環境 | https://[PROJECT_NAME_LOWER].onrender.com | ユーザー向けサービス |
| **Staging** | ステージング環境 | https://[PROJECT_NAME_LOWER]-staging.onrender.com | 本番リリース前の最終確認 |
| **Development** | 開発環境 | http://localhost:3000 (Frontend)<br>http://localhost:8080 (Backend) | ローカル開発 |

## Renderサービス構成

### Web Services

#### Next.js Service
- Service Type: Web Service
- Environment: Node
- Build Command: npm run build
- Start Command: npm run start
- Instance Type: Standard
- Auto-scaling: Min 2, Max 10

#### Spring Boot Service
- Service Type: Web Service
- Environment: Docker
- Instance Type: Standard Plus
- Auto-scaling: Min 2, Max 10

### Database Service
- Service Type: PostgreSQL（バージョンは[技術スタック](./tech-stack.md#データベース)参照）
- Plan: Standard
- Storage: 100GB
- High Availability: Enabled
- Read Replicas: 1

## セキュリティ設計

### ネットワークセキュリティ
- **HTTPS必須**: Render自動SSL証明書
- **DDoS保護**: Render内蔵のDDoS保護

### アクセス制御
- **環境変数**: Render Environment Groupsで管理
- **シークレット管理**: APIキー、パスワードの暗号化保存
- **データベースアクセス**: Private Network経由

## スケーリング戦略

### 自動スケーリング設定
- **CPU使用率**: 70%超過で追加インスタンス
- **メモリ使用率**: 80%超過で追加インスタンス
- **レスポンスタイム**: 2秒超過で追加インスタンス

## 監視・ログ設計

### Datadog Integration
- APM: サービスマップ、トレース分析
- Logs: アプリケーションログ、エラーログ
- Metrics: CPU/メモリ使用率、リクエストレート
- Alerts: エラー率 > 5%、レスポンスタイム > 2秒

## コスト最適化

### 月額コスト見積もり（Production）
| サービス | 構成 | 月額費用（概算） |
|---------|------|----------------|
| Next.js Service | Standard × 2-10 | $25-125 |
| Spring Boot Service | Standard Plus × 2-10 | $50-250 |
| PostgreSQL | Standard + Replica | $60 |
| **合計** | | **$135-435** |

## 関連ドキュメント

- [システムアーキテクチャ](./system-architecture.md)
- [技術スタック](./tech-stack.md)
- [開発ガイドライン](../development/development-policy.md)
