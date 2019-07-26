# Jenkins Build Pipeline 利用手順

## 概要

当手順ではFuse on EAP（フロー制御）における、Jenkinsを使ったビルドパイプラインの利用方法について説明する。

## Fuse on EAPのS2Iビルド・デプロイ

### 1. OpenShiftの管理コンソールにログインする

* https://ocp-master.acom.co.jp:8443/console/project/＜ビルド用プロジェクト名＞/overview


### 2. Overview画面からJenkinsのURLにアクセスしてJenkinsの画面を開く

* https://jenkins-＜ビルド用プロジェクト名＞.riza.acom.co.jp


### 3. Login with OpenShiftボタンを選択し、OpenShiftのユーザ・パスワードでログインする

### 4. ジョブ一覧画面のjenkins-build-pipelineのリンクを選択する

- S2Iビルドを実行する場合
   - (1) ＜ビルドプロジェクト名＞-fuse-s2i-build-deploy/を選択する
   - (2) 左端のメニュー一覧のパラメータ付きビルドを選択する
   - (3) 以下のパラメータを入力し、ビルドボタンを押下してビルドを実行する
          - ARTIFACT_DIR：ビルド後のモジュールの配置場所（JBossコンテナ内のパス）
          - BUILDER_VERSION：アプリケーションビルドに利用するJBossベースイメージのバージョン（Nuxus内でバージョン管理している番号）
          - APP_NAME：アプリケーション名（ビルド名やデプロイ名等、OpenShift上のリソースを識別するために利用）
          - BUILD_PROJECT：ビルドを実行するプロジェクト名
          - BUILD_TEMPLATE_NAME：ビルドに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）
          - APP_VERSION：アプリケーションをバージョニングする際のバージョン番号
          - GIT_REPO：ビルド対象ソースコードがあるGitのリポジトリURL
          - DEPLOY_TEMPLATE_NAME：デプロイに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）
          - CONTEXT_DIR：ソースコードプロジェクト内でビルドのターゲットとするパス
          - HOSTNAME_HTTP：ビルドプロジェクト上で（結合テスト前の）テストをする際のURLのホスト名
          - MAVEN_ARGS_APPEND：S2Iの中でMavenビルドするときに必要なmvnコマンドのオプション（任意）
          - DEV_PROJECT：結合テスト実行するプロジェクト名
          - MAVEN_MIRROR_URL：S2Iの中でMavenビルドするときに依存ライブラリのミラーURL
          - GIT_REF：ビルド対象とするGitのソースコードブランチ名
          - IMAGE_STREAM_NAMESPACE：ビルドに利用するベースイメージのImageStreamの保持先プロジェクト名
          - GIT_SECRET：事前に作成済みのGitの認証情報名

- 結合テスト環境にデプロイする場合
   - (1) ＜ビルドプロジェクト名＞-fuse-deployを選択する
   - (2) 左端のメニュー一覧のパラメータ付きビルドを選択する
   - (3) 以下のパラメータを入力し、ビルドボタンを押下してビルドを実行する
          - DEPLOY_TEMPLATE_NAME：デプロイに利用するOpenShiftテンプレート名（ビルド用プロジェクト内で事前に登録済みのもの）
          - APP_NAME：アプリケーション名（ビルド名やデプロイ名等、OpenShift上のリソースを識別するために利用）
          - HOSTNAME_HTTP：ビルドプロジェクト上で（結合テスト前の）テストをする際のURLのホスト名（S2Iビルドで利用したアプリケーションのURLと違うURLとすること）
          - BUILD_PROJECT：ビルドを実行するプロジェクト名
          - DEV_PROJECT：結合テスト実行するプロジェクト名
          - APP_VERSION：アプリケーションをバージョニングする際のバージョン番号

- 結合テスト環境でBlue/Greenの切り替えを行う場合
※前提として別バージョンのアプリケーションが、前述のビルド・デプロイのジョブの中で事前に実施され、
　結合テスト環境に別バージョンのアプリケーションがデプロイ済みであること
  - (1) ＜ビルドプロジェクト名＞-switch-route-to-svcを選択する
  - (2) 左端のメニュー一覧のパラメータ付きビルドを選択する
  - (3) 以下のパラメータを入力し、ビルドボタンを押下してビルドを実行する
          - JENKINS_ADMIN_USER：Jenkinsアプリケーションとしての管理ユーザ名（OpenShiftログインユーザとは異なる）
          - CURRENT_APP_NAME：現在利用しているアプリケーション名
          - NEW_APP_NAME：切り替え後て利用したい新アプリケーション名
          - DEV_PROJECT：結合テスト実行するプロジェクト名

  - (4) 切り替え承認者がOpenShiftの管理コンソールにログインし、以下のURLにアクセスする
          - https://ocp-master.acom.co.jp:8443/console/project/＜ビルド用プロジェクト名＞/overview

  - (5) 左端メニューからBuilds -> Pielines -> を選択し、switch-route-to-svcの一時停止アイコンの下部にあるInput Required を選択する

  - (6) 承認するかどうかの選択肢が表示されているため、承認する場合は、切り替え承認者がYesボタンを押下する
