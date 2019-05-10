# AWS比較

| パターン名                                                   | 可否 | 実装方法                                                     | 記載済 |
| ------------------------------------------------------------ | ---- | :----------------------------------------------------------- | ------ |
| [**基本のパターン**](http://aws.clouddesignpattern.org/index.php/カテゴリ:CDP:基本のパターン) |      |                                                              |        |
| [Snapshotパターン（データのバックアップ）](http://aws.clouddesignpattern.org/index.php/CDP:Snapshotパターン) | ○    | ブートボリュームのcustom image 取得とブロックバックアップ取得で対応可能 |        |
| [Stampパターン（サーバの複製）](http://aws.clouddesignpattern.org/index.php/CDP:Stampパターン) | ○    | Custome Imageの使用                                          |        |
| [Scale Upパターン（動的なサーバのスペックアップ／ダウン）](http://aws.clouddesignpattern.org/index.php/CDP:Scale_Upパターン) | ☓    | 現時点で同等のことはできない、やり方はある、実装予定があるため、待つ |        |
| [Scale Outパターン（サーバ数の動的増減）](http://aws.clouddesignpattern.org/index.php/CDP:Scale_Outパターン) | ○    | AutoScalingで対応可能                                        |        |
| [Ondemand Diskパターン（動的なディスク容量の増減）](http://aws.clouddesignpattern.org/index.php/CDP:Ondemand_Diskパターン) | ○    | BlockVolumeの機能でいいと思うが、AWSはEBSのオンラインスケールができるのでちょっと微妙なところはあるかも |        |
|                                                              |      |                                                              |        |
| **[可用性を向上するパターン](http://aws.clouddesignpattern.org/index.php/)** |      |                                                              |        |
| [Multi-Serverパターン（サーバの冗長化）](http://aws.clouddesignpattern.org/index.php/CDP:Multi-Serverパターン) | ○    | Load Balancerで対応可能                                      |        |
| [Multi-Datacenterパターン（データセンターレベルの冗長化）](http://aws.clouddesignpattern.org/index.php/CDP:Multi-Datacenterパターン) | ☓    | 東京リージョンではADが1つしかないため対応できない、FD版は記載してもいいと思う |        |
| [Floating IPパターン（IPアドレスの動的な移動）](http://aws.clouddesignpattern.org/index.php/CDP:Floating_IPパターン) | ○    | 予約IPで対応可能                                             |        |
| [Deep Health Checkパターン（システムのヘルスチェック）](http://aws.clouddesignpattern.org/index.php/CDP:Deep_Health_Checkパターン) | ○    | ヘルスチェックで対応可能                                     |        |
| [Routing-Based HAパターン（ルーティングによる接続先の透過的な切り替え）](http://aws.clouddesignpattern.org/index.php/CDP:Routing-Based_HAパターン) | ？   | ？                                                           |        |
|                                                              |      |                                                              |        |
| [**動的コンテンツを処理するパターン**](http://aws.clouddesignpattern.org/index.php/カテゴリ:CDP:動的コンテンツを処理するパターン) |      |                                                              |        |
| [Clone Serverパターン（サーバのクローン）](http://aws.clouddesignpattern.org/index.php/CDP:Clone_Serverパターン) | ○    | Custome Image と Load Balancer で対応可能                    |        |
| [NFS Sharingパターン（共有コンテンツの利用）](http://aws.clouddesignpattern.org/index.php/CDP:NFS_Sharingパターン) | ○    | File Storage で対応可能                                      |        |
| [NFS Replicaパターン（共有コンテンツの複製）](http://aws.clouddesignpattern.org/index.php/CDP:NFS_Replicaパターン) | ？   | AutoScalingとFile Storage サービスで対応可能かな             |        |
| [State Sharingパターン（ステート情報の共有）](http://aws.clouddesignpattern.org/index.php/CDP:State_Sharingパターン) |      | 選択肢はたくさんある、ATP、DBaaS、でも正直DynamoとかElasticCacheに相当するものはないので微妙か |        |
| [URL Rewritingパターン（静的コンテンツの退避）](http://aws.clouddesignpattern.org/index.php/CDP:URL_Rewritingパターン) | ☓    | CloudFront相当のものがないのでダメ                           |        |
| [Rewrite Proxyパターン（URL書き換えプロキシの設置）](http://aws.clouddesignpattern.org/index.php/CDP:Rewrite_Proxyパターン) | ○    | ComputeとAutoScalingで対応可能                               |        |
| [Cache Proxyパターン（キャッシュの設置）](http://aws.clouddesignpattern.org/index.php/CDP:Cache_Proxyパターン) | ○    | ComputeとAutoScalingで対応可能                               |        |
| [Scheduled Scale Outパターン（サーバ数のスケジュールにあわせた増減）](http://aws.clouddesignpattern.org/index.php/CDP:Scheduled_Scale_Outパターン) | ☓    | AutoScalingにスケジュール機能がないため不可                  |        |
| [IP Poolingパターン（接続許可済みIPアドレスのプール）](http://aws.clouddesignpattern.org/index.php/CDP:IP_Poolingパターン) | ？   | cloud init で 予約IPを使用したVNICをアタッチすることができばた対応可能だと思う |        |
|                                                              |      |                                                              |        |
| [**静的コンテンツを処理するパターン**](http://aws.clouddesignpattern.org/index.php/カテゴリ:CDP:静的コンテンツを処理するパターン) |      |                                                              |        |
| [Web Storageパターン（可用性の高いインターネットストレージ活用）](http://aws.clouddesignpattern.org/index.php/CDP:Web_Storageパターン) | ○    | Object StorageとComputeで対応可能、ただのObject参照          |        |
| [Direct Hostingパターン（インターネットストレージで直接ホスティング）](http://aws.clouddesignpattern.org/index.php/CDP:Direct_Hostingパターン) | ☓    | Object Storage にホスティング機能がないので対応不可          |        |
| [Private Distributionパターン（特定ユーザへのデータ配布）](http://aws.clouddesignpattern.org/index.php/CDP:Private_Distributionパターン) | ○    | Object Storage の 認証済みリクエストで対応可能               |        |
| [Cache Distributionパターン（ユーザに物理的に近い位置へのデータ配置）](http://aws.clouddesignpattern.org/index.php/CDP:Cache_Distributionパターン) | ☓    | CloudFront 相当のものがないので対応不可                      |        |
| [Rename Distributionパターン（変更遅延のない配信）](http://aws.clouddesignpattern.org/index.php/CDP:Rename_Distributionパターン) | ☓    | CloudFront 相当のものがないので対応不可                      |        |
| [Private Cache Distributionパターン（CDNを用いたプライベート配信）](http://aws.clouddesignpattern.org/index.php/CDP:Private_Cache_Distributionパターン) | ☓    | CloudFront 相当のものがないので対応不可                      |        |
| [Latency Based Origin（地域によりオリジンサーバを変更）](http://aws.clouddesignpattern.org/index.php/CDP:Latency_Based_Originパターン) | ○    | DNS Zone Managementで対応可能                                |        |
|                                                              |      |                                                              |        |
| [**データをアップロードするパターン**](http://aws.clouddesignpattern.org/index.php/カテゴリ:CDP:データをアップロードするパターン) |      |                                                              |        |
| [Write Proxyパターン（インターネットストレージへの高速アップロード）](http://aws.clouddesignpattern.org/index.php/CDP:Write_Proxyパターン) | ○    | Compute と Object Storage で対応可能                         |        |
| [Storage Indexパターン（インターネットストレージの効率化）](http://aws.clouddesignpattern.org/index.php/CDP:Storage_Indexパターン) | ？   | KVSのデータストアがないのでダメか・・・                      |        |
| [Direct Object Uploadパターン（アップロード手順の簡略化）](http://aws.clouddesignpattern.org/index.php/CDP:Direct_Object_Uploadパターン) | ？   | ？                                                           |        |
|                                                              |      |                                                              |        |
| [**リレーショナルデータベースのパターン**](http://aws.clouddesignpattern.org/index.php/カテゴリ:CDP:リレーショナルデータベースのパターン) |      |                                                              |        |
| [DB Replicationパターン（オンラインDBの複製）](http://aws.clouddesignpattern.org/index.php/CDP:DB_Replicationパターン) | ○    | DBaaS(EE Edition)のData Guard構成で対応可能                  |        |
| [Read Replicaパターン（読込専用レプリカによる負荷分散）](http://aws.clouddesignpattern.org/index.php/CDP:Read_Replicaパターン) | ○    | DBaaS(EEXP Edition)のActive DataGuard構成で対応可能          |        |
| [Inmemory DB Cacheパターン（頻度の高いデータのキャッシュ化）](http://aws.clouddesignpattern.org/index.php/CDP:Inmemory_DB_Cacheパターン) | ☓    | ElastiCache 相当のものがないので対応不可                     |        |
| [Sharding Writeパターン（書き込みの効率化）](http://aws.clouddesignpattern.org/index.php/CDP:Sharding_Writeパターン) | ？   | 18c(たぶん)からシャーディングの機能はあるが、DBaaSで使えるかどうかは不明 |        |
|                                                              |      |                                                              |        |
| [**非同期処理/バッチ処理のパターン**](http://aws.clouddesignpattern.org/index.php/カテゴリ:CDP:非同期処理/バッチ処理のパターン) |      |                                                              |        |
| [Queuing Chainパターン（システムの疎結合化）](http://aws.clouddesignpattern.org/index.php/CDP:Queuing_Chainパターン) | ?    | Streamingでできるかも・・・                                  |        |
| [Priority Queueパターン（優先順位の変更）](http://aws.clouddesignpattern.org/index.php/CDP:Priority_Queueパターン) | ？   |                                                              |        |
| [ Job Observerパターン（ジョブの監視とサーバの追加・削除）](http://aws.clouddesignpattern.org/index.php/CDP:Job_Observerパターン) | ☓    | Monitoringが対応していない                                   |        |
| [Fanoutパターン（複数種類の処理を非同期かつ並列に実行）](http://aws.clouddesignpattern.org/index.php/CDP:Fanoutパターン) | ？   | Notification と Streamingでできる？                          |        |
|                                                              |      |                                                              |        |
| [**運用保守のパターン**](http://aws.clouddesignpattern.org/index.php/カテゴリ:CDP:運用保守のパターン) |      |                                                              |        |
| [Bootstrapパターン（起動設定の自動取得）](http://aws.clouddesignpattern.org/index.php/CDP:Bootstrapパターン) | ○    | cloud-initでいい                                             |        |
| [Cloud DIパターン（変更が多い部分の外出し）](http://aws.clouddesignpattern.org/index.php/CDP:Cloud_DIパターン) | ？   | わからない・・・                                             |        |
| [Stack Deploymentパターン（サーバ群立ち上げのテンプレート化）](http://aws.clouddesignpattern.org/index.php/CDP:Stack_Deploymentパターン) | ○    | Resource Manager で対応可能、東京リージョンにも近日中に来る  |        |
| [Server Swappingパターン（サーバの移行）](http://aws.clouddesignpattern.org/index.php/CDP:Server_Swappingパターン) | ○    | BootVolume、BlockVolumeで対応可能                            |        |
| [Monitoring Integrationパターン（モニタリングツールの一元化）](http://aws.clouddesignpattern.org/index.php/CDP:Monitoring_Integrationパターン) | ?    | MonitoringのCustome Metricsで対応できる？                    |        |
| [Weighted Transitionパターン（重みづけラウンドロビンDNSを使った移行）](http://aws.clouddesignpattern.org/index.php/CDP:Weighted_Transitionパターン) | ?    | Traffic Management があるがラウンドロビンDNSができるか不明   |        |
| [Log Aggregation パターン(ログの集約)](http://aws.clouddesignpattern.org/index.php/CDP:Log_Aggregation_パターン) | ?    | ?                                                            |        |
| [Ondemand Activationパターン（メンテナンス時の一時的な設定変更）](http://aws.clouddesignpattern.org/index.php/CDP:Ondemand_Activation_パターン) | ○    | 対応できる                                                   |        |
|                                                              |      |                                                              |        |
| [**ネットワークのパターン**](http://aws.clouddesignpattern.org/index.php/カテゴリ:CDP:ネットワークのパターン) |      |                                                              |        |
| [Backnetパターン（管理用ネットワークの設置）](http://aws.clouddesignpattern.org/index.php/CDP:Backnetパターン) | ?    | 要検証                                                       |        |
| [Functional Firewallパターン（階層的アクセス制限）](http://aws.clouddesignpattern.org/index.php/CDP:Functional_Firewallパターン) | ○    | セキュリティリストで対応可能                                 |        |
| [Operational Firewallパターン（機能別アクセス制限）](http://aws.clouddesignpattern.org/index.php/CDP:Operational_Firewallパターン) | ☓    | インスタンスに対してのセキュリティリストの設定ができない     |        |
| [Multi Load Balancerパターン（複数ロードバランサの設置）](http://aws.clouddesignpattern.org/index.php/CDP:Multi_Load_Balancerパターン) | ？   | LoadBalancer での機能でできるはず                            |        |
| [WAF Proxyパターン（高価なWeb Application Firewallの効率的な活用）](http://aws.clouddesignpattern.org/index.php/CDP:WAF_Proxyパターン) | ○    | できる                                                       |        |
| [CloudHubパターン（VPN拠点の設置）](http://aws.clouddesignpattern.org/index.php/CDP:CloudHubパターン) | ○    | DRGに対して複数のCPEを指定すれば対応可能                     |        |
| [Sorry Pageパターン(バックアップサイトへの自動切り替え)](http://aws.clouddesignpattern.org/index.php/CDP:Sorry_Pageパターン) | ☓    | Route53のFailover機能はDNS、TrafficManagement、Healthcheckで対応できるが、Object Storage にホスティング機能がないので対応不可 |        |
| [Self Registrationパターン（自分の情報をデータベースに自動登録）](http://aws.clouddesignpattern.org/index.php/CDP:Self_Registrationパターン) | ?    | KVSのデータストアがないのでダメか・・・                      |        |
| [RDP Proxyパターン（Windowsインスタンスへのセキュアなアクセス）](http://aws.clouddesignpattern.org/index.php/CDP:RDP_Proxyパターン) | ○    | 対応できる                                                   |        |
| [Floating Gatewayパターン（クラウド上のネットワーク環境の切り替え）](http://aws.clouddesignpattern.org/index.php/CDP:Floating_Gatewayパターン) | ？   | 要検証                                                       |        |
| [Shared Serviceパターン(システム共通サービスの共用化)](http://aws.clouddesignpattern.org/index.php/CDP:Shared_Serviceパターン) | ○    | Local Peeringで対応可能                                      |        |
| [High Availability NATパターン(冗長化されたNATインスタンス)](http://aws.clouddesignpattern.org/index.php/CDP:High_Availability_NATパターン) | ？   | NAT Gateway でいい気がする                                   |        |
|                                                              |      |                                                              |        |

