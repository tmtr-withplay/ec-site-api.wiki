## 


## DB ユーザー権限図

```mermaid
flowchart LR
  Postgres[postgres<br/><DB 管理者>]
  EcappUser[ecapp_user<br/><アプリ専用ユーザー>]
  MigrationUser[migration_user<br/><マイグレーション用, 任意>]
  App[Spring Boot アプリ]
  DB[(ecapp_db)]
  Schema[ecapp スキーマ]

  %% 関係
  Postgres -->|管理・作成権限| DB
  Postgres -->|管理| MigrationUser
  MigrationUser -->|CREATE/ALTER/DROP| Schema
  EcappUser -->|SELECT/INSERT/UPDATE/DELETE| Schema
  App -->|接続 <ecapp_user>| EcappUser
  App -->|DB 接続| DB

  %% 補助説明ノード（見た目用）
  Note1[注意: アプリは postgres で接続しない]
  Note1 -.-> EcappUser
```