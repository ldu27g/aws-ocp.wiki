Prometheus Windowsサーバ監視設定手順
=======================

## 実施概要
Openshift上のPrometheusによってWindowsサーバの監視を行う場合、wmi-exporterをデプロイします。<br>
また、balckbox-exporterによる死活監視を行う場合、windows firewallのルールにicmpを許可する設定を追加します。<br>
<br>
<br>
## Windows firewallルール設定
以下の手順に従い、windows firewallのルール設定を行ってください。<br>
<br>
1.Windowsサーバにログインし、Powershellを開きます。<br>
![wmi-exporter-1](wmi-exporter-1.png)
<br>
<br>
2.windows firewallのルール設定コマンドを実行します。<br>
* wmi-exporter　ｆilewallルール設定コマンド
```
netsh advfirewall firewall add rule name="wmi-exporter2" localport="9182" profile="private" enable="yes" protocol="tcp" action="allow" dir="in"
```
* blackbox-exporter　filewallルール設定コマンド
```
netsh advfirewall firewall add rule name="blackbox-exporter2" profile="private" enable="yes" protocol="icmpv4" action="allow" dir="in"
```
<br>
<br>
## wmi-exporterデプロイ
<br>
1.windowsサーバにログインし、GitBucketコンソールを開きます。<br>
Webブラウザより、以下のURLにアクセスし、 管理者より与えられた、Username/PasswordにてGitBucketへログインしてください。<br>
![wmi-exporter-2](wmi-exporter-2.png)
<br>
<br>
2.GitBucketからwim-exporterの実行ファイルを以下のフォルダにダウンロード/解凍します。<br>
解凍先フォルダ: 'C:\Program Files (x86)\’
![wmi-exporter-3](wmi-exporter-3.png)
<br>
<br>
3.コマンドプロンプトを開き、以下のコマンドを実行します。<br>
* wmi-exporterサービス登録
```
# sc create wmi-exporter binPath= "C:\Program Files (x86)\wmi_exporter\wmi_exporter-0.7.0-amd64.exe --collectors.enabled os,cpu,memory,logical_disk,service,process,net,service,process" start= auto
```
<br>
<br>
## Prometheus設定変更
<br>
1.GitBucketからファイルをplaybook実行用ファイルを取得します。<br>
*Git コマンド
```
# git clone --branch release-3.11 http://10.205.147.211/itone/ocp-renovation.git
```
<br>
2.inventoryファイルを編集します。<br>
git cloneを実行したカレントディレクトリ配下にある、`./ocp-renovation/inventory/inventory_ocp_prometheus`を必要に応じて修正します。<br>
各パラメータについては[ocp_prometheus](../../tree/release-3.11/roles/ocp_prometheus)を参照してください。<br>
<br>
3.Prometheus設定ファイルを編集します。<br>
Prometheusのメトリクス設定を変更します。<br>
git cloneを実行したカレントディレクトリ配下にある、`./ocp-renovation/files/ocp_prometheus/prometheus/scrape-config.yml `を必要に応じて修正します。<br>
設定内容は以下の設定を参考にしてください。<br>
<br>
(例)監視対象windowsサーバを追加する場合は、「static_configs」に対象サーバのIPまたはホスト名を設定します。<br>
    #################blackbox_exporter#################
    - job_name: blackbox_exporter_windows/0
      scheme: http
      bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
      metrics_path: /probe
      params:
        module: [icmp]
      static_configs:
      - targets:
        - xx.xx.xx.xx
        - windowshostname.example.com
      relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: wmi_instance
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: prometheus-blackbox-exporter.custom-openshift-monitoring.svc.cluster.local:9115
      - target_label: job
        replacement: windows-blackbox-exporter
<br>
    #################wmi-exporter#################
    - job_name: wmi_exporter/0
      scheme: http
      metrics_path: /metrics
      static_configs:
      - targets:
        - xx.xx.xx.xx
        - windowshostname.example.com
      relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: wmi_instance
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        source_labels: [__param_target]
        regex: (.+)
        replacement: ${1}:9182
      - target_label: job
        replacement: wmi-exporter
<br>
4.ansible playbook実行
* Playbook実行コマンド
```
# cd ./ocp-renovation
#  ansible-playbook -i inventory/inventory_ocp_prometheus playbooks/ocp-prometheus/site.yml
```
<br>
以上
