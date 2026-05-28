## DB上のユーザーについて
DB上の各ユーザーの役割は以下の通り。

|ユーザー|役割|説明|備考|
|-|-|-|-|
|postgres|管理者|初期ユーザー。DB の root 権限。アプリで使ってはいけない|-|
|migration_user|マイグレーション専用|スキーマ変更権限を持つユーザー。|-|
|ecapp_user|アプリ専用|アプリが接続するためのユーザー（権限を最小限にする）|-|


## DB ユーザー権限図
各ユーザーの運用・関係図は以下の通り。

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