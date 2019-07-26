JDSコンテナデプロイ手順
==============

## 当手順の前提や実施内容

* JBoss Decision Server（以下、JDS）コンテナをデプロイまたはアンデプロイする手順を説明する。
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

git cloneを実行したカレントディレクトリ配下にある、`./ocp-renovation/inventory/inventory_jds`を必要に応じて修正する。
各パラメータについては[ocp_jds](../../tree/release-3.9/roles/ocp_jds)を参照すること。

## アプリケーションバイナリの準備

[files/ocp_jds](http://10.248.152.169:8080/itone_shida_1/ocp-renovation/tree/release-3.9/files/ocp_jds)ディレクトリにアプリケーションバイナリファイルを配置する（当該ディレクトリに配置したバイナリがバイナリビルドに利用される）。


## ansible playbookによるJDSデプロイ

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i ./inventory_jds ./playbooks/ocp-jds/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP *****************************************************************
10.248.152.221             : ok=34   changed=18   unreachable=0    failed=0 
```

## ansible playbookによるJDSのアンデプロイ

アンデプロイしたい場合は、inventory_jdsファイルの以下の変数を設定したうえで、デプロイのときと同様にansible-playbookコマンドを実行する。

- JDSをアンデプロイしたい場合：inventoryのocp_jds_present変数に`false`を設定する。
