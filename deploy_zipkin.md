Zipkinデプロイ手順
==============

## 当手順の前提や実施内容

* ocp-infraの各ノードにzipkinをデプロイまたはアンデプロイする。
* アンデプロイの場合、プロジェクトは残したまま、その配下にある各オブジェクトを削除する。
* デプロイ時、すでにオブジェクトが存在する場合は、当該処理をスキップする。
* zipkinのバックエンドストレージとしてelasticsearchを利用するため、それがすでに稼動していることが前提となる。
* OpenShiftとしてデプロイが正常終了するところまでの実施となるため、アプリケーションとしての稼動確認は必要に応じて実施すること。

## Playbookの取得

以下のコマンドにてGitBucketからファイルをplaybook実行用ファイルを取得する。

* 実行コマンド
```
# git clone --branch release-3.9 http://10.205.147.211/itone/ocp-renovation.git
```


## inventoryファイルの編集

git cloneを実行したカレントディレクトリ配下にある、`./ocp-renovation/inventory/inventory_zipkin`を必要に応じて修正する。
各パラメータについては[ocp_zipkin](../../tree/release-3.9/roles/ocp_zipkin)を参照すること。

## ansible playbookによるzipkinデプロイ

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i ./inventory_zipkin ./playbooks/ocp-zipkin/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP **************************************************************************
ocp-master01.acom.local             : ok=19   changed=10   unreachable=0    failed=0
```


## ansible playbookによるzipkinのアンデプロイ

アンデプロイしたい場合は、inventory_zipkinファイルの以下の変数を設定したうえで、デプロイのときと同様にansible-playbookコマンドを実行する。

- zipkinをアンデプロイしたい場合：inventoryのocp_zipkin_present変数に`false`を設定する。
