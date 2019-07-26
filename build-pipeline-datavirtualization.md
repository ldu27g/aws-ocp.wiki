# Data Virtualization ビルドパイプライン実行

## 概要

Jenkinsのビルドパイプラインを使って、Data Virtualizationに関する以下の手順を説明する

* ビルドプロジェクト上でのS2Iビルドを行う（自動テスト後、結合テスト環境へのプロモーションには承認が必要）
* プロモーションされたイメージを結合テスト環境にデプロイする

### 前提事項

- JDV用のSecretとServiceAccountが、事前に作成されていること
      - 既に作成済みの場合は、そのままビルド、デプロイ処理を行う
      - 未作成の場合、エラーメッセージを出力させた後、異常終了となる

### S2Iビルド（自動テスト/結合テスト環境へのプロモーション含む）

* 上述で作成したJenkinsのRouteのURLをクリックする。初回アクセス時のみ以下が出るため「Allow Selected Permissions」を押下する。

* ビルド用プロジェクト名と同じ名前のジョブディレクトリのリンクを選択する

![pipeline-jdv-1](pipeline-jdv-1.png)

* ジョブ一覧の中から「datavirt-build」を選択する

![pipeline-jdv-2](pipeline-jdv-2.png)

* 左上のメニューの「パラメータつきビルド」を選択する

![pipeline-jdv-3](pipeline-jdv-3.png)

* 以下のパラメータを入力する

![pipeline-jdv-4](pipeline-jdv-4.png)

![pipeline-jdv-5](pipeline-jdv-5.png)


|パラメータ名|説明|
|:----------|:----------|
|SOURCE_REPOSITORY_URL|ビルド対象ソースコードがあるGitのリポジトリURL|
|JENKINS_ADMIN_USER|結合テスト用プロジェクトへのイメージプロモーションが可能なJenkinsの管理ユーザ|
|BUSINESS_PRJ_NAME|案件名|
|BUILD_PROJECT|ビルドを実行するプロジェクト名|
|JDV_KEYSTORE_SECRET_NAME|JDVのキーストア情報を保持するSecret名|
|JDV_DS_SECRET_NAME|JDVのデータソース情報を保持するSecret名|
|BUILD_TEMPLATE_NAME|ビルドに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）|
|DEPLOY_TEMPLATE_NAME|デプロイに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）|
|JDV_SERVICE_ACCOUNT_NAME|JDVのサービスアカウント名|
|TEST_PHASE_NAME|現在のテストフェーズ名（イメージのタグ付けの際に使用する）|
|HOSTNAME_HTTP|JDVに接続する場合のURLのホスト名|
|CONTEXT_DIR|S2Iビルド時にビルドターゲットとするディレクトリ名|
|IMAGE_STREAM_TAG|ビルドに利用するベースイメージのタグ名|
|MAVEN_MIRROR_URL|S2Iの中でMavenビルドするときに依存ライブラリのミラーURL|
|DEV_PROJECT|結合テスト実行するプロジェクト名|
|APPLICATION_NAME|アプリケーション名（ビルド名やデプロイ名等、OpenShift上のリソースを識別するために利用）|
|IMAGE_STREAM_NAME|ビルドに利用するベースイメージ名|
|SOURCE_REPOSITORY_REF|ビルド対象とするGitのソースコードブランチ名|
|IMAGE_STREAM_NAMESPACE|ビルドに利用するベースイメージのImageStreamの保持先プロジェクト名|
|GIT_SECRET|事前に作成済みのGitの認証情報名|

* 入力後、最下部の「ビルド」ボタンを押下する


* ビルドプロジェクト内でのビルド・デプロイ→自動テストの後、結合テスト環境へのプロモーションで認証が必要となり処理が一時停止する

![pipeline-jdv-6](pipeline-jdv-6.png)

* OpenShiftの管理コンソールのビルド用プロジェクトの左端メニューのBuilds -> Pipelinesを選択する（承認可能な担当者が実施）

![pipeline-jdv-7](pipeline-jdv-7.png)

* 一時停止アイコンの下の「Input Required」を選択する（承認可能な担当者が実施）

![pipeline-jdv-8](pipeline-jdv-8.png)

* 承認可否の画面が表示されるため、承認可能な場合は「Yes」ボタンを押下する（承認可能な担当者が実施）

![pipeline-jdv-9](pipeline-jdv-9.png)

* 承認されるとパイプラインの処理が再開されるので最終的に「Success」が表示されることを確認する

![pipeline-jdv-10](pipeline-jdv-10.png)

### プロモーションされたイメージを結合テスト環境にデプロイする

* ジョブ一覧の中から「datavirt-deploy」を選択し、左上のメニューの「パラメータつきビルド」を選択する

![pipeline-jdv-deploy-1](pipeline-jdv-deploy-1.png)

* 以下のパラメータを入力し、最下部の「ビルド」ボタンを押下する

![pipeline-jdv-deploy-3](pipeline-jdv-deploy-3.png)

|パラメータ名|説明|
|:----------|:----------|
|DEPLOY_TEMPLATE_NAME|デプロイに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）|
|JDV_SERVICE_ACCOUNT_NAME|JDVのサービスアカウント名|
|BUSINESS_PRJ_NAME|案件名|
|TEST_PHASE_NAME|現在のテストフェーズ名（イメージのタグ付けの際に使用する）|
|HOSTNAME_HTTP|JDVに接続する場合のURLのホスト名|
|BUILD_PROJECT|ビルドを実行するプロジェクト名|
|JDV_KEYSTORE_SECRET_NAME|キーストア情報を保持するSecret名|
|JDV_DS_SECRET_NAME|JDVのデータソース情報を保持するSecret名|
|DEV_PROJECT|結合テスト実行するプロジェクト名|
|APPLICATION_NAME|アプリケーション名（ビルド名やデプロイ名等、OpenShift上のリソースを識別するために利用）|


* 最終的に「Success」が表示されることを確認する

![pipeline-jdv-deploy-4](pipeline-jdv-deploy-4.png)

* OpenShiftの管理コンソール上でPodが起動していることを確認する 

![pipeline-jdv-deploy-5](pipeline-jdv-deploy-5.png)
