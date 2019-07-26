Git Secret作成手順
=======================

OpenShiftにてコンテナのビルド時に、Gitリポジトリよりソースコードをpullする場合があります。<br>
Git Pullに認証が必要な場合は、OpenShiftのSecretを作成し、認証情報の登録を行います。<br>
<br>
以下の手順に従い、Git Pull時に使用するSecretを作成してください。

1.Webブラウザより、以下のURLにアクセスし、 管理者より与えられた、Username/PasswordにてOpenShiftコンソールにログインする。
URL　：　https://ocp-master.acom.co.jp:8443 <br>
※自己証明書によるSSLエラーが発生する場合は、例外サイトに追加してください。

![ocp-1](ocp-1.png)


2.プロジェクトを選択する。

![ocp-3](ocp-3.png)


3.「Resources」-「Secrets」を選択する。

![ocp-4](ocp-4.png)


4.「Create Secret」をクリックする。

![ocp-6](ocp-6.png)

5.「Create Secret」画面にて以下の項目を入力し、「Create」をクリックする。

- Secret Name　：　"名前"-git-pull-secret
- Username　：　"gitユーザ名"
- Password or Token　：　"gitユーザパスワード"
- Use a custom .gitconfig file　：　チェック
- .gitconig file　：　以下の内容
      [http]
          sslVerify = false

![ocp-7](ocp-7.png)

以上
