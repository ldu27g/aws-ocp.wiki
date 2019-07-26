デプロイメントパイプライン手順
==============

## 当手順の前提や実施内容

-  Jenkins パイプラインを使用し、アプリケーションコンテナをビルド、デプロイする手順を説明する。
- 前提条件として、Openshift上にJenkinsPODが稼動していること。
- GitBucket上のビルド済みアプリケーションを使用する。
- GitBuketの認証情報をSecretとしてOpenshift上へ登録する。

## パイプライン実行手順

以下の手順でアプリケーションコンテナをビルド、デプロイする。<br>

1.Openshiftコンソール画面へログインする。<br>
①Openshift ユーザ名を入力。<br>
②Openshift ユーザパスワードを入力。<br>
③「Login」ボタンを押下。<br>
![1-login](1-login.png)<br>
<br>
<br>
2.アプリケーションをデプロイするプロジェクトを選択する。<br>
①該当プロジェクトを選択。<br>
![2-project](2-project.png)<br>
<br>
<br>
3.パイプライン用サンプルテンプレートを使用する。<br>
①「Catalog」タブを選択。<br>
②「sample-pipeline」テンプレートを選択。<br>
![3-template](3-template.png)<br>
<br>
③「Next」ボタン押下。<br>
![4-next](4-next.png)<br>
<br>
④テンプレートのパラメーターを入力。<br>
⑤「Create」ボタン押下。<br>
![5-create](5-create.png)<br>
<br>
⑥「Close」ボタン押下。<br>
![6-close](6-close.png)<br>
<br>
<br>
4.パイプラインを実行する。<br>
①「Builds」タブの「Pipelines」を選択。<br>
![7-piplinetab](7-piplinetab.png)<br>
<br>
②「Start Pipeline」ボタン押下。<br>
![8-startbuild](8-startbuild.png)<br>
<br>
③ビルド、デプロイ完了。
![9-buildend](9-buildend.png)<br>
<br>
<br>


## デプロイメントパイプライン実行ログの確認

デプロイメントパイプラインの実行ログは、以下の手順で確認する。

①パイプライン実行画面から、「View Log」を選択。<br>
![10-vewlog](10-vewlog.png)
②「Login with Openshift」ボタン押下。<br>
![11-jenkinslonig](11-jenkinslonig.png)
③実行ログを確認。<br>
![12-logcheck](12-logcheck.png)<br>
