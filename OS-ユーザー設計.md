## サーバー上のOSユーザーについて
サーバー上の各ユーザーの役割は以下の通り。

|ユーザー|役割|説明|備考|
|-|-|-|-|
|初期ユーザー|管理者| sudo 権限を持つ管理者アカウント|-|
|ecapp|アプリ実行|systemd でアプリを動かす専用ユーザー（SSH ログイン不可）|-|
|deploy|SSH ログイン・デプロイ|GitHub Actions から SSH で接続するユーザー|-|

## OSユーザー構成図
各OSユーザーの運用・関係図は以下の通り。

```mermaid
flowchart LR
  %% ユーザー定義
  Admin[admin<br/><初期管理者, sudo>]
  Deploy[deploy<br/><デプロイ用, SSH 可>]
  Ecapp[ecapp<br/><アプリ実行専用, SSH 不可>]

  %% 役割と操作の流れ
  Admin -->|サーバー管理・設定| ServerOps[サーバー設定 / パッケージ導入]
  Admin -->|権限付与| Deploy
  Admin -->|ディレクトリ作成・所有権設定| Ecapp

  Deploy -->|SSH <port 8022> で接続| Server[Ubuntu Server<br/><IP アドレス>]
  Deploy -->|アーティファクト配置 / 権限設定| DeployOps[配置: /home/ecapp/app]
  DeployOps -->|ファイル所有者を ecapp に変更| SetOwner[chown ecapp:ecapp]

  Server -->|systemd 起動要求| Systemd[systemd: ecapp.service]
  Systemd -->|実行ユーザー| Ecapp
  Ecapp -->|実行| App[Spring Boot アプリ<br/><プロセス>]
```