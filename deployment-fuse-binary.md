Jboss Fuse binaryデプロイ手順（warファイルからビルド）
==============

## 前提

- OpenShift CLI(ocコマンド)が使えること。
- デプロイ対象のwarファイルが準備されていること。<br>
　※本手順は、ocコマンド実行ディレクトリ下の「depluoyment」ディレクトリ配下にwarファイルが配置されている前提とする。

## 手順

1.OpenShiftにログインし、デプロイ対象プロジェクトに移動する。

- コマンド

```
oc login https://ocp-master.acom.co.jp:8443 -u <ユーザ名> -p <パスワード>
oc project <プロジェクト>
```


2.ビルド定義を作成する。

- コマンド

```
oc new-build --image-stream=jboss-fuse7-eap-openshift:1.1 --binary=true --name=<任意のアプリケーション名>
```

- 実行例

```
 oc new-build --image-stream=jboss-fuse7-eap-openshift:1.1 --binary=true --name=fuse-test-1
--> Found image ba2baa4 (3 months old) in image stream "openshift/jboss-fuse7-eap-openshift" under tag "1.1" for "jboss-fuse7-eap-openshift:1.1"

    Fuse for OpenShift - EAP based 
    ------------------------------ 
    Platform for building and running Apache Camel applications on EAP 7.1

    Tags: builder, javaee, eap, eap7, fuse

    * A source build using binary input will be created
      * The resulting image will be pushed to image stream tag "fuse-test-1:latest"
      * A binary build was created, use 'start-build --from-dir' to trigger a new build

--> Creating resources with label build=fuse-test-1 ...
    imagestream.image.openshift.io "fuse-test-1" created
    buildconfig.build.openshift.io "fuse-test-1" created
--> Success
```

3.warファイルをアップロードする。

- コマンド

```
oc start-build <ビルド定義名> --from-dir=<warファイル配置ディレクトリ>
```

- 実行例

```
oc start-build fuse-test-1 --from-dir=deployments/
Uploading directory "deployments" as binary input for the build ...

Uploading finished
build.build.openshift.io/fuse-test-1-2 started
```

4.ビルド/デプロイを実行する。

- コマンド

```
oc new-app <ビルド定義名>
```

- 実行例

```
oc new-app fuse-test-1
--> Found image a32166e (2 minutes old) in image stream "shida-test/fuse-test-1" under tag "latest" for "fuse-test-1"

    temp.builder.openshift.io/shida-test/fuse-test-1-2:b6f1ae10 
    ----------------------------------------------------------- 
    Platform for building and running Apache Camel applications on EAP 7.1

    Tags: builder, javaee, eap, eap7, fuse

    * This image will be deployed in deployment config "fuse-test-1"
    * Ports 8080/tcp, 8443/tcp, 8778/tcp will be load balanced by service "fuse-test-1"
      * Other containers can access this service through the hostname "fuse-test-1"

--> Creating resources ...
    deploymentconfig.apps.openshift.io "fuse-test-1" created
    service "fuse-test-1" created
--> Success
    Application is not exposed. You can expose services to the outside world by executing one or more of the commands below:
     'oc expose svc/fuse-test-1' 
    Run 'oc status' to view your app.
```

5.コンテナがデプロイされたことを確認する。<br>
※結果はOpenShiftコンソールでも確認可。（お勧め）<br>

- コマンド

```
oc get pod
```

- 実行例

```
oc get pod
NAME                             READY     STATUS      RESTARTS   AGE
fuse-test-1-2-build              0/1       Completed   0          38m
fuse-test-1-2-s8b4s              1/1       Running     0          32m
```
<アプリケーション名>-xxxxxが"Running"であればOK (※<アプリケーション名>-buildではない方)

6.デプロイしたアプリケーションを公開する。

- コマンド

```
oc expose svc <アプリケーション名>
oc get route
```

- 実行例
```
oc expose svc fuse-test-1
route.route.openshift.io/fuse-test-1 exposed

 oc get route
NAME                            HOST/PORT                                                  PATH      SERVICES                 PORT       TERMINATION   WILDCARD
fuse-test-1                     fuse-test-1-shida-test.riza.acom.co.jp                               fuse-test-1              8080-tcp                 None
```

※"HOST/PORT"に出力されているURLでアプリケーションにアクセス可能となる。<br>
http://fuse-test-1-shida-test.riza.acom.co.jp<br>


### warファイルの再デプロイ手順

1.warファイルを変更してリビルドしたい場合は[手順3]を再実施する。<br>
※自動的に再ビルドが実行される。


以上
