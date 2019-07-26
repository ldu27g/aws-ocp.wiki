JBoss Fuseコンテナデプロイ手順
==============

## 当手順の前提や実施内容

* JBoss Fuse（以下、Fuse）コンテナをデプロイまたはアンデプロイする手順を説明する。
* アンデプロイする場合、プロジェクトは残したまま、その配下にある各オブジェクトを削除する。
* デプロイ時、すでにオブジェクトが存在する場合は、当該処理をスキップする。
* OpenShiftとしてデプロイが正常終了するところまでの実施となるため、アプリケーションとしての稼動確認は別途、実施すること。

## Playbookの取得

以下のコマンドにてGitBucketからファイルをplaybook実行用ファイルを取得する。

* 実行コマンド
```
# git clone --branch release-3.9 http://10.205.147.211/itone/ocp-renovation.git
```


## inventoryファイルの編集

git cloneを実行したカレントディレクトリ配下にある、`./ocp-renovation/inventory/inventory_fuse_eap`を必要に応じて修正する。
各パラメータについては[ocp_fuse_eap](../../tree/release-3.9/roles/ocp_fuse_eap)を参照すること。

## アプリケーションバイナリの準備

[files/ocp_fuse_eap](../../tree/release-3.9/files/ocp_fuse_eap)ディレクトリにアプリケーションバイナリファイルを配置する（当該ディレクトリに配置したバイナリがバイナリビルドに利用される）。

## ansible playbookによるFuseデプロイ

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i ./inventory_fuse_eap ./playbooks/ocp-fuse-eap/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP *********************************************************
10.248.152.221             : ok=20   changed=9    unreachable=0    failed=0  
```

## ansible playbookによるFuseのアンデプロイ

アンデプロイしたい場合は、inventory_fuse_eapファイルの以下の変数を設定したうえで、デプロイのときと同様にansible-playbookコマンドを実行する。

- kafkaをアンデプロイしたい場合：inventoryのocp_fuse_eap_present変数に`false`を設定する。
