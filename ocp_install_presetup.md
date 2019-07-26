# OCPインストール時設定

## 概要

Bootstrapコンテナにについて、OCPインストール時に設定が必要な箇所について説明する。

## 設定内容

### 各OCPノードでのリポジトリ参照設定

各OCPノードの/etc/yum.repos.d/配下に以下のような[acom.repo](http://10.248.152.169:8080/itone_shida_1/ocp-renovation/blob/release-3.11/bootstrap/common/acom.repo)というファイルを作成する。＜Nginxが稼動しているホスト＞には実際の値を入れること。

```
[rhel-7-server-ansible-2.6-rpms]
name=rhel-7-server-ansible-2.6-rpms
baseurl=http://＜Nginxが稼動しているホスト＞:9080/rhel-7-server-ansible-2.6-rpms/
gpgcheck=0
enabled=1

[rhel-7-server-rpms]
name=rhel-7-server-rpms
baseurl=http://＜Nginxが稼動しているホスト＞:9080/rhel-7-server-rpms/
gpgcheck=0
enabled=1

[rhel-7-server-ose-3.11-rpms]
name=rhel-7-server-ose-3.11-rpms
baseurl=http://＜Nginxが稼動しているホスト＞:9080/rhel-7-server-ose-3.11-rpms/
gpgcheck=0
enabled=1

[rhel-7-server-extras-rpms]
name=rhel-7-server-extras-rpms
baseurl=http://＜Nginxが稼動しているホスト＞:9080/rhel-7-server-extras-rpms/
gpgcheck=0
enabled=1
```

作成後、リポジトリ一覧にて参照できることを確認する。

```
# 上述の追加リポジトリがすべて有効になっていることを確認する
yum repolist all  
```

### OCP playbookでの設定

OCP のinventory内で、Bootstrapの環境情報を設定している箇所があるため、構築時の値を設定する。以下、必要な箇所のみ抜粋する。＜Registryが稼動しているホスト＞には実際の値を入れること。

```
[OSEv3:vars]
# docker config
oreg_url=＜Registryが稼動しているホスト＞:5000/openshift3/ose-${component}:${version}
openshift_docker_insecure_registries=＜Registryが稼動するホスト＞:5000

# etcd config
osm_etcd_image=＜Registryが稼動しているホスト＞:5000/rhel7/etcd:3.2.22

# Logging deployment
openshift_logging_image_prefix=＜Registryが稼動しているホスト＞:5000/openshift3/
openshift_logging_elasticsearch_proxy_image_prefix=＜Registryが稼動するホスト＞:5000/openshift3/

# Logging eventrouter
openshift_logging_eventrouter_image_prefix=＜Registryが稼動しているホスト＞:5000/openshift3/

# Specify an openshift_service_catalog image
openshift_service_catalog_image="＜Registryが稼動しているホスト＞:5000/openshift3/ose-service-catalog:{{ openshift_image_tag }}"

```
