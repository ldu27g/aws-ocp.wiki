kafka/zookeeperデプロイ手順
==============

## 当手順の前提や実施内容

* ocp-infraの各ノードにkafka/zookeeperをデプロイまたはアンデプロイする。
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

git cloneを実行したカレントディレクトリ配下にある、`./ocp-renovation/inventory/inventory_kafka_zoo`を必要に応じて修正する。
各パラメータについては[ocp_kafka_zoo](../../tree/release-3.9/roles/ocp_kafka_zoo)を参照すること。

## ansible playbookによるKafka/Zookeeperデプロイ

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i ./inventory_kafka_zoo ./playbooks/ocp-kafka-zoo/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP **************************************************************************
ocp-master01.acom.local             : ok=40   changed=22   unreachable=0    failed=0
ocp-infra01.acom.local              : ok=6    changed=2    unreachable=0    failed=0
ocp-infra02.acom.local              : ok=6    changed=2    unreachable=0    failed=0
ocp-infra03.acom.local              : ok=6    changed=2    unreachable=0    failed=0
```

## ansible playbookによるKafka/Zookeeperのアンデプロイ

アンデプロイしたい場合は、inventory_kafka_zooファイルの以下の変数を設定したうえで、デプロイのときと同様にansible-playbookコマンドを実行する。

- kafkaをアンデプロイしたい場合：inventoryのocp_kafka_present変数に`false`を設定する。
- zookeeperをアンデプロイしたい場合：inventoryのocp_zoo_present変数に`false`を設定する。
- kafkaのデータディレクトリを削除したい場合：inventoryのkafka_data_dir_state変数に`absent`を設定する。
- zookeeperのデータディレクトリを削除したい場合：inventoryのzoo_data_dir_state変数に`absent`を設定する。
