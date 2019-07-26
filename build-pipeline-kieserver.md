# Decision Manager のビルドパイプライン実行

## 概要

Jenkinsのビルドパイプラインを使って、Decision Manager（KieServer）に関する以下の手順を説明する

* ビルドプロジェクト上でのS2Iビルドを行う（自動テスト後、結合テスト環境へのプロモーションには承認が必要）
* プロモーションされたイメージを結合テスト環境にデプロイする

### S2Iビルド（自動テスト/結合テスト環境へのプロモーション含む）

* 上述で作成したJenkinsのRouteのURLをクリックする。初回アクセス時のみ以下が出るため「Allow Selected Permissions」を押下する。

* ビルド用プロジェクト名と同じ名前のジョブディレクトリのリンクを選択する

![pipeline-build-1](pipeline-build-1.png)

* ジョブ一覧の中から「kieserver-build」を選択する

![pipeline-build-2](pipeline-build-2.png)

* 左上のメニューの「パラメータつきビルド」を選択する

![pipeline-build-3](pipeline-build-3.png)

* 以下のパラメータを入力する

![pipeline-build-4](pipeline-build-4.png)

![pipeline-build-5](pipeline-build-5.png)

|パラメータ名|説明|
|:----------|:----------|
|KIE_SERVER_IMAGE_STREAM_NAME|ビルドに利用するベースイメージのImageStream名|
|SOURCE_REPOSITORY_URL|ビルド対象ソースコードがあるGitのリポジトリURL|
|JENKINS_ADMIN_USER|結合テスト用プロジェクトへのイメージプロモーションが可能なJenkinsの管理ユーザ|
|BUSINESS_PRJ_NAME|案件名|
|BUILD_PROJECT|ビルドを実行するプロジェクト名|
|BUILD_TEMPLATE_NAME|ビルドに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）|
|DEPLOY_TEMPLATE_NAME|デプロイに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）|
|TEST_PHASE_NAME|現在のテストフェーズ名（イメージのタグ付けの際に使用する）|
|CONTEXT_DIR|ビルド対象ディレクトリ|
|IMAGE_STREAM_TAG|アプリケーションビルドに利用するJBossベースイメージのバージョン（Nuxus内でバージョン管理している番号）|
|KIE_SERVER_HOSTNAME_HTTP|ビルドプロジェクト上で（結合テスト前の）テストをする際のURLのホスト名|
|MAVEN_MIRROR_URL|S2Iの中でMavenビルドするときに依存ライブラリのミラーURL|
|DEV_PROJECT|結合テスト実行するプロジェクト名|
|APPLICATION_NAME|アプリケーション名（ビルド名やデプロイ名等、OpenShift上のリソースを識別するために利用）|
|SOURCE_REPOSITORY_REF|ビルド対象とするGitのソースコードブランチ名|
|IMAGE_STREAM_NAMESPACE|ビルドに利用するベースイメージのImageStreamの保持先プロジェクト名|
|GIT_SECRET|事前に作成済みのGitの認証情報名|

* 入力後、最下部の「ビルド」ボタンを押下する


* ビルドプロジェクト内でのビルド・デプロイ→自動テストの後、結合テスト環境へのプロモーションで認証が必要となり処理が一時停止する

![pipeline-build-6](pipeline-build-6.png)

* OpenShiftの管理コンソールのビルド用プロジェクトの左端メニューのBuilds -> Pipelinesを選択する（承認可能な担当者が実施）

![pipeline-build-7](pipeline-build-7.png)

* 一時停止アイコンの下の「Input Required」を選択する（承認可能な担当者が実施）

![pipeline-build-8](pipeline-build-8.png)

* 承認可否の画面が表示されるため、承認可能な場合は「Yes」ボタンを押下する（承認可能な担当者が実施）

![pipeline-build-9](pipeline-build-9.png)

* 承認されるとパイプラインの処理が再開されるので最終的に「Success」が表示されることを確認する

![pipeline-build-10](pipeline-build-10.png)

### プロモーションされたイメージを結合テスト環境にデプロイする

* ジョブ一覧の中から「kieserver-deploy」を選択し、左上のメニューの「パラメータつきビルド」を選択する

![pipeline-deploy-1](pipeline-deploy-1.png)

* 以下のパラメータを入力し、最下部の「ビルド」ボタンを押下する

![pipeline-deploy-2](pipeline-deploy-2.png)

|パラメータ名|説明|
|:----------|:----------|
|DEPLOY_TEMPLATE_NAME|デプロイに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）|
|BUSINESS_PRJ_NAME|案件名|
|TEST_PHASE_NAME|現在のテストフェーズ名（イメージのタグ付けの際に使用する）|
|BUILD_PROJECT|ビルドを実行するプロジェクト名|
|KIE_SERVER_HOSTNAME_HTTP|ビルドプロジェクト上で（結合テスト前の）テストをする際のURLのホスト名|
|DEV_PROJECT|結合テスト実行するプロジェクト名|
|APPLICATION_NAME|アプリケーション名（ビルド名やデプロイ名等、OpenShift上のリソースを識別するために利用）|
|GIT_SECRET|事前に作成済みのGitの認証情報名|

* 最終的に「Success」が表示されることを確認する

![pipeline-deploy-3](pipeline-deploy-3.png)

* OpenShiftの管理コンソール上でPodが起動していることを確認する 

![pipeline-deploy-4](pipeline-deploy-4.png)
