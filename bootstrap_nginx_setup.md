# Nginxコンテナ構築手順

## 概要

OCPインストールに必要なRPMを公開するためのWebサーバとしてNginxを構築する。

## 構築手順

### RPMファイルの事前取り込み

初期構築時、RPMファイルを既存のRPM公開サーバ（Nexus）から取得する。

./nginxディレクトリ内にある[download_rpm.sh ](http://10.248.152.169:8080/itone_shida_1/ocp-renovation/blob/release-3.11/bootstrap/nginx/download_rpm.sh)を実行して、RPMファイルのダウンロードを行う（取得対象RPMは＜リポジトリ名＞.listに記載のRPM一覧に記載されているもの）。

```
### 引数にリポジトリ名を指定してシェルを実行する
cd ./nginx

# wgetコマンドを使うためのパッケージインストール
yum -y install wget

# rhel-7-server-ose-3.11-rpmsリポジトリからRPMファイル取得
./download_rpm.sh rhel-7-server-ose-3.11-rpms

# rhel-7-server-ansible-2.6-rpmsリポジトリからRPMファイル取得
./download_rpm.sh rhel-7-server-ansible-2.6-rpms

# rhel-7-server-extras-rpmsリポジトリからRPMファイル取得
./download_rpm.sh rhel-7-server-extras-rpms

# rhel-7-server-rpmsリポジトリからRPMファイル取得
./download_rpm.sh rhel-7-server-rpms
```

### Nginxコンテナの起動

./nginxディレクトリ内にある[docker-compose.yaml](http://10.248.152.169:8080/itone_shida_1/ocp-renovation/blob/release-3.11/bootstrap/nginx/docker-compose.yaml)の設定を使ってNginxコンテナを起動する

```
docker-compose -f docker-compose.yaml up -d
```

### ブラウザからの参照確認

ブラウザから以下のURLにアクセスして、ディレクトリおよびその配下にrpmがあることを確認する。

  - http://＜Nginxが稼動しているホスト＞:9080/rhel-7-server-ansible-2.6-rpms/Packages/
  - http://＜Nginxが稼動しているホスト＞:9080/rhel-7-server-extras-rpms/Packages/
  - http://＜Nginxが稼動しているホスト＞:9080/rhel-7-server-ose-3.11-rpms/Packages/
  - http://＜Nginxが稼動しているホスト＞:9080/rhel-7-server-rpms/Packages/
