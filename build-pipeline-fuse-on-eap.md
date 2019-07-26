# Fuse on EAP のビルドパイプライン実行

## 概要

Jenkinsのビルドパイプラインを使って、Fuse on EAPに関する以下の手順を説明する

* ビルドプロジェクト上でのS2Iビルドおよびデプロイ、自動テスト（テスト後、結合テスト環境へのプロモーションには承認が必要）
* プロモーションされたイメージを結合テスト環境にデプロイする
* 結合テスト環境でのRouteの参照先サービスの切り替え（Blue/Greenの切り替え）

### S2Iビルド・デプロイ（自動テスト/結合テスト環境へのプロモーション含む）

* 上述で作成したJenkinsのRouteのURLをクリックする。初回アクセス時のみ以下が出るため「Allow Selected Permissions」を押下する。

![pipeline-1](pipeline-1.png)

* ビルド用プロジェクト名と同じ名前のジョブディレクトリのリンクを選択する

![pipeline-2](pipeline-2.png)

* ジョブ一覧の中から「fuse-build」を選択する

![pipeline-3](pipeline-3.png)

* 左上のメニューの「パラメータつきビルド」を選択する

![pipeline-4](pipeline-4.png)

* 以下のパラメータを入力する

![jenkins-param-s2i-1](jenkins-param-s2i-1.png)

![jenkins-param-s2i-2](jenkins-param-s2i-2.png)

|パラメータ名|説明|
|:----------|:----------|
|ARTIFACT_DIR|ビルド後のモジュールの配置場所（JBossコンテナ内のパス）|
|BUILDER_VERSION|アプリケーションビルドに利用するJBossベースイメージのバージョン（Nuxus内でバージョン管理している番号）|
|JENKINS_ADMIN_USER|結合テスト用プロジェクトへのイメージプロモーションが可能なJenkinsの管理ユーザ|
|BUSINESS_PRJ_NAME|案件名|
|APP_NAME|アプリケーション名（ビルド名やデプロイ名等、OpenShift上のリソースを識別するために利用）|
|BUILD_PROJECT|ビルドを実行するプロジェクト名|
|BUILD_TEMPLATE_NAME|ビルドに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）|
|APP_VERSION|アプリケーションをバージョニングする際のバージョン番号|
|GIT_REPO|ビルド対象ソースコードがあるGitのリポジトリURL|
|DEPLOY_TEMPLATE_NAME|デプロイに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）|
|TEST_PHASE_NAME|現在のテストフェーズ名（イメージのタグ付けの際に使用する）|
|CONTEXT_DIR|ソースコードプロジェクト内でビルドのターゲットとするパス|
|HOSTNAME_HTTP|ビルドプロジェクト上で（結合テスト前の）テストをする際のURLのホスト名|
|MAVEN_ARGS_APPEND|S2Iの中でMavenビルドするときに必要なmvnコマンドのオプション|
|DEV_PROJECT|結合テスト実行するプロジェクト名|
|MAVEN_MIRROR_URL|S2Iの中でMavenビルドするときに依存ライブラリのミラーURL|
|GIT_REF|ビルド対象とするGitのソースコードブランチ名|
|IMAGE_STREAM_NAMESPACE|ビルドに利用するベースイメージのImageStreamの保持先プロジェクト名|
|GIT_SECRET|事前に作成済みのGitの認証情報名|

* 入力後、最下部の「ビルド」ボタンを押下する

* ビルドプロジェクト内でのビルド・デプロイ→自動テストの後、結合テスト環境へのプロモーションで認証が必要となり処理が一時停止する

![pipeline-7](pipeline-7.png)

* OpenShiftの管理コンソールのビルド用プロジェクトの左端メニューのBuilds -> Pipelinesを選択する（承認可能な担当者が実施）

![pipeline-8](pipeline-8.png)

* 一時停止アイコンの下の「Input Required」を選択する（承認可能な担当者が実施）
![pipeline-9](pipeline-9.png)

* 承認可否の画面が表示されるため、承認可能な場合は「Yes」ボタンを押下する（承認可能な担当者が実施）

![pipeline-10](pipeline-10.png)

* 承認されるとパイプラインの処理が再開されるので最終的に「Success」が表示されることを確認する

![pipeline-11](pipeline-11.png)

### プロモーションされたイメージを結合テスト環境にデプロイする

* ジョブ一覧の中から「fuse-deploy」を選択し、左上のメニューの「パラメータつきビルド」を選択する

![deploy-dev-01](deploy-dev-01.png)

* 以下のパラメータを入力し、最下部の「ビルド」ボタンを押下する

![jenkins-param-deploy-1](jenkins-param-deploy-1.png)

|パラメータ名|説明|
|:----------|:----------|
|DEPLOY_TEMPLATE_NAME|デプロイに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）|
|BUSINESS_PRJ_NAME|案件名|
|TEST_PHASE_NAME|現在のテストフェーズ名（イメージのタグ付けの際に使用する）|
|APP_NAME|アプリケーション名（ビルド名やデプロイ名等、OpenShift上のリソースを識別するために利用）|
|HOSTNAME_HTTP|アプリケーションにアクセスする際のURLでホスト名となる部分|
|BUILD_PROJECT|ビルドを実行するプロジェクト名|
|DEV_PROJECT|結合テスト実行するプロジェクト名|


* 最終的に「Success」が表示されることを確認する

![deploy-dev-03](deploy-dev-03.png)

* OpenShiftの管理コンソール上でPodが起動していることを確認する 

![deploy-dev-04](deploy-dev-04.png)

### 結合テスト環境のRouteの参照先サービス切替（Blue/Greenの切替）

上述の手順にて、新旧のアプリが結合テスト環境にプロモーション済みおよびデプロイ済みであることを前提とする。

* 新旧のアプリケーションが結合テスト用プロジェクトで稼動していることを確認する

![switch-svc-1](switch-svc-1.png)

* それぞれのRouteが存在し、サービスがそれぞれ異なることを確認する

![switch-svc-4](switch-svc-4.png)

* ジョブ一覧の中から「switch-route-to-svc」を選択し、左上のメニューの「パラメータつきビルド」を選択する

![switch-svc-2](switch-svc-2.png)

* 以下のパラメータを入力し、最下部の「ビルド」ボタンを押下する

![jenkins-param-switch-1](jenkins-param-switch-1.png)

|パラメータ名|説明|
|:----------|:----------|
|TARGET_ROUTE_NAME|切り替え対象となるRouteの名前|
|JENKINS_ADMIN_USER|サービスの切り替え承認を行うためのJenkinsの管理ユーザ|
|CURRENT_SVC_NAME|Routeが現在アクセスを割り振っているサービス名|
|NEW_SVC_NAME|新しいリクエスト先として設定したいサービス名|
|DEV_PROJECT|結合テスト実行するプロジェクト名|

* ビルドプロジェクト内で、サービスの切り替えに認証が必要となり、処理が一時停止する

![switch-svc-5](switch-svc-5.png)

* OpenShiftの管理コンソールのビルド用プロジェクトの左端メニューのBuilds -> Pipelinesを選択する（承認可能な担当者が実施）

![switch-svc-6](switch-svc-6.png)

* 一時停止アイコンの下の「Input Required」を選択する（承認可能な担当者が実施）

![switch-svc-9](switch-svc-9.png)

* 承認されるとパイプラインの処理が再開されるので最終的に「Success」が表示されることを確認する

![switch-svc-7](switch-svc-7.png)

* Routeが参照しているサービスが切り替わっていることを確認する

![switch-svc-8](switch-svc-8.png)
