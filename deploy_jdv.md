JDVコンテナデプロイ手順
==============

## 当手順の前提や実施内容

* JBoss Data Virtualization（以下、JDV）コンテナをデプロイまたはアンデプロイする手順を説明する。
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

git cloneを実行したカレントディレクトリ配下にある、`./ocp-renovation/inventory/inventory_jdv`を必要に応じて修正する。
各パラメータについては[ocp_jdv](../../tree/release-3.9/roles/ocp_jdv)を参照すること。

## 設定ファイルの編集

[DB接続設定ファイル](../../blob/release-3.9/files/ocp_jdv/datasource.env)、および[Gitbucket接続設定ファイル](../../blob/release-3.9/files/ocp_jdv/.gitconfig)をfiles配下に配置しているため、DB接続先情報（接続URLやユーザアカウント）やgitの接続設定に変更がある場合は、これらのファイルを修正して配置する

## ansible playbookによるJDVデプロイ

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i ./inventory_jdv ./playbooks/ocp-jdv/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP *****************************************************************
10.248.152.221             : ok=34   changed=18   unreachable=0    failed=0 
```

## ansible playbookによるJDVのアンデプロイ

アンデプロイしたい場合は、inventory_jdvファイルの以下の変数を設定したうえで、デプロイのときと同様にansible-playbookコマンドを実行する。

- JDVをアンデプロイしたい場合：inventoryのocp_jdv_present変数に`false`を設定する。
