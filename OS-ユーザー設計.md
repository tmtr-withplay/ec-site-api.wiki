## サーバー上のOSユーザーについて
サーバー上の各ユーザーの役割は以下の通り。

|ユーザー|役割|説明|備考|
|-|-|-|-|
|初期ユーザー|サーバー管理者|パッケージ管理・ユーザー管理・バックアップ等を実施|sudo 権限を持つ|
|deploy|デプロイ用ユーザー|GitHub Actions から SSH 鍵での自動デプロイを許可|sudo は限定的に付与可|
|ecapp|本番アプリ実行ユーザー|systemd でアプリを実行|SSH ログイン不可|
|testrunner|テスト実行用ユーザー|統合テスト・ステージング検証|テスト用ディレクトリと DB 接続情報を保持|

## OSユーザー構成図
各OSユーザーの運用・関係図は以下の通り。

```mermaid
flowchart LR
  %% ユーザー定義
  Admin[初期ユーザー<br/>管理者, sudo]
  Deploy[deploy<br/>デプロイ用, SSH可, sudo]
  Ecapp[ecapp<br/>アプリ実行専用, SSH不可, not sudo]

  %% 役割と操作の流れ
  Admin -->|パッケージ管理 ／ ユーザー管理 ／ バックアップ| Server
  Admin -->|権限付与| Deploy
  Admin -->|ディレクトリ作成・所有権設定| Ecapp

  Deploy -->|SSHで接続| Server[Ubuntu Server]
  Server-->|アーティファクト配置 ／ 権限設定| DeployOps[配置: /home/ecapp/app]
  DeployOps -->|ファイル所有者を ecapp に変更| SetOwner[chown ecapp:ecapp]

  Server -->|systemd 起動要求| Systemd[systemd: ecapp.service]
  Systemd -->|実行ユーザー| Ecapp
  Ecapp -->|実行| App[SpringBoot アプリ<br/>]
```
```mermaid
flowchart LR
  %% ユーザー
  Admin[admin<br/>サーバ管理者, sudo]
  Deploy[deploy<br/>CI/CD デプロイ用, SSH鍵]
  Ecapp[ecapp<br/>アプリ実行ユーザー, systemd 実行]
  Testrunner[testrunner<br/>テスト実行ユーザー]

  %% リソース
  Repo[Artifact / Repo<br/>ビルド成果物]
  TestDir[テスト配置]
  ProdDir[本番配置]
  Systemd[systemd ユニット]
  DB[PostgreSQL<br/>ecapp_test]
  Logs[test.log]

  %% CI
  CI[GitHub Actions<br/>SSH -> deploy]

  %% 関係（矢印は「操作 / 所有 / 影響」）
  CI -->|SSH deploy| Deploy
  Deploy -->|配置: /srv/ecapp/test| Repo
  Deploy -->|配置 & 所有権変更| TestDir
  Testrunner -->|実行テスト / スクリプト| TestDir
  Testrunner -->|systemctl restart<br/>限定 sudo| Systemd
  Systemd -->|runs as| Ecapp
  Ecapp -->|reads/writes| DB
  Testrunner -->|connects| DB
  Testrunner -->|writes logs| Logs
  Admin -->|管理・権限付与| Deploy
  Admin -->|管理・権限付与| Ecapp
  Admin -->|管理・権限付与| Testrunner
```