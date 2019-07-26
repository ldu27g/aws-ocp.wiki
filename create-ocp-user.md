OpenShiftユーザ作成手順
==============

## 当手順の前提や実施内容

* OpenShiftリソースのアクセス(OpenShift Webコンソール、OpenShift API実行、コンテナのデプロイ等)用にOpenShiftユーザを作成する。
* 作成したユーザに対してOpenShiftロールを付与し、権限設定を行う。

## Playbookの取得

以下のコマンドにてGitBucketからファイルをplaybook実行用ファイルを取得する。

* 実行コマンド
```
# git clone --branch release-3.9 http://10.205.147.211/itone/ocp-renovation.git
```

## inventoryファイルの編集

git cloneを実行したカレントディレクトリ配下にある、`./ocp-renovation/inventory/inventory_ocp_user`を必要に応じて修正する。
各パラメータについては[ocp_user](../../tree/release-3.9/roles/ocp_user)を参照すること。

## ansible playbookによるOpenShiftユーザ作成

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i ./inventory_ocp_user ./playbooks/ocp-user/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP *****************************************************************
10.248.152.221             : ok=34   changed=18   unreachable=0    failed=0 
```

## ansible playbookによるOpenShiftユーザの削除

OpenShiftユーザを削除する場合は、inventory_ocp_userファイルの以下の変数を設定したうえで、ansible-playbookコマンドを実行する。

    vars_ls_ocp_user:
      - username: "test1"
        password: "test1"
        state: "absent"       <----    absentに設定する
        local_role:
          - project: "jboss"
            role: "edit"
          - project: "default"
