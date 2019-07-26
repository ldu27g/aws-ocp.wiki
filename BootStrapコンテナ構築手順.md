# Bootstrapコンテナ構築手順メモ

## 概要

Bootstrapコンテナとして、以下を構築するための手順を説明する。

|コンテナ名|用途|
|:----------|:----------|
|Nginx|前提パッケージやOCP本体の各種rpmを配置、公開する|
|Gitlab|各種ソースコードや、OCP構築時に必要な各種設定ファイルを配置、公開する|
|Registry|Dockerコンテナイメージを配置、公開する|

## 前提

- 各Bootstrapコンテナはdocker-composeを使って構築を行う。
- ansible本体については、Nginxで公開されているリポジトリのRPMからyum installして構築する


## 構築手順

### Nginx（RPM公開用 Webサーバ）




### Gitlab（ソースコードおよび設定ファイル管理、公開用SCM）



### Registry（Dockerコンテナイメージ管理、公開用Registry）
