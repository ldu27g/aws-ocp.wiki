OpenShiftグループ作成手順
=======================

OpenShiftグループの作成によりプロジェクトへのアクセス権限を設定します。

## 手順実施前提条件

- 本手順はOpenShift管理者により実施してください。
- OpenShift管理者は管理用OpenShiftユーザを用いて以下の手順を実施します。
- 手順を実施する環境は、ocコマンドが利用可能な環境とします。<br>
　※自身の端末でocコマンドが利用できない場合は、OpenShift MasterノードにSSHログインした後、手順を実施してください。

##  OpenShiftグループ作成手順

1.OpenShiftにログインします。
```
oc  login -u <OpenShift管理者ユーザ> -p  <OpenShift管理者ユーザパスワード>
```

2.OpenShiftグループを作成し、ユーザをグループに割り当てます。
```
oc adm groups new  <OpenShifグループ名>  <OpenShiftユーザ名1>　<OpenShiftユーザ名2>
```

3.OpenShiftグループに対しロールを付与します。
- クラスターロールを割り当てる場合
```
oc adm policy add-cluster-role-to-group <クラスターロール名> <OpenShiftグループ名>
```

- プロジェクトのローカルロールを割り当てる場合
```
oc adm policy add-role-to-group <ローカルロール名> <OpenShiftグループ名> -n <プロジェクト名>
```

以上
