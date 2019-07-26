# Registryコンテナ構築手順

## 概要

OCPで利用するためのコンテナイメージを管理、公開するためのRegistryを構築する。

## 構築手順

### Registryコンテナの起動

[./registry/docker-compose.yaml](http://10.248.152.169:8080/itone_shida_1/ocp-renovation/blob/release-3.11/bootstrap/registry/docker-compose.yaml)の設定を使ってregistryコンテナを起動する。なお、Registry自身は初回のみ、既存Registry（Nexus）から取得したイメージをもとに起動する。

```
cd ./registry
docker-compose -f docker-compose.yaml up -d
```

### 既存Registry（Nexus）からのイメージ取り込み

初期構築時、既存Registry（Nexus）からイメージを取得する。

./registryディレクトリ内にある[import_image.sh](http://10.248.152.169:8080/itone_shida_1/ocp-renovation/blob/release-3.11/bootstrap/registry/import_image.sh)を実行して、Registry間のイメージコピーを行う。（取得対象イメージは[docker-image.list](http://10.248.152.169:8080/itone_shida_1/ocp-renovation/blob/release-3.11/bootstrap/registry/docker-image.list)に記載のもの）

```
# イメージコピーのためのskopeoパッケージのインストール
yum -y install skopeo

./registry/import_image.sh
```
