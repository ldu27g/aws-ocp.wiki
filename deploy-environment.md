## OpenShift環境変数一覧

コンテナ起動時に以下の環境変数を設定しますので、アプリケーションから外部接続を行う際はこちらの環境変数をご指定ください。

### Fuse on EAP(BO(Buijiness Object)/BP(Business Process))環境変数

用途 | 環境変数名 | 値(サンプル)
:--- | :--- | :---
（不要）JDV接続先ホスト | JDV_CONNECT_HOST | jdbc:teiid:kaiyakutesuto@mm://jdv.riza-jdv.svc.cluster.local:3100
（不要）JDV接続ユーザ | JDV_CONNECT_USER | teiiduser
（不要）JDV接続パスワード | JDV_CONNECT_PASSWORD | 12qwaszx
Kieserver接続先ホスト | KIE_CONNECT_HOST | jdv.riza-jdv.svc.cluster.local
Kieserver接続プロトコル | KIE_CONNECT_PROTOCOL | http
Kieserver接続ユーザ | KIE_CONNECT_USERNAME | rhdmadmin
Kieserver接続パスワード | KIE_CONNECT_PASSWORD | 12qwaszx
Kafka接続先ホスト | KAFKA_BOOTSTRAP_SERVER | my-cluster-kafka-bootstrap.riza-event.svc.cluster.local:9092
Kafka接続セキュリティプロトコル | KAFKA_SECURITY_PROTOCOL | SSL
Kafka接続キーストアファイルパス | KAFKA_KEYSTORE_LOCATION | /tmp/keystore/user.p12
Kafka接続キーストアパスワード | KAFKA_KEYSTORE_PASSWORD | 12qwaszx
Kafka接続キーストアタイプ | KAFKA_KEYSTORE_TYPE | PKCS12
Kafka接続トラストストアファイルパス | KAFKA_TRUSTSTORE_LOCATION | /tmp/keystore/cluster.p12
Kafka接続トラストストアパスワード | KAFKA_TRUSTSTORE_PASSWORD | 12qwaszx
Kafka接続トラストストアタイプ | KAFKA_TRUSTSTORE_TYPE | PKCS12
KafkaコンシュームグループID | KAFKA_CONSUME_GROUPID | group1

※kafkaトピックはアプリ側で定義


### （不要）JDV環境変数

用途 | 環境変数名 | 値(サンプル)
:--- | :--- | :---
（不要）DB接続先URL | DB_CONNECT_URL | jdbc:db2:@mm://10.205.201.120:50000/DDP6:retrieveMessagesFromServerOnGetMessage=true;emulateParameterMetaDataForZCalls=1;
（不要）DB接続先ホスト | DB_CONNECT_HOST | 10.205.201.120
（不要）DB接続先ポート | DB_CONNECT_PORT | 50000
（不要）データベース名 | DB_DATABASE | DDP6
（不要）JDBCドライバ名 | DB_JDBC_DRIVER | ibmdb2
（不要）JNDI名 | DB_JNDI | java:/New_DB2_for_Linux_UNIX_and_Windows_DS
（不要）DB接続ユーザ | DB_CONNECT_USER | TD01169
（不要）DB接続パスワード | DB_CONNECT_PASSWORD | 12qwaszx