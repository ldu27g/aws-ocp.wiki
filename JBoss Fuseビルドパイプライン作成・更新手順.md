JBoss Fuseビルドパイプライン作成・更新手順
=======================================

## 当手順の前提や実施内容

* JBoss Fuseコンテナビルドパイプラインについて作成・更新、および削除する手順を説明する。
* 初回実行時は新規作成され、それ以降は既存のパイプラインジョブの更新となる。
* inventoryでフラグを定義することで、「作成・更新」するか、または「削除」するかが選択可能である。
* Jenkinsのビルドパイプラインジョブの作成・更新、および削除が目的であり、ジョブの実行自体は当手順で行わない。

## Playbookの取得

以下のコマンドにてGitBucketからファイルをplaybook実行用ファイルを取得する。

* 実行コマンド
```
# git clone --branch release-3.11 http://10.205.147.211/itone/ocp-renovation.git
```

## inventoryファイルの編集

git cloneを実行したカレントディレクトリ配下にある、`./ocp-renovation/inventory/inventory_fuse_build_pipeline`を必要に応じて修正する。
各パラメータについては[ocp_fuse_build_pipeline](../../tree/release-3.11/roles/ocp_fuse_build_pipeline)を参照すること。

※inventoryで設定した値が、そのままJenkinsのビルド実行時のパラメータとなる（画面の入力パラメータがデフォルトで入った状態となる）。

## ansible playbookによるFuseビルドパイプライン作成・更新

以下のコマンドでansible-playbookを実行する。

* 実行コマンド
```
# cd ./ocp-renovation
# ansible-playbook -i ./inventory/inventory_fuse_build_pipeline ./playbooks/ocp-fuse-build-pipeline/site.yml
```

* 実行結果サンプル
以下のように失敗せずに成功していることを確認する。
```
PLAY RECAP ******************************************************************
ocp-master01.acom.co.jp    : ok=6    changed=2    unreachable=0    failed=0
```

## ansible playbookによるFuseビルドパイプライン削除

ビルドパイプラインを削除したい場合は、inventory_fuse_build_pipelineファイルの以下の変数を設定したうえで、作成・更新のときと同様にansible-playbookコマンドを実行する。

- inventoryのfuse_pipeline_present変数に`false`を設定する。
- 上記変数を`false`に設定した状態で、削除したいビルドパイプライン名を`fuse_pipeline_delete_lis`変数にリスト形式で記載する。
```
    fuse_pipeline_delete_list:
      - fuse-build
      - fuse-deploy
      - switch-route-to-svc
```
