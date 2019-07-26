Fuse on EAP s2iデプロイ手順（ソースコードからビルド）
==============

## 前提

- GitBuketの認証情報をSecretとしてOpenshift上へ登録する。

## 手順

1.OpenShiftにログインし、デプロイ対象プロジェクトに移動する。

2.「Catalog」から「ACOM Red Hat Fuse 7.1 Camel CDI with EAP」をクリックする。

![ocp-fuse-eap-s2i-deploy-1](ocp-fuse-eap-s2i-deploy-1.png)

3.「Next >」をクリックする。

![ocp-fuse-eap-s2i-deploy-2](ocp-fuse-eap-s2i-deploy-2.png)

4.以下の変数を入力し、「Next>」をクリックする。

- Application Name：任意のアプリケーション名
- Git Secret：git clone用secret名
- Git Repository URL：gitリポジトリURL
- Git Reference：リポジトリブランチ名
- Context Directory：リポジトリコンテキストディレクトリ
- Maven mirror URL：mavenミラーURL
- Maven Arguments To Append: Mavenビルドオプション　※任意
- Artifact Directories:  artifactディレクトリ(※指定しない場合は target/ 配下をすべてデプロイ)　※任意

![ocp-fuse-eap-s2i-deploy-3](ocp-fuse-eap-s2i-deploy-3.png)

5.「Create」をクリックする。

![ocp-fuse-eap-s2i-deploy-5](ocp-fuse-eap-s2i-deploy-5.png)

6.「Close」をクリックする。

![ocp-fuse-eap-s2i-deploy-6](ocp-fuse-eap-s2i-deploy-6.png)

7.Overview画面より、ビルドの進行状況を確認する。

![ocp-fuse-eap-s2i-deploy-7](ocp-fuse-eap-s2i-deploy-7.png)

8.podマークが青くなったらビルド/デプロイ完了。

![ocp-fuse-eap-s2i-deploy-8](ocp-fuse-eap-s2i-deploy-8.png)

### リビルド/再デプロイ手順

1.Overview画面より、で対象のDeployment Configのプルダウンより「Start Build」をクリックする。

![ocp-fuse-eap-s2i-deploy-9](ocp-fuse-eap-s2i-deploy-9.png)

2.ビルドが完了し、PODの再デプロイが完了することを確認する。

![ocp-fuse-eap-s2i-deploy-10](ocp-fuse-eap-s2i-deploy-10.png)

以上
