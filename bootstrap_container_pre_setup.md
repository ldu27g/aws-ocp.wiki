# Bootstrapコンテナ構築の事前準備

## 概要

Bootstrapコンテナ構築に必要な事前準備について説明する。

## 前提

### 構築対象一覧

- Bootstrapコンテナとして、以下を構築する。

|コンテナ名|用途|
|:----------|:----------|
|registry|Dockerコンテナイメージを配置、公開する|
|nginx|前提パッケージやOCP本体の各種rpmを配置、公開する|
|gitlab|各種ソースコードや、OCP構築時に必要な各種設定ファイルを配置、公開する|


- 各Bootstrapコンテナはdocker-composeを使って構築を行う。
- Registryコンテナ自身は初回のみ既存Registry（Nexus）から取得したregistryイメージをもとに起動する
- Registryコンテナ以外のコンテナは、registry内に保持したイメージから起動する
- ansible本体については、Nginxで公開されているリポジトリのRPMからyum installして構築する

## 事前準備

### 既存Gitリポジトリ（gitbucket）からのファイル取得

既存Gitリポジトリ（gitbucket）から、Bootstrapコンテナ構築に必要なファイルを取得する。

```
# git clone 実行時、Gitのユーザ、パスワードを入力する
git clone -b release-3.11 http://10.205.147.211/itone/ocp-renovation.git

# git clone後、中身の確認
cd ./bootstrap

ls -la
合計 4
drwxr-xr-x.  2 root root   59  3月 29 19:06 common 　　←共通系ファイル
drwxr-xr-x.  5 root root   71  3月 29 19:21 gitlab 　　←gitlab構築用
drwxr-xr-x.  4 root root   86  3月 29 19:20 nginx　　←nginx構築用
drwxr-xr-x.  3 root root   93  3月 29 19:35 registry　　←registry構築用
```

### docker-composeの配置

既存Gitリポジトリにあるdocker-composeモジュールを、Bootstrapコンテナを稼動させる各ホストに配置する。配置先は/usr/binディレクトリ直下とする。また、実行権限を付与しておく。

```
cp ./common/docker-compose /usr/bin
chmod 755 /usr/bin/docker-compose
```

### dockerの設定

dockerを利用する各ノードの[/etc/sysconfig/docker](http://10.248.152.169:8080/itone_shida_1/ocp-renovation/blob/release-3.11/bootstrap/common/docker)ファイルにて、非セキュアなdocker pull/pushを許可する設定を行う。以下、必要な箇所のみ抜粋する。＜Registryが稼動しているホスト＞には実際の値を入れること。

```
INSECURE_REGISTRY='--insecure-registry ＜Registryが稼動しているホスト＞:5000'
```
