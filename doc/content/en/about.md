---
title: "About me"
ShowToc: true
comments: false
---

My name is Yubi Lee.\
I work as a Data Engineer.


- email: eubnara@gmail.com
- github: https://github.com/eubnara
- linkedin: https://kr.linkedin.com/in/yubi-lee-40a158130


---

# Open source contribution

## Hadoop

- [HDFS-11242](https://issues.apache.org/jira/browse/HDFS-11242): Add refresh cluster network topology operation to dfs admin
- [YARN-11987](https://issues.apache.org/jira/browse/YARN-11987): container-executor delete-as-user fails to rmdir private filecache directories (rmdir is only attempted as the NM user)
- [HDFS-17965](https://issues.apache.org/jira/browse/HDFS-17965): DFSInputStream.close() leaks the block reader socket when the DFSClient is already closed
- [YARN-11856](https://issues.apache.org/jira/browse/YARN-11856): DOWNLOADING resources unlock and cleanup is interrupted when killing a container that is localizing
- [HDFS-17912](https://issues.apache.org/jira/browse/HDFS-17912): HttpFS: hadoop-httpfs.sh ignores HTTPFS_CONFIG when locating httpfs-env.sh
- [HDFS-17883](https://issues.apache.org/jira/browse/HDFS-17883): dfs.net.topology.impl should be respected when dfs.use.dfs.network.topology=true
- [HDFS-17877](https://issues.apache.org/jira/browse/HDFS-17877): DatanodeID.updateRegInfo() does not update hostNameBytes causing stale hostname on client
- [HDFS-17868](https://issues.apache.org/jira/browse/HDFS-17868): introduce BlockPlacementPolicyCrossDC for multi datacenter stretched hdfs cluster
- [HDFS-17655](https://issues.apache.org/jira/browse/HDFS-17655): Cannot run HDFS balancer with BlockPlacementPolicyWithNodeGroup
- [HADOOP-19319](https://issues.apache.org/jira/browse/HADOOP-19319): configurationChangeMonitor is not properly set on HttpServer2
- [HADOOP-18806](https://issues.apache.org/jira/browse/HADOOP-18806): Document missing property (ipc.server.read.threadpool.size) in core-default.xml
- [HADOOP-18666](https://issues.apache.org/jira/browse/HADOOP-18666): A whitelist of endpoints to skip Kerberos authentication doesn't work for ResourceManager and Job History Server
- [HDFS-16883](https://issues.apache.org/jira/browse/HDFS-16883): fix duplicate field name in hdfs-default.xml
- [HADOOP-18585](https://issues.apache.org/jira/browse/HADOOP-18585): DataNode's internal infoserver redirects with http scheme, not https when https enabled.
- [HADOOP-18398](https://issues.apache.org/jira/browse/HADOOP-18398): Prevent AvroRecord*.class from being included non-test jar
- [HADOOP-18087](https://issues.apache.org/jira/browse/HADOOP-18087): fix bugs when looking up record from upstream DNS servers.
  - When query A record which is chained by CNAME, YARN Registry DNS Server does not properly respond. Some CNAME records are missing.
- [HADOOP-17861](https://issues.apache.org/jira/browse/HADOOP-17861): improve YARN Registry DNS Server qps
- [HDFS-13259](https://issues.apache.org/jira/browse/HDFS-13259): fix file preview bug in NameNode UI
- [HDFS-13260](https://issues.apache.org/jira/browse/HDFS-13260): fix guide about HA with QJM

## Apache HBase

- [HBASE-28911](https://issues.apache.org/jira/browse/HBASE-28911): Automatic SSL keystore reloading for HttpServer
- [HBASE-28816](https://issues.apache.org/jira/browse/HBASE-28816): The description of "hbase.superuser" is confusing
- [HBASE-28294](https://issues.apache.org/jira/browse/HBASE-28294): Support to skip Kerberos authentication for metric endpoints

## Apache Phoenix

- [PHOENIX-7635](https://issues.apache.org/jira/browse/PHOENIX-7635): Update Connectors to use Spark 3.5.6

## Apache Hive

- [HIVE-30366](https://issues.apache.org/jira/browse/HIVE-30366): alter_database does not set the catalog name of the new Database, so the ALTER_DATABASE notification event carries a null catalogName
- [HIVE-28739](https://issues.apache.org/jira/browse/HIVE-28739): support restricting users to create deferred view

## Apache Bigtop

- [BIGTOP-3906](https://issues.apache.org/jira/browse/BIGTOP-3906): Wrapper script for hive sources wrong default file
- [BIGTOP-3850](https://issues.apache.org/jira/browse/BIGTOP-3850): fix conflict when installing ranger-hdfs-plugin and ranger-yarn-plugin on the same machine

## Apache Ambari

- [AMBARI-26706](https://issues.apache.org/jira/browse/AMBARI-26706): Capacity Scheduler View silently overwrites configuration changed since the page was loaded
- [AMBARI-26693](https://issues.apache.org/jira/browse/AMBARI-26693): Do not resend unchanged configs to agents
- [AMBARI-26692](https://issues.apache.org/jira/browse/AMBARI-26692): New host components are marked "Restart required" before their first start
- [AMBARI-26670](https://issues.apache.org/jira/browse/AMBARI-26670): Ambari Web React: saving a config group fails when another service has a config group with the same name
- [AMBARI-26669](https://issues.apache.org/jira/browse/AMBARI-26669): Saving a non-default config group overwrites a config group of a dependent service
- [AMBARI-26614](https://issues.apache.org/jira/browse/AMBARI-26614): Config and config-group changes are slow to propagate to agents on large clusters
- [AMBARI-26598](https://issues.apache.org/jira/browse/AMBARI-26598): Don't execute dangerous metatool command when starting hiveserver2
- [AMBARI-26555](https://issues.apache.org/jira/browse/AMBARI-26555): Password leaked for configurations at stack root (e.g. cluster-env.xml)
- [AMBARI-26533](https://issues.apache.org/jira/browse/AMBARI-26533): Ranger Admin Restart Deletes JDBC JAR When Installed on Same Host as Ambari Server
- [AMBARI-26312](https://issues.apache.org/jira/browse/AMBARI-26312): Clean up RequestScheduleEntity and RequestScheduleBatchRequestEntity also
- [AMBARI-26311](https://issues.apache.org/jira/browse/AMBARI-26311): postgresql-server should be installed even though ambari-server is configured with mysql
- [AMBARI-26075](https://issues.apache.org/jira/browse/AMBARI-26075): Wrong datanode pid file when security enabled and unprivileged port is used
- [AMBARI-25891](https://issues.apache.org/jira/browse/AMBARI-25891): Enhancements when regenerating keytabs and changing Kerberos configurations
- [AMBARI-25797](https://issues.apache.org/jira/browse/AMBARI-25797): Fail to add a component on the same machine with ambari-server of a new service with no kerberos identity when kerberos enabled
- [AMBARI-25788](https://issues.apache.org/jira/browse/AMBARI-25788): Ambari server keeps generating keytabs even with KerberosServerAction#OperationType.CREATE_MISSING option.
- AMBARI-25624: optimize creating kerberos keytab
  - branch-2.7: https://github.com/apache/ambari/pull/3353
  - trunk: https://github.com/apache/ambari/pull/3588
- [AMBARI-25720](https://issues.apache.org/jira/browse/AMBARI-25720): Support Apache Directory Server
- [AMBARI-25719](https://issues.apache.org/jira/browse/AMBARI-25719): Fix bug when enabling kerberos in Ambari 2.7.6
  - trunk: https://github.com/apache/ambari/pull/3589
- [AMBARI-25619](https://issues.apache.org/jira/browse/AMBARI-25619): improve "Prepare delete identities" process when deleting component in host in kerberized cluster
- [AMBARI-25422](https://issues.apache.org/jira/browse/AMBARI-25422): optimize loading the first page for Ambari UI
- [AMBARI-25491](https://issues.apache.org/jira/browse/AMBARI-25491): newline characters are ignored on custom property in Ambari Web editor

## Apache Ranger

- [RANGER-5110](https://issues.apache.org/jira/browse/RANGER-5110): Update the FQDN of users and groups whenever it changes
- [RANGER-4887](https://issues.apache.org/jira/browse/RANGER-4887): Change default configuration values for column masking and row-level filtering on hive policy
- [RANGER-4886](https://issues.apache.org/jira/browse/RANGER-4886): do not Html-escape for user, group and role name
- [RANGER-4418](https://issues.apache.org/jira/browse/RANGER-4418): Upgrade hadoop version and use shaded hadoop client artifacts
- [RANGER-4247](https://issues.apache.org/jira/browse/RANGER-4247): auditPolicyEvaluators should be set before logging it
- [RANGER-4236](https://issues.apache.org/jira/browse/RANGER-4236): enhance Ranger JSON audit to HDFS by compressing as gzip
- [RANGER-4068](https://issues.apache.org/jira/browse/RANGER-4068): fix error caused by missing dnsjava library
- [RANGER-3924](https://issues.apache.org/jira/browse/RANGER-3924): fix unnecessary sync caused by incremeting timestamp value typo
- [RANGER-3858](https://issues.apache.org/jira/browse/RANGER-3858): On dev-support, service creation and ranger-kafka-plugin setup are failed

## Apache Spark

- [SPARK-44976](https://issues.apache.org/jira/browse/SPARK-44976): Utils.getCurrentUserName should return the full principal name
- [SPARK-40964](https://issues.apache.org/jira/browse/SPARK-40964): (TBD) Cannot run spark history server with shaded hadoop jar
- [SPARK-40072](https://issues.apache.org/jira/browse/SPARK-40072): fix build failure when using `make-distributions.sh`

## Apache Impala

- [IMPALA-16062](https://issues.apache.org/jira/browse/IMPALA-16062): DECIMAL(p <= 9) stored as Parquet INT64 overflows the 4-byte slot and can crash impalad
- [IMPALA-16024](https://issues.apache.org/jira/browse/IMPALA-16024): DDLs on a database write the cached HMS Database object back to HMS and can revert changes made in Hive
- [IMPALA-15737](https://issues.apache.org/jira/browse/IMPALA-15737): Cancelled hash join fragments keep running until the probe batch is fully processed
  - https://gerrit.cloudera.org/#/c/25287/
- [IMPALA-15229](https://issues.apache.org/jira/browse/IMPALA-15229): SHOW TABLE STATS / SHOW PARTITIONS / SHOW FILES issue one NameNode RPC perpartition/file for the display-only EC Policy column
- [IMPALA-13413](https://issues.apache.org/jira/browse/IMPALA-13413): num_cores flag does not work.
  - https://gerrit.cloudera.org/#/c/23333/
- [IMPALA-13696](https://issues.apache.org/jira/browse/IMPALA-13696): Exclude conflicting JAX-RS libraries
  - https://gerrit.cloudera.org/#/c/22394/
- [IMPALA-9170](https://issues.apache.org/jira/browse/IMPALA-9170): close idle connections without an associated session
- [IMPALA-13327](https://issues.apache.org/jira/browse/IMPALA-13327): bin/bootstrap_toolchain.py always download hbase-2.6.0-hadoop3-bin.tar.gz when USE_APACHE_COMPONENTS=true
- [IMPALA-13311](https://issues.apache.org/jira/browse/IMPALA-13311): Hive3 INSERT failed by ClassNotFoundException: org.apache.tez.runtime.api.Event
  - https://gerrit.cloudera.org/#/c/21706/
- [IMPALA-13023](https://issues.apache.org/jira/browse/IMPALA-13023): support webserver ldap filter when using spnego
  - https://gerrit.cloudera.org/#/c/21339/
- [IMPALA-10408](https://issues.apache.org/jira/browse/IMPALA-10408): Support Apache components to build Apache Impala to reduce dependencies of CDH or CDP
  - https://gerrit.cloudera.org/#/c/18977/

## Apache KUDU

- [https://issues.apache.org/jira/browse/KUDU-3549](https://issues.apache.org/jira/browse/KUDU-3549): String gauge exposed in prometheus format

## Cloudera HUE

- [https://github.com/cloudera/hue/pull/1134](https://github.com/cloudera/hue/pull/1134) (not merged): fix bug in handling `+` character in filebrowser
- [https://github.com/cloudera/hue/pull/1135](https://github.com/cloudera/hue/pull/1135): fix bug in substituting `liboozie.remote_deployement_dir` variable

## Apache Zeppelin

- [ZEPPELIN-6396](https://issues.apache.org/jira/browse/ZEPPELIN-6396): Separate restart all interpreters into a dedicated endpoint
- [ZEPPELIN-5594](https://issues.apache.org/jira/browse/ZEPPELIN-5594): HDFS file id should be read as "long", not "int".

## Apache Avro

- [AVRO-3877](https://issues.apache.org/jira/browse/AVRO-3877): [doc] fix wrong configuration for avro-maven-plugin in java example

## KRB5

- https://github.com/krb5/krb5/pull/1467: fix to rename FILE credential cache on windows

## StarRocks

- [StarRocks/starrocks#78863](https://github.com/StarRocks/starrocks/issues/78863): HDFSWritableFile always calls hdfsHSync() on close; INSERT into Hive/Iceberg fails when a DataNode disk is busy
  - [StarRocks/starrocks#78864](https://github.com/StarRocks/starrocks/pull/78864): [BugFix] Do not hsync HDFS files on close

## ETC

- ansible
  - [https://github.com/ansible/ansible/pull/86777](https://github.com/ansible/ansible/pull/86777): Fix --start-at-task silently skipping all tasks after the first
- NewPipe
  - [https://github.com/TeamNewPipe/NewPipe/pull/13169](https://github.com/TeamNewPipe/NewPipe/pull/13169): Fix audio ducking issue by using Android's automatic audio focus management
- Spring-shell
  - [https://github.com/spring-projects/spring-shell/pull/432#issuecomment-1144522860](https://github.com/spring-projects/spring-shell/pull/432#issuecomment-1144522860): add a feature to terminate spring-shell with `CTRL+D`
- gotty-client
  - [https://github.com/moul/gotty-client/pull/99](https://github.com/moul/gotty-client/pull/99): fix disconnection caused by not handling `syscall.EINTR`
  - fix basic auth. token base64 encoding
    - [https://github.com/moul/gotty-client/pull/105](https://github.com/moul/gotty-client/pull/105)
    - [https://github.com/moul/gotty-client/pull/108](https://github.com/moul/gotty-client/pull/108)
  - [https://github.com/moul/gotty-client/pull/110](https://github.com/moul/gotty-client/pull/110): get password without revealing it
- react-native-cache
  - [https://github.com/timfpark/react-native-cache/pull/25](https://github.com/timfpark/react-native-cache/pull/25): add a feature to support cache expiration
- discovery-zookeeper
  - [https://github.com/naver/discovery-zookeeper](https://github.com/naver/discovery-zookeeper)
  - elasticsearch plugin to discovery hosts in cluster based on information in znode of Zookeeper
- winstonjs
  - [https://github.com/winstonjs/winston/pull/1559](https://github.com/winstonjs/winston/pull/1559): fix confusing log message


---
# Open source communication

- [TeamNewPipe/NewPipe#9710](https://github.com/TeamNewPipe/NewPipe/issues/9710#issuecomment-3764631972): NewPipe Android audio ducking problem
- [apache/iceberg#10181](https://github.com/apache/iceberg/issues/10181#issuecomment-3568634698): How to avoid partition key sorting when inserting data into a partitioned Iceberg table?

---

# Translation

- [The Kerberos Protocol And Its Implementations](https://rtd-hadoop-security.readthedocs.io/ko/latest/kerberos.html)

---

# Presentation

- TossBank SLASH24: Building a Hadoop cluster with open source
  - https://toss.im/slash-24/sessions/5
  - https://www.youtube.com/watch?v=4BcSVF4bLtU
- NAVER DEVIEW 2021: Large scale multi-tenant secure Hadoop cluster growth experience sharing
  - https://deview.kr/2021/sessions/459
  - https://deview.kr/data/deview/session/attach/10_%EC%B4%88%EB%8C%80%EC%9A%A9%EB%9F%89%20%EB%A9%80%ED%8B%B0%ED%85%8C%EB%84%8C%ED%8A%B8%20%EC%8B%9C%ED%81%90%EC%96%B4%20%ED%95%98%EB%91%A1%20%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0%20%EC%84%B1%EC%9E%A5%ED%86%B5%20%EA%B2%BD%ED%97%98%EA%B8%B0.pdf
  - https://tv.naver.com/v/23650574
- NAVER DEVIEW 2017: Advanced Experiences in Multi-tenant Hadoop Cluster Operation
  - https://deview.kr/2017/schedule/193?lang=en
  - https://www.slideshare.net/deview/234-80881396
  - https://tv.naver.com/v/2297124
