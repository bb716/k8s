Apache doris

---

[TOC]

## 简介

详情参考[官网文档](https://doris.apache.org/zh-CN/docs/3.x/gettingStarted/what-is-apache-doris)，这里将Apache Doris用于日志和trace数据存储，以下集群规划和表设计均基于此基础，

日志量：x GB/天

Trace：x GB/天



## 安装部署

### 准备工作

#### 软硬件要求

| 检查项   | 建议配置                        | 其他说明          |
| -------- | :------------------------------ | ----------------- |
| CPU      | 支持AVX2指令集                  | cat /proc/cpuinfo |
| 内存     | 内存至少是CPU核数的4倍，建议8倍 |                   |
| 存储     | 热数据SSD，冷数据对象存储(cos)  |                   |
| 文件系统 | XFS                             |                   |
| 网卡     | 10GiE以上                       |                   |
| JDK      | JDK17，jdk-17.0.10以后版本      | 用于doris3.0+版本 |
| 操作系统 |                                 | 见下文            |

操作系统

- 关闭swap

- 关闭透明大页 
  -  echo madvise > /sys/kernel/mm/transparent_hugepage/enabled 
  - echo madvise > /sys/kernel/mm/transparent_hugepage/defrag 
- CPU不使用省电模式  echo 'performance' | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor 
- 系统足够大文件句柄数 
  -  \* soft nofile 1000000 
  - \* hard nofile 1000000 
- 增加虚拟内存区域，vm.max_map_count = 2000000 
- 网络连接溢出时自动重置新连接，net.ipv4.tcp_abort_on_overflow=1 
- 时间NTP服务

#### 集群规划

Apache Doris数据分布，表--->分区--->分桶--->分片(物理文件`Tablet`)，一个桶对应一个分片

影响因素

- 数据存储量
- 数据分区
- 数据分桶，**特别需要关注，单bucket大小理论无限制大小，但是建议1GB~10GB，过小或者过大都会对系统稳定性有影响**
- 表类型，Duplicate
- 字段类型
  - 优先选择整型，因为整型计算和查找效率远高于字符串
  - 对于 VARCHAR 和 STRING 类型的长度，够用即可
  - 对于不同长度的整型类型的选择原则，够用即可
- 索引
  - 日志字段message，使用倒排索引
  - 高基数字段使用BloomFilter索引，比如trace_id，request_id等，数据基数要在一半左右
- 存算模型，存算分离，数据存储到对象存储中
- 数据压缩算法，zstd
- 压缩策略，time_series
- 分片策略



**数据存储量**

当前ES日志存储不超过14天，总量40T，Doris采用`列式存储`模型来组织和存储数据，这里选择`zstd`，支持的压缩算法如下

![image-20251104155832029](./images/image-20251104155832029.png)



**数据分区**

分区类型

- Range
- List

分区模式

- [手动分区](https://doris.apache.org/zh-CN/docs/3.x/table-design/data-partitioning/manual-partitioning)
- [动态分区](https://doris.apache.org/zh-CN/docs/3.x/table-design/data-partitioning/dynamic-partitioning)，根据时间调度规则自动创建分区，但写入数据时不会按需创建分区，应用于日志管理、时序数据管理等场景
- [自动分区](https://doris.apache.org/zh-CN/docs/3.x/table-design/data-partitioning/auto-partitioning)，数据写入时，系统根据需要自动创建相应的分区，使用时注意脏数据生成过多的分区

日志存储使用Range分区类型，按照时间`time(DATETIME)`分区，以`DAY`动态分区



**数据分桶**

[官网文档](https://doris.apache.org/zh-CN/docs/3.x/table-design/data-partitioning/data-bucketing)

分桶方式

- Hash
- Random，只有`DUPLICATE`表可以使用该分区，`可以启用单分片导入模式（设置`load_to_single_tablet`为`true`）

分桶键

> 只有Hash分桶需要选择分桶键，Random分桶不需要选择分桶键

分桶数量

在 Doris 中，一个 bucket 会被存储为一个物理文件（tablet）。一个表的 Tablet 数量等于 partition_num（分区数）乘以 bucket_num（分桶数），一旦指定 Partition 的数量，便不可更改。

手动设置分桶

![image-20251031190732652](./images/image-20251031190732652.png)

自动分桶

![image-20251031190933868](./images/image-20251031190933868.png)

这里选择`自动分桶`。

### 部署工作

部署模型，存算分离，需要的组件：`FoundationDB`、`FE`、`BE`。

### 硬件评估

**1.写入资源评估公式**

- `平均写入吞吐 = 日增数据量 / 86400 s`
- `峰值写入吞吐 = 平均写入吞吐 * 写入吞吐峰值 / 均值比`
- `峰值写入所需 CPU 核数 = 峰值写入吞吐 / 单核写入吞吐`

**2.存储资源评估公式**，`所需存储空间 = 日增数据量 / 压缩率 * 副本数 * 数据存储周期`

**3.查询资源**，查询的资源消耗随查询量和复杂度而异，建议初始预留 50% 的 CPU 资源用于查询，再根据实际测试情况进行调整

**4.汇总资源**，由第 1 步和第 3 步估算出所需 CPU 核数后，除以单机 CPU 核数，估算出 BE 服务器数量，再根据 BE 服务器数量和第 2 步的结果，估算出每台 BE 服务器所需存储空间，然后分摊到 4～12 块数据盘，计算出单盘存储容量

以每天新增 100 TB 数据量（压缩前）、5 倍压缩率、2 副本、热数据存储 3 天、冷数据存储 30 天、写入吞吐峰值 / 均值比 200%、单核写入吞吐 10 MB/s、查询预留 50% CPU 资源为例，可估算出：

**存算一体模式**

- FE：3 台服务器，每台配置 16 核 CPU、64 GB 内存、1 块 100 GB SSD 盘
- BE：30 台服务器，每台配置 32 核 CPU、256 GB 内存、8 块 625 GB SSD 盘
- S3 对象存储空间：即为预估冷数据存储空间，540 TB

**存算分离模式**

- FE：3 台服务器，每台配置 16 核 CPU、64 GB 内存、1 块 100 GB SSD 盘
- BE：15 台服务器，每台配置 32 核 CPU、256 GB 内存、8 块 680 GB SSD 盘
- S3 对象存储空间：即为预估冷数据存储空间，600 TB

使用存算分离模式，写入和热数据存储只需要 1 副本，能够显著降低成本。

![image-20251104205929910](./images/image-20251104205929910.png)

以我们实际日志存储计算

14天总量40T，每日增量取3T，峰值比200%，单核CPU吞吐10MB/s，压缩比5，副本2(**`存储分离不需要`**)，热数据1个月，冷数据6个月

**平均写入吞吐** = 3T / 86400s =~ 34.7MB/s

**峰值写入吞吐** = 34.7 MB/s * 200% =69.4MB/s

**峰值写入所需CPU** = 69.4MB/s / 10MB/s = 6.94 =~ 7

写入CPU：读取CPU：数据压缩CPU = 1:2:1，**总CPU** = 峰值写入所需CPU * 4 = 28

| 指标                     | 存储分离 | 存算一体 | 说明                                  |
| ------------------------ | -------- | -------- | ------------------------------------- |
| 日增量（TB）             | 3        | 3        |                                       |
| 压缩比                   | 5        | 5        |                                       |
| 副本数                   | 1        | 2        |                                       |
| 热数据存储周期           | 30       | 30       |                                       |
| 冷数据存储周期           | 180      | 180      |                                       |
| 写入吞吐峰值比           | 200%     | 200%     |                                       |
| 单核CPU写入吞吐（MB）    | 10       | 10       |                                       |
| 平均写入吞吐（MB）       | 34.7     | 34.7     |                                       |
| 峰值写入吞吐（MB）       | 69.4     | 69.4     |                                       |
| 峰值写入所需CPU核数      | 7        | 7        |                                       |
| 查询预留CPU百分比        | 50%      | 50%      |                                       |
| 所需CPU总核数            | 28       | 28       | 写入CPU：读取CPU：数据压缩CPU = 1:2:1 |
| 热数据存储（TB）         | 18       | 36       |                                       |
| 冷数据存储（TB）         | 128      | 256      |                                       |
| 预估BE服务器数           | 4        | 8        |                                       |
| 预估BE每台存储空间（TB） | 6.4      | 6.4      | 30%预留存储空间，每台服务器挂载10块盘 |
| 单台BE服务器核数         | 8        | 8        |                                       |
| 单台BE服务器内存（GB）   | 32       | 32       | 内存：CPU=8:1                         |



### 监控



## 数据库表



## 运维维护



### 集群管理

#### 集群升级



#### 弹性扩缩容



### 负载管理



### 容灾管理



### 配置管理

#### 配置优化

be优化

```
# 开启行缓存
disable_storage_row_cache = false #默认 true
row_cache_mem_limit = 20% #默认20%
# 开启page缓存
disable_storage_page_cache = false # 默认 false
# 查询缓存
query_cache_max_size_mb = 512 # 默认256
query_cache_size = 1024 # 默认 512
storage_root_path = /path/to/dir1;/path/to/dir2;...;/path/to/dir12 #热数据目录
enable_file_cache = true
file_cache_path = [{"path": "/mnt/datadisk0/file_cache", "total_size":53687091200, "query_limit": "10737418240"},{"path": "/mnt/datadisk1/file_cache", "total_size":53687091200,"query_limit": "10737418240"}]
write_buffer_size = 1073741824 #增加写入缓冲区（buffer）的文件大小，减少小文件和随机 I/O 操作，提升性能
max_tablet_version_num = 20000
max_cumu_compaction_threads = 8
inverted_index_compaction_enable = true
enable_segcompaction = false 
enable_ordered_data_compaction = false
enable_compaction_priority_scheduling = false
total_permits_for_compaction_score = 200000
disable_storage_page_cache = true 
inverted_index_searcher_cache_limit = 30%
inverted_index_cache_stale_sweep_time_sec = 3600 
index_cache_entry_stay_time_after_lookup_s = 3600
enable_inverted_index_cache_on_cooldown = true
enable_write_index_searcher_cache = false
tablet_schema_cache_recycle_interval = 3600 
segment_cache_capacity = 20000
inverted_index_ram_dir_enable = true
pipeline_executor_size = 24 
doris_scanner_thread_pool_thread_num = 48
scan_thread_nice_value = 5
string_type_length_soft_limit_bytes = 10485760
trash_file_expire_time_sec = 300 
path_gc_check_interval_second = 900 
path_scan_interval_second = 900
```

fe优化

```
enable_sql_cache = true
enable_query_cache = true
enable_partition_cache = true
enable_local_replica_selection_fallback = true
enable_local_replica_selection = true
max_running_txn_num_per_db = 10000
streaming_label_keep_max_second = 3600
label_keep_max_second = 7200
enable_round_robin_create_tablet = true
tablet_rebalancer_type = partition
autobucket_min_buckets = 10
max_backend_heartbeat_failure_tolerance_count = 10
```

示例：fe配置

```
http_port = 8030
rpc_port = 9020
query_port = 9030
edit_log_port = 9010
meta_dir = /data1/doris/fe/doris-meta
priority_networks = 172.16.251.0/24
LOG_DIR = /data/apps/doris/fe/log
sys_log_dir = /data/apps/doris/fe/log
sys_log_roll_num = 3
sys_log_enable_compress = true
audit_log_roll_num = 7
audit_log_enable_compress = true
JAVA_HOME = /data/apps/doris/java17
lower_case_table_names = 0

max_running_txn_num_per_db = 10000
streaming_label_keep_max_second = 3600
label_keep_max_second = 7200
enable_round_robin_create_tablet = true
tablet_rebalancer_type = partition
autobucket_min_buckets = 10
max_backend_heartbeat_failure_tolerance_count = 10
enable_sql_cache = true
enable_query_cache = true
enable_partition_cache = true
enable_local_replica_selection_fallback = true
enable_local_replica_selection = true
```

示例：be配置

```
be_port = 9060
webserver_port = 8040
heartbeat_service_port = 9050
brpc_port = 8060
priority_networks = 172.16.251.0/24
LOG_DIR = /data/apps/doris/be/log
sys_log_dir = /data/apps/doris/be/log
sys_log_roll_num = 3
be_node_role = mix
storage_root_path = /data1/doris/be;/data2/doris/be
enable_file_cache = true
file_cache_path = [{"path":"/data1/doris/be-file-cache","total_size":53687091200,"query_limit":10737418240},{"path":"/data2/doris/be-file-cache","total_size":53687091200,"query_limit":10737418240}]
JAVA_HOME = /data/apps/doris/java17
lower_case_table_names = 0
write_buffer_size = 1073741824
max_tablet_version_num = 20000
max_cumu_compaction_threads = 1
inverted_index_compaction_enable = true
enable_segcompaction = false 
enable_ordered_data_compaction = false
enable_compaction_priority_scheduling = false
total_permits_for_compaction_score = 200000
disable_storage_page_cache = false
inverted_index_searcher_cache_limit = 30%
inverted_index_cache_stale_sweep_time_sec = 3600 
index_cache_entry_stay_time_after_lookup_s = 3600
enable_inverted_index_cache_on_cooldown = true
enable_write_index_searcher_cache = false
tablet_schema_cache_recycle_interval = 3600 
segment_cache_capacity = 20000
inverted_index_ram_dir_enable = true
pipeline_executor_size = 3 
doris_scanner_thread_pool_thread_num = 6
scan_thread_nice_value = 5
string_type_length_soft_limit_bytes = 10485760
trash_file_expire_time_sec = 300 
path_gc_check_interval_second = 900 
path_scan_interval_second = 900
max_base_compaction_threads = 2
query_cache_max_size_mb = 512
query_cache_size = 1024
row_cache_mem_limit = 20%
disable_storage_row_cache = false
```

示例：建表

> 实际中，如果数据量无法确定，建议使用自动分区和自动分桶，doris 3.1.2以上版本支持，自动分桶 DISTRIBUTED BY RANDOM BUCKETS AUTO，使用此功能时，Doris 将假设表的数据导入是按照时间顺序增量的，每次导入仅涉及一个分区。即是说，这种用法仅推荐用于逐批次增量导入的表

```
CREATE TABLE `logs_acdn` (
  `time` datetime NOT NULL,
  `return_code` smallint NULL,
  `request_time` int NULL,
  `domain` text NULL,
  `uri` text NULL,
  `ISP` text NULL,
  `body_bytes_sent` bigint NULL,
  `content_type` text NULL,
  `country` text NULL,
  `hit_info` text NULL,
  `http_range` text NULL,
  `method` text NULL,
  `provice` text NULL,
  `refer_domain` text NULL,
  `refer_param` text NULL,
  `refer_protocol` text NULL,
  `refer_uri` text NULL,
  `remote_port` int NULL,
  `request_size` bigint NULL,
  `response_size` bigint NULL,
  `scheme` text NULL,
  `sent_http_content_range` text NULL,
  `server_port` int NULL,
  `unixtime` bigint NULL,
  `uri_param` text NULL,
  `user_agent` text NULL,
  `user_info` text NULL,
  `uuid` text NULL,
  `via_info` text NULL,
  `xforwordfor` text NULL,
  `client_ip` ipv4 NULL,
  `proxy_ip` ipv4 NULL,
  `remote_ip` ipv4 NULL,
  `server_addr` ipv4 NULL,
  INDEX idx_domain (`domain`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_uri_param (`uri_param`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_uri (`uri`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_refer_uri (`refer_uri`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_refer_domain (`refer_domain`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_xforwordfor (`xforwordfor`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_ua (`user_agent`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true")
) ENGINE=OLAP
DUPLICATE KEY(`time`, `return_code`, `request_time`)
AUTO PARTITION BY RANGE (date_trunc(`time`, 'day')) ()
DISTRIBUTED BY RANDOM BUCKETS 2 # 如果自动分桶，DISTRIBUTED BY RANDOM BUCKETS AUTO
PROPERTIES (
"bloom_filter_columns" = "uuid",
"dynamic_partition.enable" = "true",
"dynamic_partition.time_unit" = "day",
"dynamic_partition.start" = "-14",
"dynamic_partition.end" = "0",
"dynamic_partition.prefix" = "p",
"dynamic_partition.buckets" = "2",
"dynamic_partition.create_history_partition" = "true",
"dynamic_partition.replication_num" = "1",
"replication_num" = "1",
"storage_medium" = "ssd",
"compression" = "zstd",
"compaction_policy" = "time_series",
"enable_single_replica_compaction" = "true"
);
```





### 故障诊断处理







## 使用说明

### SelectDB Studio



### Grafana Dashboard



### SelectDB Manager





## 问题汇总

Q：集群升级

集群升级后，日志消费不处理日志，重启消费者

