cdnlogs doris table

## tcdn

```
CREATE TABLE `logs_tcdn` (
  `time` datetime NOT NULL,
  `return_code` smallint NULL,
  `request_time` int NULL,
  `EdgeResponseStatusCode` smallint NULL,
  `EdgeResponseTime` int NULL,
  `ISP` text NULL,
  `body_bytes_sent` bigint NULL,
  `client_ip` text NULL,
  `content_type` text NULL,
  `country` text NULL,
  `domain` text NULL,
  `hit_info` text NULL,
  `http_range` text NULL,
  `method` text NULL,
  `province` text NULL,
  `proxy_ip` text NULL,
  `refer_domain` text NULL,
  `refer_param` text NULL,
  `refer_protocol` text NULL,
  `refer_uri` text NULL,
  `remote_ip` text NULL,
  `remote_port` int NULL,
  `request_size` bigint NULL,
  `response_size` bigint NULL,
  `scheme` text NULL,
  `sent_http_content_range` text NULL,
  `server_addr` text NULL,
  `server_port` int NULL,
  `tls` text NULL,
  `unixtime` bigint NULL,
  `uri` text NULL,
  `uri_param` text NULL,
  `user_agent` text NULL,
  `user_info` text NULL,
  `uuid` text NULL,
  `via_info` text NULL,
  `xforwordfor` text NULL,
  `ClientIP` text NULL,
  `ClientISP` text NULL,
  `ClientRegion` text NULL,
  `ClientState` text NULL,
  `EdgeCacheStatus` text NULL,
  `EdgeInternalTime` int NULL,
  `EdgeResponseBytes` bigint NULL,
  `EdgeServerID` text NULL,
  `EdgeServerIP` text NULL,
  `OriginDNSResponseDuration` float NULL,
  `OriginIP` text NULL,
  `OriginRequestHeaderSendDuration` float NULL,
  `OriginResponseHeaderDuration` float NULL,
  `OriginResponseStatusCode` int NULL,
  `OriginSSLProtocol` text NULL,
  `OriginTCPHandshakeDuration` float NULL,
  `OriginTLSHandshakeDuration` float NULL,
  `RemotePort` int NULL,
  `RequestBytes` int NULL,
  `RequestHost` text NULL,
  `RequestID` text NULL,
  `RequestMethod` text NULL,
  `RequestProtocol` text NULL,
  `RequestRange` text NULL,
  `RequestReferer` text NULL,
  `RequestTime` datetime NULL,
  `RequestUA` text NULL,
  `RequestUrl` text NULL,
  `RequestUrlQueryString` text NULL,
  INDEX idx_domain (`domain`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_refer_domain (`refer_domain`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_refer_param (`refer_param`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_refer_uri (`refer_uri`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_request_size (`request_size`) USING INVERTED,
  INDEX idx_request_time (`request_time`) USING INVERTED,
  INDEX idx_response_size (`response_size`) USING INVERTED,
  INDEX idx_return_code (`return_code`) USING INVERTED,
  INDEX idx_uri (`uri`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_uri_param (`uri_param`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_user_agent (`user_agent`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_user_info (`user_info`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_xforwordfor (`xforwordfor`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_edge_server_id (`EdgeServerID`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_edge_rs_referer (`RequestReferer`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_edge_ua (`RequestUA`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_edge_rs_url (`RequestUrl`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_edge_rs_query_str (`RequestUrlQueryString`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true")
) ENGINE=OLAP
DUPLICATE KEY(`time`, `return_code`, `request_time`, `EdgeResponseStatusCode`, `EdgeResponseTime`)
AUTO PARTITION BY RANGE (date_trunc(`time`, 'day')) ()
DISTRIBUTED BY RANDOM BUCKETS 12
PROPERTIES (
"bloom_filter_columns" = "RequestID, uuid",
"dynamic_partition.enable" = "true",
"dynamic_partition.time_unit" = "day",
"dynamic_partition.time_zone" = "Asia/Shanghai",
"dynamic_partition.start" = "-14",
"dynamic_partition.end" = "0",
"dynamic_partition.prefix" = "p",
"dynamic_partition.buckets" = "12",
"dynamic_partition.create_history_partition" = "true",
"dynamic_partition.replication_num" = "1",
"replication_num" = "1",
"storage_medium" = "hdd",
"compression" = "ZSTD",
"compaction_policy" = "time_series",
"enable_single_replica_compaction" = "true"
);
```

## acdn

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
DISTRIBUTED BY RANDOM BUCKETS 2
PROPERTIES (
"bloom_filter_columns" = "uuid",
"dynamic_partition.enable" = "true",
"dynamic_partition.time_unit" = "day",
"dynamic_partition.time_zone" = "Asia/Shanghai",
"dynamic_partition.start" = "-14",
"dynamic_partition.end" = "0",
"dynamic_partition.prefix" = "p",
"dynamic_partition.buckets" = "2",
"dynamic_partition.create_history_partition" = "true",
"storage_medium" = "ssd",
"compression" = "ZSTD",
"light_schema_change" = "true",
"compaction_policy" = "time_series",
"dynamic_partition.replication_num" = "1",
"replication_num" = "1",
"enable_single_replica_compaction" = "true"
);
```

## wcdn

```
CREATE TABLE `logs_wcdn` (
  `time` datetime NOT NULL,
  `code` smallint NULL,
  `msec_dltime` int NULL,
  `body_size` bigint NULL,
  `cache` text NULL,
  `cdnip` text NULL,
  `channel` text NULL,
  `client_isp` text NULL,
  `client_state` text NULL,
  `host` text NULL,
  `method` text NULL,
  `http_range` text NULL,
  `referer` text NULL,
  `reqid` text NULL,
  `rp` text NULL,
  `rt` text NULL,
  `size` bigint NULL,
  `ua` text NULL,
  `uident` text NULL,
  `uname` text NULL,
  `url` text NULL,
  INDEX idx_reqid (`reqid`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_ua (`ua`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_url (`url`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_referer (`referer`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_channel (`channel`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true")
) ENGINE=OLAP
DUPLICATE KEY(`time`, `code`, `msec_dltime`)
AUTO PARTITION BY RANGE (date_trunc(`time`, 'day'))()
DISTRIBUTED BY RANDOM BUCKETS 4
PROPERTIES (
"dynamic_partition.enable" = "true",
"dynamic_partition.time_unit" = "day",
"dynamic_partition.time_zone" = "Asia/Shanghai",
"dynamic_partition.start" = "-14",
"dynamic_partition.end" = "0",
"dynamic_partition.prefix" = "p",
"dynamic_partition.buckets" = "4",
"dynamic_partition.create_history_partition" = "true",
"dynamic_partition.replication_num" = "1",
"replication_num" = "1",
"storage_medium" = "ssd",
"compression" = "ZSTD",
"light_schema_change" = "true",
"compaction_policy" = "time_series",
"enable_single_replica_compaction" = "true"
);
```

## bcdn

```
CREATE TABLE `logs_bcdn` (
  `time` datetime NOT NULL,
  `http_code` smallint NULL,
  `time_response` int NULL,
  `content_type` text NULL,
  `date` text NULL,
  `domain` text NULL,
  `http_method` text NULL,
  `http_version` text NULL,
  `ip` text NULL,
  `isp` text NULL,
  `parent_int` smallint NULL,
  `province` text NULL,
  `referer` text NULL,
  `request_id` text NULL,
  `request_length` bigint NULL,
  `server_ip` text NULL,
  `size_respone` bigint NULL,
  `status_cache` text NULL,
  `timezone` text NULL,
  `upstream_response_time` int NULL,
  `url` text NULL,
  `user_agent` text NULL,
  INDEX idx_domain (`domain`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_referer (`referer`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_url (`url`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_ua (`user_agent`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true")
) ENGINE=OLAP
DUPLICATE KEY(`time`, `http_code`, `time_response`)
AUTO PARTITION BY RANGE (date_trunc(`time`, 'day'))()
DISTRIBUTED BY RANDOM BUCKETS 3
PROPERTIES (
"dynamic_partition.enable" = "true",
"dynamic_partition.time_unit" = "day",
"dynamic_partition.time_zone" = "Asia/Shanghai",
"dynamic_partition.start" = "-14",
"dynamic_partition.end" = "0",
"dynamic_partition.prefix" = "p",
"dynamic_partition.buckets" = "3",
"dynamic_partition.create_history_partition" = "true",
"dynamic_partition.replication_num" = "1",
"replication_num" = "1",
"storage_medium" = "hdd",
"compression" = "ZSTD",
"light_schema_change" = "true",
"compaction_policy" = "time_series",
"enable_single_replica_compaction" = "true"
);
```

## akamai

```
CREATE TABLE `logs_akamai` (
  `time` datetime NOT NULL,
  `statusCode` int NULL,
  `downloadTime` int NULL,
  `ua` text NULL,
  `breadcrumbs` text NULL,
  `bytes` bigint NULL,
  `cacheStatus` boolean NULL,
  `cacheable` tinyint NULL,
  `city` text NULL,
  `cliIP` text NULL,
  `country` text NULL,
  `customField` text NULL,
  `dnsLookupTimeMSec` int NULL,
  `edgeIP` text NULL,
  `errorCode` text NULL,
  `isMidgress` tinyint NULL,
  `proto` text NULL,
  `queryStr` text NULL,
  `range` text NULL,
  `referer` text NULL,
  `reqEndTimeMSec` int NULL,
  `reqHost` text NULL,
  `reqMethod` text NULL,
  `reqPath` text NULL,
  `reqTimeSec` text NULL,
  `rspContentLen` bigint NULL,
  `rspContentType` text NULL,
  `securityRules` text NULL,
  `throughput` float NULL,
  `timeToFirstByte` int NULL,
  `tlsVersion` text NULL,
  `transferTimeMSec` int NULL,
  `turnAroundTimeMSec` int NULL,
  `version` smallint NULL,
  INDEX idx_error_code (`errorCode`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_req_host (`reqHost`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_req_path (`reqPath`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_query_str (`queryStr`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_referer (`referer`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true")
) ENGINE=OLAP
DUPLICATE KEY(`time`, `statusCode`, `downloadTime`)
AUTO PARTITION BY RANGE (date_trunc(`time`, 'day'))()
DISTRIBUTED BY RANDOM BUCKETS 2
PROPERTIES (
"bloom_filter_columns" = "customField",
"dynamic_partition.enable" = "true",
"dynamic_partition.time_unit" = "day",
"dynamic_partition.time_zone" = "Asia/Shanghai",
"dynamic_partition.start" = "-14",
"dynamic_partition.end" = "0",
"dynamic_partition.prefix" = "p",
"dynamic_partition.buckets" = "2",
"dynamic_partition.create_history_partition" = "true",
"dynamic_partition.replication_num" = "1",
"replication_num" = "1",
"storage_medium" = "hdd",
"compression" = "ZSTD",
"light_schema_change" = "true",
"compaction_policy" = "time_series",
"enable_single_replica_compaction" = "true"
);
```

## ecdn

```
CREATE TABLE `logs_ecdn` (
  `time` datetime NOT NULL,
  `return_code` smallint NULL,
  `request_time` int NULL,
  `upstream_status` int NULL,
  `body_bytes_sent` bigint NULL,
  `client_ip` text NULL,
  `domain` text NULL,
  `http_range` text NULL,
  `method` text NULL,
  `remote_ip` text NULL,
  `request_size` bigint NULL,
  `scheme` text NULL,
  `uri` text NULL,
  `uri_param` text NULL,
  `user_agent` text NULL,
  `cdn_source` text NULL,
  `http_EEO_Origin_Domain` text NULL,
  `uuid` text NULL,
  `refer` text NULL,
  `upstream_ip` text NULL,
  `upstream_port` int NULL,
  `upstream_response_time` int NULL,
  `log_type` text NULL,
  `log_file` text NULL,
  `host` text NULL,
  `message` text NULL,
  `geoip` variant NULL,
  INDEX idx_return_code (`return_code`) USING INVERTED,
  INDEX idx_request_size (`request_size`) USING INVERTED,
  INDEX idx_request_time (`request_time`) USING INVERTED,
  INDEX idx_body_bytes_sent (`body_bytes_sent`) USING INVERTED,
  INDEX idx_upstream_status (`upstream_status`) USING INVERTED,
  INDEX idx_host (`host`) USING INVERTED,
  INDEX idx_upstream_response_time (`upstream_response_time`) USING INVERTED,
  INDEX idx_domain (`domain`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_refer (`refer`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_uri (`uri`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_uri_param (`uri_param`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_user_agent (`user_agent`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_log_file (`log_file`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true"),
  INDEX idx_message (`message`) USING INVERTED PROPERTIES("lower_case" = "true", "parser" = "unicode", "support_phrase" = "true")
) ENGINE=OLAP
DUPLICATE KEY(`time`, `return_code`, `request_time`, `upstream_status`)
AUTO PARTITION BY RANGE (date_trunc(`time`, 'day'))()
DISTRIBUTED BY RANDOM BUCKETS AUTO
PROPERTIES (
"bloom_filter_columns" = "uuid",
"dynamic_partition.enable" = "true",
"dynamic_partition.time_unit" = "day",
"dynamic_partition.time_zone" = "Asia/Shanghai",
"dynamic_partition.start" = "-14",
"dynamic_partition.end" = "0",
"dynamic_partition.prefix" = "p",
"dynamic_partition.buckets" = "12",
"dynamic_partition.create_history_partition" = "true",
"dynamic_partition.replication_num" = "1",
"replication_num" = "1",
"storage_medium" = "hdd",
"compression" = "ZSTD",
"estimate_partition_size" = "60G",
"light_schema_change" = "true",
"compaction_policy" = "time_series",
"enable_single_replica_compaction" = "true"
);
```

