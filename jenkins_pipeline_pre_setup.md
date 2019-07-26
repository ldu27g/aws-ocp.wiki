# Jenkins Build Pipeline 利用の事前準備

## 概要

事前準備として、以下を実施する。なお、以下は初回のみ実施すること（すでに作成済みであれば対応不要）。

### 必要なプロジェクトの作成

- OCPの管理コンソールにログインし、メニュー右上の「 + Create Project 」 ボタンを押下する

![create-prj-1](create-prj-1.png)


- Name欄に任意プロジェクト名を入力して、「 Create 」　ボタンを押下してプロジェクトを作成する
  - このとき、「ビルド用プロジェクト」および「結合テスト用プロジェクト」をそれぞれ作成すること 
      - 例）　ビルド用プロジェクト名： fuse-build　結合テスト用プロジェクト名：dev-it

### Gitから必要なファイルの取得

OCPおよびGitのサーバ双方にアクセス可能なサーバにログインし、以下のコマンドで必要なファイルを取得する。

```
# git clone 実行時、Gitのユーザ、パスワードを入力する
git clone http://10.205.147.211/itone/ocp_pipeline.git

# git clone後、中身の確認
cd ocp_pipeline/jenkins_build_pipeline/

ls -la
合計 0
drwxr-xr-x. 2 root root  58  3月  6 09:12 common　　 ←共通系のファイル配置
drwxr-xr-x. 4 root root 166  3月  6 09:26 datavirt　　 ←Data Virtualization用ファイル配置場所
drwxr-xr-x. 3 root root 144  3月  6 09:04 fuse_eap　  ←Fuse on EAP用ファイル配置場所
drwxr-xr-x. 3 root root 155  3月  6 09:04 kieserver　　←Decison Server用ファイル配置場所

```

### S2Iビルドに使用するソースコードリポジトリ取得用認証情報の登録

OCPでビルドする際にgitのソースコードリポジトリの認証情報が必要となるため作成する

```
# ＜Gitのユーザ＞および＜Gitのパスワード＞をパラメータとして認証情報を作成・登録する
oc create secret generic gitbucket-pull-secret --from-literal=username=＜Gitのユーザ＞ \
--from-literal=password=＜Gitのパスワード＞ --from-file=.gitconfig=./common/.gitconfig \
--type=kubernetes.io/basic-auth -n ＜ビルド実行対象プロジェクト＞
```

### Jenkinsのスレーブ用設定の登録

Jenkinsのスレーブとして動かすコンテナイメージをNexusリポジトリから取得するための設定をconfigMapとして登録する

```
# 設定情報をconfigMapとして登録
oc create configmap jenkins-slave --from-file=./common/jenkins_slave_template.xml -n ＜ビルド実行対象プロジェクト＞
# ラベルを付与することで、動的に設定が読み込まれるようになる
oc label configmap jenkins-slave role=jenkins-slave -n ＜ビルド実行対象プロジェクト＞
```

### 各種テンプレートの登録

以下のとおり、OCPにアプリケーション用のテンプレートおよびパイプライン用BuildConfigをプロジェクトに登録する（必要な機能のディレクトリを-fオプションの引数に指定して実行する）

```
oc create -f ＜テンプレート/BuildConfig配置ディレクトリパス＞ -n ＜ビルド実行対象プロジェクト＞
```

```
# ＜実行例（Fuse on EAPの場合）＞
oc apply -f ./fuse_eap -n cicd

```

実行後、以下のとおり作成されていることを確認する

```
[root@ocp-master01 jenkins_build_pipeline]# oc get bc
NAME                  TYPE              FROM               LATEST
fuse-build            JenkinsPipeline   Git@release-3.11   0
fuse-deploy           JenkinsPipeline   Git@release-3.11   0
switch-route-to-svc   JenkinsPipeline   Git@release-3.11   0

[root@ocp-master01 jenkins_build_pipeline]# oc get template
NAME                        DESCRIPTION                                   PARAMETERS     OBJECTS
acom-fuse-build-template    JBoss Fuse on EAP Camel CDI build template.   18 (4 blank)   2
acom-fuse-deploy-template   JBoss Fuse on EAP Camel CDI for Deployment.   11 (5 blank)   3
[root@ocp-master01 jenkins_build_pipeline]# 
```

### JDV用のServiceAccountおよびSecretの登録（JDVコンテナのみ対象）

JDV用のServiceAccountとSecretを作成する（前述の「Gitから必要なファイルの取得」のリポジトリのファイルを使用する）。

```
# Serviceアカウントの作成
oc create sa datavirt-service-account -n ＜ビルド/デプロイ実行対象プロジェクト＞

# Data Virtualizationコンテナ用ServiceAccountに、デプロイ対象プロジェクトへの参照権限を付与
oc adm policy add-role-to-user view -z datavirt-service-account -n ＜ビルド/デプロイ実行対象プロジェクト＞

# キーストア登録用Secret作成
oc secret new datavirt-app-secret \
./datavirt/secret/keystore.jks \
./datavirt/secret/jgroups.jceks \
 -n ＜ビルド/デプロイ実行対象プロジェクト＞

# データソース設定用Secret作成
oc secrets new datavirt-app-config ./datavirt/secret/datasource.env -n ＜ビルド/デプロイ実行対象プロジェクト＞

# 各シークレットをData Virtualizationコンテナ用ServiceAccountに紐付け
oc secrets link datavirt-service-account datavirt-app-secret  -n ＜ビルド/デプロイ実行対象プロジェクト＞
oc secrets link datavirt-service-account datavirt-app-config  -n ＜ビルド/デプロイ実行対象プロジェクト＞

```

### ビルド用Jenkinsから結合テスト用プロジェクトへの操作権限付与

以下のとおり、ビルド用プロジェクトのJenkinsに対して、結合テスト用プロジェクトへの捜査権限を付与する

```
oc adm policy add-role-to-user edit system:serviceaccount:＜ビルド用プロジェクト名＞:jenkins  -n ＜結合テスト用プロジェクト名＞
```
