<!-- frontmatter description="List of databases supported by dbvr." keywords="dbvr supported databases, dbeaver drivers" -->
<!-- META products: [CE, PRO] -->

dbvr uses the same database drivers and connectivity layer as DBeaver. This means it supports the same wide range of
databases, including relational databases, NoSQL systems, and cloud databases.

> Each database is associated with a **Driver ID**. You use this ID in command-line options such as:
> 
> - `--driver` in [`network-handlers`](network-handlers)
> - `--driver` in [`auth-models`](auth-models)

| Database                      | Driver ID                             |
|-------------------------------|---------------------------------------|
| Altibase                      | `Altibase`                            |
| Apache Arrow                  | `arrow`                               |
| Apache Calcite Avatica        | `apache_calcite_avatica`              |
| Apache Doris                  | `doris`                               |
| Apache Drill                  | `apache_drill`                        |
| Apache Hive                   | `apache_hive2`, `apache_hive4`        |
| Apache Ignite                 | `apache_ignite`                       |
| Apache IoTDB                  | `iotdb`                               |
| Apache Kylin                  | `apache_kylin`                        |
| Apache Kyuubi                 | `kyuubi_hive`                         |
| Apache Phoenix                | `phoenix_hbase`                       |
| Apache Spark                  | `spark_hive`                          |
| Athena                        | `aws_athena_jdbc_legacy`              |
| Athena                        | `aws_athena_jdbc_amazon_pro`          |
| Aurora DSQL                   | `aurora-dsql`                         |
| Azure Cosmos DB for Cassandra | `cosmos-cassandra`                    |
| Azure Cosmos DB for MongoDB   | `cosmos-mongodb`                      |
| Azure Cosmos DB for NoSQL     | `cosmos-nosql`                        |
| Azure SQL Server              | `azure-ee`                            |
| Babelfish via TDS (beta)      | `babelfish`                           |
| Cache                         | `cache`                               |
| Cassandra                     | `cql`                                 |
| ClickHouse                    | `com_clickhouse`, `yandex_clickhouse` |
| Cloudera Impala               | `cloudera_impala`                     |
| Cloudberry                    | `cloudberry-jdbc`                     |
| Cloudflare D1                 | `cloudflare_d1_jdbc`                  |
| CloudSQL - MySQL              | `gcp-mysql-jdbc`                      |
| CloudSQL - PostgreSQL         | `gcp-postgres-jdbc`                   |
| CloudSQL - SQL Server         | `gcp-sqlserver-jdbc`                  |
| CockroachDB                   | `postgres-cockroach-jdbc`             |
| Couchbase                     | `couchbase3`                          |
| Couchbase 5+                  | `couchbase3`                          |
| CouchDB                       | `couchdb`                             |
| CrateDB                       | `cratedb`, `postgres-cratedb-jdbc`    |
| CSV                           | `csv`                                 |
| DDL                           | `ddl`                                 |
| CUBRID                        | `cubrid_jdbc`                         |
| Dameng                        | `dameng`                              |
| Databricks OSS                | `databricks-oss`                      |
| Databend                      | `databend_jdbc`                       |
| DBF                           | `csvjdbc_dbf`                         |
| Db2 for z/OS                  | `db2_zos`                             |
| Db2 iSeries/AS 400 for IBM i  | `db2_iseries`                         |
| Db2 LUW                       | `db2`                                 |
| Denodo 8                      | `denodo8_jdbc`                        |
| Derby Embedded                | `derby`                               |
| Derby Server                  | `derby_server`                        |
| DocumentDB                    | `documentdb`                          |
| Dremio                        | `dremio`                              |
| DuckDB                        | `duckdb_jdbc`                         |
| DynamoDB                      | `dynamodb`                            |
| EDB                           | `postgres-edb-jdbc`                   |
| Elasticsearch                 | `elastic_search_jdbc`                 |
| etcd                          | `etcd`                                |
| Exasol                        | `exasol`                              |
| FerretDB                      | `ferretdb`                            |
| Firebird                      | `jaybird`                             |
| Firebird Embedded             | `jaybird_embedded`                    |
| Firestore                     | `firestore`                           |
| Fujitsu Enterprise Postgres   | `postgres-fujitsu-jdbc`               |
| GaussDB                       | `gaussdb-jdbc`                        |
| GBase 8s                      | `gbase8s`                             |
| Gemfire XD                    | `gemfire_xd`                          |
| GizmoSQL                      | `gizmosql`                            |
| Google AlloyDB                | `postgres-alloydb-jdbc`               |
| Google BigQuery (Legacy)      | `google_bigquery_jdbc_simba_pro`      |
| Google BigQuery               | `google_bigquery_jdbc_pro`            |
| Google Cloud Bigtable         | `bigtable`                            |
| Google Cloud Spanner          | `spanner_jdbc_official`               |
| Google Sheets                 | `googlesheets`                        |
| Greenplum                     | `greenplum-jdbc`                      |
| Greengage                     | `greengage-jdbc`                      |
| GreptimeDB                    | `greptime`                            |
| H2 Embedded                   | `h2_embedded`                         |
| H2 Embedded V.2               | `h2_embedded_v2`                      |
| H2 Embedded V.2.4+            | `h2_embedded_v3`                      |
| H2 Server                     | `h2_server`                           |
| H2GIS Embedded                | `h2gis_embedded`                      |
| H2GIS Server                  | `h2gis_server`                        |
| HANA                          | `sap_hana`                            |
| HSQL Embedded                 | `hsqldb_embedded`                     |
| HSQL Server                   | `hsqldb_server`                       |
| InfluxDB                      | `influxdb`                            |
| InfluxDB 2                    | `influxdb2`                           |
| InfluxDB 3                    | `arrow_influx`                        |
| Informix                      | `informix`                            |
| Ingres                        | `ingres`                              |
| InterSystems IRIS             | `iris`                                |
| IoTDB                         | `iotdb`, `timechoDB`                  |
| JDBCX                         | `jdbcx`                               |
| Jennifer                      | `jennifer_jdbc`                       |
| Kafka (ksqlDB)                | `kafka`                               |
| Keyspaces                     | `keyspaces`                           |
| Kingbase                      | `kingbase-jdbc`                       |
| Machbase                      | `machbase`                            |
| Manticore Search              | `manticore`                           |
| MariaDB                       | `mariaDB`                             |
| Materialize                   | `postgres-materialize-jdbc`           |
| MaxDB                         | `sap_maxdb`                           |
| Microsoft Fabric              | `ms-fabric`                           |
| Mimer SQL                     | `mimer`                               |
| MonetDB                       | `monetdb`                             |
| MongoDB                       | `cql`                                 |
| MS Access (UCanAccess)        | `msaccess_ucanaccess`                 |
| MySQL                         | `mysql8`, `mysql5`                    |
| MySQL (Old)                   | `mysql3`                              |
| NDB Cluster                   | `mysql_ndb`                           |
| Neo4j                         | `neo4j_jdbc_ee`                       |
| NetSuite                      | `netsuite`                            |
| Netezza                       | `netezza`                             |
| Neptune                       | `neptune`                             |
| NuoDB                         | `nuodb`                               |
| OceanBase                     | `alipay_oceanbase`                    |
| Ocient                        | `ocient_jdbc`                         |
| ODBC                          | `odbc`                                |
| OmniSci (formerly MapD)       | `omnisci_mapd`                        |
| Open Distro Elasticsearch     | `open_distro_elastic_search_jdbc`     |
| OpenEdge                      | `openedge_generic`                    |
| OpenSearch                    | `opensearch`                          |
| Oracle                        | `oracle_thin`, `oracle_10`            |
| OrientDB                      | `orientdb_jdbc`                       |
| Parquet                       | `parquet`                             |
| Pervasive SQL                 | `pervasive_jdbc`                      |
| PolarDB-X                     | `polardbx`                            |
| PostgreSQL                    | `postgres-jdbc`                       |
| PrestoDB                      | `presto_jdbc`                         |
| PrestoSQL                     | `prestosql_jdbc`                      |
| QMDB                          | `qmdb`                                |
| Raima                         | `raima`                               |
| Redis                         | `redis_jedis`                         |
| Redshift                      | `redshift-jdbc`                       |
| Redshift Serverless           | `redshift-jdbc`                       |
| RisingWave                    | `postgres-risingwave-jdbc`            |
| Salesforce                    | `salesforce_jdbc`                     |
| Salesforce Data Cloud         | `salesforce_datacloud_ee`             |
| ScyllaDB                      | `scylla-cassandra`                    |
| SingleStore                   | `singlestore`                         |
| SnappyData                    | `snappydata_store_client`             |
| Snowflake                     | `snowflake_jdbc_ee`                   |
| Solr                          | `apache_solrj`                        |
| SQream DB                     | `sqream_db`                           |
| SQL Server                    | `microsoft`                           |
| SQL Server (Old driver, jTDS) | `mssql_jtds_legacy`                   |
| SQLite                        | `sqlite_ee`                           |
| SQLite Crypt                  | `sqlite_crypt`                        |
| StarRocks                     | `starrocks`                           |
| Sybase jConnect               | `sybase_jconn_ee`                     |
| Sybase jTDS                   | `sybase_jtds`                         |
| TDengine                      | `tdengine`                            |
| TDengine Cloud                | `tdengine_cloud`                      |
| Teradata                      | `teradata`                            |
| TiDB                          | `tidb`                                |
| TiDB Cloud Lake               | `tidblake`                            |
| TimescaleDB                   | `postgres-timescale-jdbc`             |
| Timestream                    | `timestream`                          |
| TimechoDB                     | `timechoDB`                           |
| Timeplus                      | `timeplus_native`                     |
| Timeplus Proton               | `timeplus_proton`                     |
| Valkey                        | `valkey_jedis`                        |
| Trino                         | `trino_jdbc`                          |
| VeloDB                        | `velodb`                              |
| Vertica                       | `vertica-pro`                         |
| Virtuoso                      | `virtuoso_opensource`                 |
| XLSX                          | `xlsx`                                |
| YashanDB                      | `yashandb`                            |
| Yellowbrick                   | `yellowbrick-jdbc`                    |
| Yugabyte CQL                  | `cql`                                 |
| YugabyteDB                    | `postgres-yugabytedb-jdbc`            |
| YCQL                          | `cql`                                 |