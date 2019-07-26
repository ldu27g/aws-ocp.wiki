OpenShift構築ガイド
==============

### OpenShiftインストール
* [[OpenShiftインストール手順|ocp_install]]

### コンテナデプロイ
* [[Apache Kafka / Zookeeperコンテナデプロイ手順|deploy_kafka_zoo]]
* [[Zipkinコンテナデプロイ手順|deploy_zipkin]]
* [[JBoss Fuseコンテナデプロイ手順|deploy_fuse_eap]]
* [[JDVコンテナデプロイ手順|deploy_jdv]]
* [[JDS コンテナデプロイ手順|deploy_jds]]

### Jenkinsパイプライン構築

* [[JBoss Fuseビルドパイプライン作成・更新手順]]
* [[JDVビルドパイプライン作成・更新手順]]
* [[JDSビルドパイプライン作成・更新手順]]

### Bootstrapコンテナ構築

* [[事前準備|bootstrap_container_pre_setup]]
* [[registry|bootstrap_registry_setup]]
* [[Nginx|bootstrap_nginx_setup]]
* [[gitlab|bootstrap_gitlab_setup]]
* [[OCPインストール時設定|ocp_install_presetup]]


OpenShift利用ガイド
==============

### 管理者ガイド
* [[OpenShiftプロジェクト作成手順(コマンド)|create-ocp-project]]
* [[OpenShiftユーザ作成手順|create-ocp-user]]
* [[OpenShiftグループ作成手順|create-ocp-group]]

### 開発者ガイド
　　**OpenShift開発準備**
* [[OpenShift環境設定手順|setup-ocp-environment]]
* [[OpenShiftプロジェクト作成手順(Webコンソール)|create-ocp-console-project]]
* [[Git Secret作成手順|create-git-pull-secret]]
* [[OpenShift CLI取得手順　※必要な方のみ実施してください|get-ocp-cli]]

　　**Jboss Decision Managerデプロイ手順**
* [[kieserver S2iビルド手順（ソースコードからビルド）|deployment-kieserver-s2i]]

　　**Jboss Fuse on EAPデプロイ手順**
* [[Jboss Fuse on EAP s2iビルド手順（ソースコードからビルド）|depoyment-fuse-on-eap-s2i]]
* [[Jboss Fuse on EAP binaryビルド手順（warファイルからビルド）|deployment-fuse-binary]]


　　**Jboss Datavirtualizationデプロイ手順**
* [[Jboss Datavirtualization s2iビルド手順（ソースコードからビルド）|deployment-datavirtualization-s2i]]


　　**ビルドパイプライン手順**
* [[事前準備|jenkins_pipeline_pre_setup]]
* [[Jboss Fuse on EAP|build-pipeline-fuse-on-eap]]
* [[Jboss Datavirtualization|build-pipeline-datavirtualization]]
* [[Jboss Decision Manager|build-pipeline-kieserver]]


　　**OpenShift環境変数**
* [[OpenShift環境変数一覧|deploy-environment]]
