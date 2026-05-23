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