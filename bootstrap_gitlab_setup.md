# Gitlabコンテナ構築手順

## 概要

OCPで利用するためのソースコードや各種設定ファイルを管理、公開するためのGitlabを構築する。

## 構築手順

### 証明書の作成

HTTPS通信するための証明書を作成する

```
openssl genrsa 2048 > ＜Registryが稼動しているホスト＞.key
openssl req -new -key ＜Registryが稼動しているホスト＞.key > ＜Registryが稼動しているホスト＞.csr
openssl x509 -days 3650 -req -signkey ＜Registryが稼動しているホスト＞.key < ＜Registryが稼動しているホスト＞.csr > ＜Registryが稼動しているホスト＞.crt
```


### Gitlabコンテナの起動

./gitlabディレクトリ内にある[docker-compose.yaml](http://10.248.152.169:8080/itone_shida_1/ocp-renovation/blob/release-3.11/bootstrap/gitlab/docker-compose.yaml)の設定を使ってNginxコンテナを起動する

```
cd ./gitlab
docker-compose -f docker-compose.yaml up -d
```

### リポジトリ（プロジェクト）の作成

- ブラウザから以下のURLにアクセスする。
```
https://＜Gtilabが稼動しているホスト＞
```  

  - 初回アクセス時、Admin（root）ユーザのパスワード変更が求められるため、パスワードを入力する。

  - 変更後、再度ログイン画面に遷移するため、以下のユーザ、パスワードでログインする。
      - ユーザ：root
      - パスワード：上述で変更したパスワード
  - Create a projectを選択する
    ![bootstrap-gitlab-1](bootstrap-gitlab-1.png)

  - Project name欄に「ocp-renovation」と入力、Visibility Levelを「public」として「Create project」ボタン押下
  ![bootstrap-gitlab-2](bootstrap-gitlab-2.png)

  - プロジェクトが作成されることを確認する
  ![bootstrap-gitlab-3](bootstrap-gitlab-3.png)

### 既存リポジトリにあるファイルをGtialbリポジトリに移行

- 作業用ディレクトリを作成

```
# 既存のリポジトリのファイルダウンロード用
mkdir src_dir
# 今回作成するGitlabへのアップロード用
mkdir dest_dir
```

- 既存のリポジトリからのファイルダウンロード

```
cd src_dir/

# cloneの際、ユーザ名とパスワードを入力する
git clone -b release-3.11 http://10.205.147.211/itone/ocp-renovation.git

# gitリポジトリ情報の削除（移行する際に不要なため）
rm -rf  ./ocp-renovation/.git
```

- gitlabのリポジトリの取得

```
cd ../dest_dir/

# 自己証明書のため、証明書チェックをスキップする
git config --global http.sslVerify false

# 初回のため、中身は空
git clone http://gitlab.example.com:9080/root/ocp-renovation.git
```

- 既存リポジトリのファイルコピー

```
cd ./ocp-renovation
cp -rp ../../src_dir/ocp-renovation/* ./
```

- ローカルリポジトリへのコミット

```
git add -A
git commit -am "Initial Commit"
```

- gitlabのmasterブランチへのpush

```
# ユーザー名とパスワードは上述のrootユーザ、およびパスワードとする
git push origin master
```

### ブランチの作成

- release-3.11ブランチを作成

```
git checkout -b release-3.11

# ユーザー名とパスワードは上述のrootユーザ、およびパスワードとする
git push -u origin release-3.11
```
