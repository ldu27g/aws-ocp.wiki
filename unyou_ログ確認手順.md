ログ確認手順
=======================================
コンテナ制御基盤(OpenShift)のシステムログ/監査ログ/コンテナログの参照方法を記載する。

### システム名
RIZA

### 前提条件
* RIZAシステムのログ参照権限[1]を持つA端末ADユーザを保有していること。<br>

[1]ログ参照権限

アクセス権限 | 閲覧可能なログ 
:--- | :---
個別プロジェクト管理者 | 個別プロジェクトのコンテナログ
クラスタログ管理者 | システムログ/監査ログ/すべてのプロジェクトのコンテナログ 


#### ログ可視化ツール(kibanaコンソール)ログイン

1. A端末にドメインログインする。

2. Webブラウザより以下のURLにアクセスする。
<br>本番環境：https://kibana.maint.riza.acom.co.jp
<br>検証環境：https://kibana.maint.riza.acom.co.jp
<br>開発環境：https://kibana.maint.rizad.acom.co.jp

#### インデックス作成
<span style="color: red; ">※注意）この手順はクラスタログ管理者のみ初回の1回だけ実施してください。</span>

1. 「Management」ビューを開き「Index Patterns」をクリックする。
![unyou_log-000000](unyou_log/unyou_log-000000.JPG)

2. 「+Create Index Pattern」 をクリックする。

![unyou_log-000001](unyou_log/unyou_log-000001.JPG)

3. 「Index Pattern」「Time Filter field name」に以下を入力し、「create」をクリックする。

No. | Index Pattern | Time Filter field name
:--- | :--- | :---
1 | fluentd_audit* | @timestamp
2 | fluentd_mw* | @timestamp
3 | fluentd_prometheus* | @timestamp

![unyou_log-000002](unyou_log/unyou_log-000002.JPG)

#### ログフィルタ

1. 「Discover」ビューを開き、閲覧対象のインデックスを選択する。

* クラスター管理者

No. | Index Pattern | ログ種別 | 備考
:--- | :--- | :--- | :---
1 | .all | 
2 | .operations.* | OpenShiftノードシステムログ | OS  journalログ/OpenShiftシステムコンテナログ
3 | .orphaned.* | .operations.*,project.* に適用されないログ | -
4 | fluentd_audit* | OpenShift監査ログ | OpenShift API実行ログ
5 | fluentd_mw* | OpenShiftコンテナ標準エラー出力 | -
6 | fluentd_prometheus* | Prometheus監視アラートログ | -
7 | project.* | OpenShiftの各プロジェクトのコンテナログ | 標準出力/標準エラー出力

* プロジェクト管理者

No. | Index Pattern | ログ種別 | 備考
:--- | :--- | :--- | :---
7 | project.(プロジェクト名).(ランダム文字列).* | OpenShiftの各プロジェクトのコンテナログ | 標準出力/標準エラー出力

2. as
