OpenShiftインストール手順
==============

## 当手順の前提や実施内容

* 仮想マシンを作成する。
* 各仮想マシンに対して、OS設定を行う。
* OpenShiftをインストールする。
* OpenShiftユーザー作成（パスワード設定、ロール付与を含む）する。
* IP-failoverの設定を行う。
* Docker Registryの設定を行う。
* fluentdの設定を行う。
* Prometheusの設定を行う。
* grafanaの設定を行う。
* Elasticsearchの設定を行う。

## OpenShift Ansible Playbookの取得

以下のコマンドにて「openshift-ansible」パッケージをインストールする。

* 実行コマンド
```
# yum install -y openshift-ansible
```

以下のコマンドにてGitBucketからplaybook実行用ファイルを取得し、openshift-ansibleディレクトリへのシンボリックリンクを作成する。

* 実行コマンド
```
# git clone http://10.205.147.211/itone/ocp-renovation.git --depth 1 -b release-3.11
# ln -s /usr/share/ansible/openshift-ansible ./ocp-renovation/playbooks/
```

## inventoryファイルの編集

git cloneを実行したカレントディレクトリ配下にある、`./ocp-renovation/inventory`配下のinventoryファイルを必要に応じて修正する。<br>※変数の設定方法はリンク先を参照
* [inventory_nx_vm_clone](../../tree/release-3.9/playbooks/ocp-nutanix)
* [inventory_ls_ocp_os](../../tree/release-3.9/playbooks/ls-ocp-os)
* [inventory_ls_ocp_os_lb](../../tree/release-3.9/playbooks/ls-ocp-os-lb)
* acom_inventory
* [inventory_ocp_user](../../tree/release-3.9/playbooks/ocp-user)
* [inventory_ipfailover](../../tree/release-3.9/playbooks/ocp-ipfailover)
* [inventory_docker_registry](../../tree/release-3.9/playbooks/ocp-docker-registry)
* [inventory_fluentd](../../tree/release-3.9/playbooks/ocp-fluentd)
* [inventory_promeheus](../../tree/release-3.9/playbooks/ocp-prometheus)
* [inventory_grafana](../../tree/release-3.9/playbooks/ocp-grafana)
* [inventory_elasticsearch](../../tree/release-3.9/playbooks/ocp-elasticsearch)


# OpenShift環境の構築(一括実行)

OpenShiftを一括でインストールする場合は以下の手順を実施する。

* 実行コマンド
```
# cd ./ocp-renovation
# sh deploy_openshift_cluster.sh
```

* 実行結果
```
PLAY RECAP ******************************************************************
ocp-infra01.acom.local     : ok=2    changed=1    unreachable=0    failed=0   
ocp-master01.acom.local    : ok=8    changed=5    unreachable=0    failed=0
```

# OpenShift環境の構築(個別実行)

OpenShiftをコンポーネント単位で個別にインストールする場合は以下の手順を実施する。


## ansible playbookによる仮想マシン作成

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/inventory_nx_vm_clone playbooks/ocp-nutanix/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
localhost                  : ok=26   changed=8    unreachable=0    failed=0
```

## ansible playbookによるOS設定

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/inventory_ls_ocp_os playbooks/ls-ocp-os/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
10.248.152.230             : ok=42   changed=26   unreachable=0    failed=0   
10.248.152.231             : ok=47   changed=28   unreachable=0    failed=0
```

## ansible playbookによるOS設定（ロードバランサー）

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/inventory_ls_ocp_os_lb playbooks/ls-ocp-os-lb/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
10.248.152.230             : ok=15   changed=13   unreachable=0    failed=0
```

## ansible playbookによるOpenShiftインストール

1.以下のコマンドでansible-playbookを実行する。(OpenShiftのインストール事前設定)

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/acom_inventory playbooks/openshift-ansible/playbooks/prerequisites.yml 
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
ocp-infra01.acom.local     : ok=2    changed=1    unreachable=0    failed=0   
ocp-master01.acom.local    : ok=8    changed=5    unreachable=0    failed=0
```


2.以下のコマンドでansible-playbookを実行する。(OpenShiftのインストール)

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/acom_inventory playbooks/openshift-ansible/playbooks/deploy_cluster.yml 
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
ocp-infra01.acom.local     : ok=2    changed=1    unreachable=0    failed=0   
ocp-master01.acom.local    : ok=8    changed=5    unreachable=0    failed=0
```


3以下のコマンドでansible-playbookを実行する。(grafanaのデプロイ)

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/acom_inventory playbooks/openshift-ansible/playbooks/openshift-grafana/config.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
ocp-infra01.acom.local     : ok=2    changed=1    unreachable=0    failed=0   
ocp-master01.acom.local    : ok=8    changed=5    unreachable=0    failed=0
```

## ansible playbookによるOpenShiftユーザー作成

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/inventory_ocp_user playbooks/ocp-user/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
ocp-master01               : ok=15   changed=5    unreachable=0    failed=0   
ocp-master02               : ok=2    changed=1    unreachable=0    failed=0   
ocp-master03               : ok=2    changed=1    unreachable=0    failed=0
```

## ansible playbookによるIP-failover設定

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/inventory_ipfailover playbooks/ocp-ipfailover/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
ocp-master01.acom.local    : ok=5    changed=1    unreachable=0    failed=0
```


## ansible playbookによるDocker Registry設定

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/inventory_docker_registry playbooks/ocp-docker-registry/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
ocp-infra01.acom.local     : ok=2    changed=1    unreachable=0    failed=0   
ocp-master01.acom.local    : ok=8    changed=5    unreachable=0    failed=0
```

## ansible playbookによるfluentd設定

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/inventory_fluentd playbooks/ocp-fluentd/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
ocp-master01.acom.local    : ok=5    changed=1    unreachable=0    failed=0
```

## ansible playbookによるprometheus設定

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/inventory_prometheus playbooks/ocp-prometheus/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
ocp-master01.acom.local    : ok=5    changed=1    unreachable=0    failed=0
```


## ansible playbookによるgrafana設定

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/inventory_grafanas playbooks/ocp-grafana/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
ocp-master01.acom.local    : ok=5    changed=1    unreachable=0    failed=0
```


## ansible playbookによるElasticsearch設定

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i inventory/inventory_elasticsearch playbooks/ocp-elasticsearch/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
ocp-infra01.acom.local     : ok=2    changed=1    unreachable=0    failed=0   
ocp-infra02.acom.local     : ok=2    changed=1    unreachable=0    failed=0   
ocp-infra03.acom.local     : ok=2    changed=1    unreachable=0    failed=0   
ocp-master01.acom.local    : ok=22   changed=16   unreachable=0    failed=0
```

以上
