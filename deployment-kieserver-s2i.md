kieserver s2iデプロイ手順（ソースコードからビルド）
==============

## 前提

- GitBuketの認証情報をSecretとしてOpenshift上へ登録する。

## 手順

1.OpenShiftにログインし、デプロイ対象プロジェクトに移動する。

2-1.「Catalog」をクリックし、「example-app-secret」をクリックする。<br>
　<span style="color: red; ">※注意）この手順は初回の1回だけ実施してください。</span>

![ocp-kieserver-deploy-01](ocp-kieserver-deploy-01.png)

2-2.「Next >」をクリックする。<br>
　<span style="color: red; ">※注意）この手順は初回の1回だけ実施してください。</span>

![ocp-kieserver-deploy-02](ocp-kieserver-deploy-02.png)

2-3.「Next >」をクリックする。<br>
　<span style="color: red; ">※注意）この手順は初回の1回だけ実施してください。</span>

![ocp-kieserver-deploy-03](ocp-kieserver-deploy-03.png)

2-4.「Create」をクリックする。<br>
　<span style="color: red; ">※注意）この手順は初回の1回だけ実施してください。</span>

![ocp-kieserver-deploy-04](ocp-kieserver-deploy-04.png)

2-5.「Close」をクリックする。<br>
　<span style="color: red; ">※注意）この手順は初回の1回だけ実施してください。</span>

![ocp-kieserver-deploy-05](ocp-kieserver-deploy-05.png)

3.「Catalog」から、「ACOM Red Hat Decision Manager 7.1 immutable production environment」をクリックする。

![ocp-kieserver-deploy-06](ocp-kieserver-deploy-06.png)

4.「Next >」をクリックする。

![ocp-kieserver-deploy-07](ocp-kieserver-deploy-07.png)

5.以下の変数を入力し、「Create」をクリックする。

- Application Name：任意のアプリケーション名
- Git Repository URL：gitリポジトリURL
- Git Reference：リポジトリブランチ名
- Context Directory：リポジトリコンテキストディレクトリ
- Git Secret：git clone用secret名
- Maven mirror URL：mavenミラーURL

![ocp-kieserver-deploy-08](ocp-kieserver-deploy-08.png)

6.「Close」をクリックする。

![ocp-kieserver-deploy-09](ocp-kieserver-deploy-09.png)

7.Overview画面より、ビルドの進行状況を確認する。

![ocp-kieserver-deploy-10](ocp-kieserver-deploy-10.png)

8.podマークが青くなったらビルド/デプロイ完了。

![ocp-kieserver-deploy-11](ocp-kieserver-deploy-11.png)

### リビルド/再デプロイ手順

1.Overview画面より、で対象のDeployment Configのプルダウンより「Start Build」をクリックする。

![ocp-kieserver-deploy-12](ocp-kieserver-deploy-12.png)

2.ビルドが完了し、PODの再デプロイが完了することを確認する。

![ocp-kieserver-deploy-13](ocp-kieserver-deploy-13.png)

以上
