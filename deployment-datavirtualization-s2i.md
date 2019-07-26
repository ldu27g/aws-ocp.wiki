Jboss Datavirtualization s2iデプロイ手順（ソースコードからビルド）
==============

## 前提

- OpenShift CLI(ocコマンド)が使えること。<br>
- GitBuketの認証情報をSecretとしてOpenshift上へ登録する。<br>
- JDVから接続するバックエンドストレージはDB2とする。

## 手順


#### 1.JDV接続用keystoreの作成
<span style="color: red; ">※注意）1-*の手順は初回の1回だけ実施してください。</span>

1-1.OpenShiftにログインし、デプロイ対象プロジェクトに移動する。

- コマンド

```
oc login https://ocp-master.acom.co.jp:8443 -u <ユーザ名> -p <パスワード>
oc project <プロジェクト>
```

1-2.keystoreを作成する。

- コマンド

```
oc new-app create-datavirt-keystore -p "SECRET_NAME=<シークレット名>" -n <プロジェクト名>
```

- 実行例

```
oc new-app create-datavirt-keystore -p "SECRET_NAME=datavirt-keystore" -n test-jdv-prj-001
```
<br><br>
####  2.DB2 JDBCドライバの取得/datasourceファイルの作成
<span style="color: red; ">※注意）2-*の手順は初回の1回だけ実施してください。</span>

2-1.gitリポジトリから、DB2 JDBCドライバおよびサンプルdatasourceファイルを取得する。<br>

- コマンド

```
git clone http://10.205.147.211/itone/ocp-jdv-db2driver.git
```

2-2.クローンしたリポジトリに含まれる、「extensions」ディレクトリ配下をvdbファイルが格納されているリポジトリのrootディレクトリに配置する。<br>
　※配置した後、vdbリポジトリのcommit/pushを行う。<br>


2-3.クローンしたリポジトリに含まれる、「sample-datasource.env」ファイルの内容を参考にdatasourceファイルを作成する。

- サンプルdatasourceファイル

```
## sample-datasource.env

DATASOURCES=DB2_DS

DB2_DS_DATABASE=SAMPLE
DB2_DS_JNDI=java:/jdvdbs02_DS
DB2_DS_DRIVER=ibmdb2
DB2_DS_USERNAME=db2inst1
DB2_DS_PASSWORD=12qwaszx
DB2_DS_SERVICE_HOST=10.248.152.235
DB2_DS_SERVICE_PORT=50000
DB2_DS_URL=jdbc:db2://10.248.152.235:50000/SAMPLE
DB2_DS_JTA=true
DB2_DS_NONXA=true
```

2-4.datasourceファイルのsecretを作成する。

- コマンド

```
oc secret new <datasource secret名> <datasourceファイル名> -n <プロジェクト名>
```

- 実行例

```
oc secret new datavirt-datasource datasource.env -n test-jdv-prj-001
```

<br><br>
#### 3.JDVコンテナのデプロイ

3-1.JDVコンテナをデプロイする。

- コマンド

```
oc new-app datavirt64-basic-s2i  -p <テンプレートパラメータ1> -p <テンプレートパラメータ2> -p ... 
```

- 実行例

```
oc new-app datavirt64-basic-s2i \
    -p APPLICATION_NAME="datavirt-app-01" \
    -p CONFIGURATION_NAME="datavirt-datasource" \
    -p SOURCE_REPOSITORY_URL="http://10.205.147.211/itone/sample-jdv.git" \
    -p SOURCE_REPOSITORY_REF="master" \
    -p GIT_SECRET="gitbucket-pull-secret" \
    -p TEIID_USERNAME="teiiduser" \
    -p TEIID_PASSWORD="^Lyyv5-67$"
```

3-2.OpneShiftコンソールからデプロイ状況を確認する。


以上
