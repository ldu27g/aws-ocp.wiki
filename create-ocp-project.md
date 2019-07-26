OpenShiftプロジェクト作成手順
=======================

OpenShiftpプロジェクトの作成により開発者がアクセス可能なOpenShiftリソースを制限します。

## 手順実施前提条件

- 本手順はOpenShift管理者により実施してください。
- OpenShift管理者は管理用OpenShiftユーザを用いて以下の手順を実施します。
- 手順を実施する環境は、ocコマンドが利用可能な環境とします。<br>
　※自身の端末でocコマンドが利用できない場合は、OpenShift MasterノードにSSHログインした後、手順を実施してください。

##  OpenShiftプロジェクト作成手順

1.OpenShiftにログインします。
```
oc  login -u <OpenShift管理者ユーザ> -p  <OpenShift管理者ユーザパスワード>
```

2.OpenShiftプロジェクトを作成します。
```
oc  new-project  <プロジェクト名>
```

以上