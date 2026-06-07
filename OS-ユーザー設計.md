## サーバー上のOSユーザーについて
サーバー上の各ユーザーの役割は以下の通り。

|ユーザー|役割|説明|備考|
|-|-|-|-|
|初期ユーザー|サーバー管理者|パッケージ管理・ユーザー管理・ディレクトリ作成等を実施|sudo権限を持つ|
|deploy|デプロイ専用|GitHub ActionsからSSHでの自動デプロイを実施|sudoは限定的に付与可|
|postgres|PostgreSQL管理者|PostgreSQLの管理者としてデフォルトで作成|-|
|testrunner|テスト専用|手動での統合テスト・ステージング検証|テスト用ディレクトリを保持|
|ecapp|アプリ専用|systemdでアプリを実行|SSHログイン不可|

## OSユーザー構成図
各OSユーザーの運用・関係図は以下の通り。

```mermaid
flowchart LR
  %% OSユーザー
  Admin[<strong>初期ユーザー</strong><br/>サーバー管理者, sudo]
  Deploy[<strong>deploy</strong><br/>デプロイ用, SSH可, sudo]
  Ecapp[<strong>ecapp</strong><br/>アプリ用, SSH不可, not sudo]
  Testrunner[<strong>testrunner</strong><br/>テスト用, 手動実行]
  Postgres[<strong>postgres</strong><br/>PostgreSQL管理者]

  %% サーバー
  Server[<strong>Ubuntu Server</strong>]

  %% アーティファクト配置
  DeployOps[配置: /srv/ecapp/artifacts]
  SetOwner1[配置: /srv/ecapp/prod]
  SetOwner2[配置: /srv/ecapp/staging]
  SetOwner3[配置: /srv/ecapp/test]

  %% 役割と操作の流れ
  Admin -->|パッケージ管理／ユーザー管理／ディレクトリ作成| Server
  Admin -->|権限付与| Deploy
  Admin -->|権限付与| Testrunner

  Deploy -->|SSH接続| Server
  Server-->|デプロイ| DeployOps
  DeployOps -->|配置 ＆ パーミッション変更| SetOwner1
  DeployOps -->|配置 ＆ パーミッション変更| SetOwner2
  DeployOps -->|配置 ＆ パーミッション変更| SetOwner3

  Testrunner -->|最終調整実行| SetOwner2
  Testrunner -->|テスト実行| SetOwner3

  Server -->|systemd 起動要求| Ecapp
  Ecapp -->|実行| SetOwner1
```