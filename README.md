# Docker と Nginx によるWebサーバー構築

Docker Compose で Nginx コンテナを起動し、ローカルPCと Azure VM の両方で静的なHTMLを配信できるようにした学習用リポジトリです。

## 概要

ポートフォリオサイトをブラウザで表示させることを目標に、クラウド、コンテナ、Webサーバー、デプロイの4つの領域を実際に手を動かして学びました。

このリポジトリは、Webサーバーの仕組みを理解するための学習環境です。Docker と Nginx を使った構成をローカルPCと Azure VM 上に作り、HTMLが配信されるまでの流れを確認しました。本番のポートフォリオサイトは GitHub Pages で公開しており、そちらでは Docker と Nginx は使っていません。

## 構成図

ブラウザから localhost の8080番ポートにアクセスすると、Docker がその通信をコンテナ内の80番ポートに転送し、Nginx が html フォルダの index.html を返します。

ファイルは、Docker の設定を書いた docker-compose.yml、Nginx の設定を書いた conf/default.conf、配信するHTMLの html/index.html の3つです。

## 使用技術

- Azure VM（Linux）
- Docker / Docker Compose
- Nginx
- VS Code（Remote SSH 拡張機能）
- GitHub / GitHub Pages

## 構築手順

ローカル環境では、次のコマンドでコンテナを起動し、ブラウザで localhost:8080 を開いて表示を確認しました。

```
git clone https://github.com/syo-go5530/nginx-docker-portfolio.git
cd nginx-docker-portfolio
docker compose up -d
```

Azure VM では、Azure Portal で Linux VM を作成し、SSHキーペアを生成して秘密鍵をローカルに保存しました。VS Code の Remote SSH 拡張機能で VM に接続し、VM 内に Docker をインストールしたうえで、ローカルと同じ手順で Nginx コンテナを起動しています。

docker-compose.yml では、nginx:latest イメージを使い、ホスト側の8080番をコンテナの80番に転送しています。volumes で html フォルダと conf フォルダをコンテナ内に同期し、restart: always で停止時に自動で再起動するようにしました。

conf/default.conf では、root で HTML の置き場所を /usr/share/nginx/html に指定し、location ブロックに try_files を書いてファイルの探し方を決めています。あわせて、X-Frame-Options、X-Content-Type-Options、X-XSS-Protection の3つのセキュリティヘッダーを追加しました。

## 動作確認

ブラウザで localhost:8080 を開き、index.html が表示されることを確認しました。try_files を追加したあとは、存在しないURLにアクセスすると404が返ることも確認しています。

## 工夫した点

Nginx の設定に、クリックジャッキングやファイル種別の偽装を防ぐセキュリティヘッダーを追加しました。静的なページでも、公開する以上は最低限の対策を入れておくべきだと考えたためです。

docker-compose.yml には restart: always を設定し、コンテナが停止しても自動で復旧するようにしました。また、volumes でホスト側の html フォルダと conf フォルダをコンテナに同期しているので、HTMLや設定を書き換えたときにイメージを作り直す必要がありません。

## 苦労した点と解決方法

### 80番ポートの競合

Nginx コンテナを起動しようとしたところ、Azure VM ですでに80番ポートが使われていてエラーになりました。1つのポートは1つのプロセスしか使えないため、OS側が80番を使っている状態ではコンテナに割り当てられません。

docker-compose.yml のポート設定を80番から8080番に変更して競合を回避しました。ポートの使用状況は ss -tlnp で確認できます。なお、8080番は開発やテスト向けの使い方で、Azure VM を外部に公開する場合は NSG（ネットワークセキュリティグループ）の設定も必要になります。

### HTMLの置き場所と Nginx の root パスのずれ

ブラウザでアクセスしても、HTMLが表示されず404エラーや空白になりました。Nginx の root が指しているコンテナ内のパスと、実際にHTMLを置いた場所が一致していなかったことが原因です。

docker-compose.yml の volumes でHTMLフォルダのパスを正しく指定し直して解決しました。volumes はホスト側のパスとコンテナ内のパスの対応を決める設定で、ここがずれるとコンテナ内の Nginx からはHTMLファイルが見えないことを理解しました。

### 存在しないURLで404が正しく返らない

存在しないURLにアクセスしても、404エラーページが正しく返されませんでした。location ブロックに try_files を書いておらず、ファイルが見つからないときの動きを設定で明示していなかったことが原因です。

location ブロックに try_files を追加し、ファイル、ディレクトリの順に探して、どちらもなければ404を返すようにして解決しました。設定ファイルは書いていない部分がデフォルトの動きに任されるので、意図した動きは明示的に書くことが大切だと学びました。
