## サーバー上のOSユーザーについて
サーバー上の各ユーザーの役割は以下の通り。

|ユーザー|役割|説明|備考|
|-|-|-|-|
|初期ユーザー|サーバー管理者|パッケージ管理・ユーザー管理・ディレクトリ作成等を実施|sudo 権限を持つ|
|deploy|デプロイ用ユーザー|GitHub Actions から SSH 鍵での自動デプロイを実施|sudo は限定的に付与可|
|ecapp|本番アプリ実行ユーザー|systemd でアプリを実行|SSH ログイン不可|
|testrunner|テスト実行用ユーザー|統合テスト・ステージング検証|テスト用ディレクトリを保持|

## OSユーザー構成図
各OSユーザーの運用・関係図は以下の通り。

```mermaid
flowchart LR
  %% ユーザー定義
  Admin[初期ユーザー<br/>管理者, sudo]
  Deploy[deploy<br/>デプロイ用, SSH可, sudo]
  Ecapp[ecapp<br/>アプリ実行専用, SSH不可, not sudo]
  Testrunner[testrunner<br/>テスト実行ユーザー]

  %% 役割と操作の流れ
  Admin -->|パッケージ管理 ／ ユーザー管理 ／ ディレクトリ作成| Server
  Admin -->|権限付与| Deploy
  Admin -->|権限付与| Testrunner

  Deploy -->|SSHで接続| Server[Ubuntu Server]
  Server-->|アーティファクト配置| DeployOps[配置: /srv/ecapp/artifacts]
  DeployOps -->|配置 ＆ パーミッション変更| SetOwner1[配置: /srv/ecapp/prod]
  DeployOps -->|配置 ＆ パーミッション変更| SetOwner2[配置: /srv/ecapp/staging]
  DeployOps -->|配置 ＆ パーミッション変更| SetOwner3[配置: /srv/ecapp/test]
  Testrunner -->|テスト実行| SetOwner3[配置: /srv/ecapp/test]
  Testrunner -->|最終調整実行| SetOwner2[配置: /srv/ecapp/staging]

  Server -->|systemd 起動要求| Systemd[systemd: ecapp.service]
  Systemd -->|本番アプリ実行ユーザー| Ecapp
  Ecapp -->|実行| SetOwner1[配置: /srv/ecapp/prod]
```