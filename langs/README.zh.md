<p align="center">
  <img src="../docs/logo_2/icon.svg" alt="ZedSearch" width="128" height="128">
</p>

[![CI](https://github.com/vcaesar/zedsearch/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/vcaesar/zedsearch/actions/workflows/ci.yml)
[![Nightly](https://github.com/vcaesar/zedsearch/actions/workflows/nightly.yml/badge.svg?branch=dev)](https://github.com/vcaesar/zedsearch/actions/workflows/nightly.yml)
[![Release](https://github.com/vcaesar/zedsearch/actions/workflows/release.yml/badge.svg)](https://github.com/vcaesar/zedsearch/actions/workflows/release.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/vcaesar/zedsearch.svg)](https://pkg.go.dev/github.com/vcaesar/zedsearch)
[![Go Version](https://img.shields.io/github/go-mod/go-version/vcaesar/zedsearch)](../go.mod)
[![golangci-lint](https://img.shields.io/badge/linter-golangci--lint-blue)](https://golangci-lint.run/)
[![Release](https://img.shields.io/github/v/release/vcaesar/zedsearch)](https://github.com/vcaesar/zedsearch/releases/latest)
[![Docs](https://img.shields.io/badge/Docs-Docs-green)](../docs/web/index.md) [![codecov](https://codecov.io/gh/vcaesar/zedsearch/graph/badge.svg)](https://app.codecov.io/gh/vcaesar/zedsearch)
<a href="https://discord.gg/535uZPakJw"><img src="https://img.shields.io/discord/1484658282777018551.svg?logo=discord&logoColor=white&label=Discord&color=5865F2" alt="Join the Discord chat at https://discord.gg/535uZPakJw"></a>

[English](../README.md) | 简体中文 | [繁體中文](README.zht.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Español](README.es.md) | [Русский](README.ru.md) | [Português](README.pt.md)

# ZedSearch

ZedSearch 是一个进行全文索引和向量索引的搜索引擎，也是一个面向可观测性的云原生平台，涵盖日志、指标、链路追踪、分析、监控与 AI。
它是 Elasticsearch、OpenSearch、Datadog、Splunk 的轻量级替代品，只需一小部分资源即可运行。
它使用 [vcaesar/riot](https://github.com/vcaesar/riot) 作为底层索引库。

与需要理解和调整几十个参数的 Elasticsearch 相比，它非常简单且易于运维。你可以在 1 分钟内启动并运行 ZedSearch。

如果你只通过 API 写入和搜索数据，它可以直接替代 Elasticsearch。ZedSearch 不支持 Kibana，但提供了自己的 UI。

<!-- 观看下面的视频，快速了解 ZedSearch 的演示。 -->
<!-- [![Zed Youtube](../screenshots/zed-youtube.jpg)](https://www.youtube.com/watch?v=aZXtuVjt1ow) -->

# 文档

文档地址：[docs/web](../docs/web/index.md)，API 文档：[zedsearch-docs](https://github.com/zedsearch/zedsearch-docs) 或 [docs](../docs/docs.go)

# SDK

[sdk-go](https://github.com/vcaesar/zed-go), [sdk-node](https://github.com/vcaesar/zed-node), [sdk-python](https://github.com/vcaesar/zed-python), [sdk-java](https://github.com/vcaesar/zed-java) 等

## Homebrew

macOS 和 Linux，通过 [vcaesar/homebrew-tap](https://github.com/vcaesar/homebrew-tap) 安装：

```sh
brew install vcaesar/tap/zedsearch
```

## Docker

镜像发布在 [Docker Hub](https://hub.docker.com/r/riotgo/zedsearch)，名称为 `riotgo/zedsearch`（linux/amd64、linux/arm64、linux/arm/v7）：

运行前，请将环境变量 `ZED_FIRST_ADMIN_PASSWORD` 设置为所选密码：

```sh
docker run -d --name zedsearch \
    -p 4080:4080 \
    -v zedsearch-data:/data -e ZED_DATA_PATH=/data \
    -e ZED_FIRST_ADMIN_USER="admin" \
    -e ZED_FIRST_ADMIN_PASSWORD="your_password_zed#123" \
    riotgo/zedsearch:latest
```

命名卷 `zedsearch-data` 可由容器用户（uid 10001）写入；如需改用宿主机目录，请先运行 `mkdir -p ./data && sudo chown 10001:10001 ./data`，再挂载 `-v "$PWD/data:/data"`。

## 集群

各节点共享一个 etcd，并在彼此之间分配索引的所有权，支持副本与故障转移；任意节点都可处理任意请求。每个节点需要唯一的 `ZED_CLUSTER_NODE_ID`、其他节点可访问的 `ZED_CLUSTER_ADVERTISE_ADDR`，以及相同的 `ZED_CLUSTER_SECRET`。模型、配置与限制详见 [pkg/cluster](../pkg/cluster/README.md)。

### Docker

```sh
# Use your own admin password and a fresh cluster secret for every deployment.
ZED_PASSWORD='your_password_zed#123'
ZED_SECRET="$(openssl rand -hex 32)"

docker network create zed
docker run -d --name zed-etcd --network zed --restart unless-stopped \
    -v zed-etcd-data:/etcd-data quay.io/coreos/etcd:v3.7.3 etcd \
    --listen-client-urls http://0.0.0.0:2379 --advertise-client-urls http://zed-etcd:2379 \
    --data-dir /etcd-data

# Node to node traffic, with the secret, is plain HTTP on the private network "zed",
# so ports are published on localhost only. Across hosts use an encrypted network, or
# advertise https:// addresses and serve them: ZED_SERVER_TLS_CERTIFICATE_FILE and
# ZED_SERVER_TLS_KEY_FILE on every node (or a TLS proxy in front of it), with a
# certificate the other nodes trust (system roots, or a private CA added with
# SSL_CERT_FILE / SSL_CERT_DIR as k8s/cluster.yaml does).
# --restart retries a node that started before etcd.
for i in 1 2 3; do
  docker run -d --name zed$i --network zed -p 127.0.0.1:408$i:4080 --restart unless-stopped \
    -v zed$i-data:/data -e ZED_DATA_PATH=/data \
    -e ZED_FIRST_ADMIN_USER="admin" -e ZED_FIRST_ADMIN_PASSWORD="$ZED_PASSWORD" \
    -e ZED_CLUSTER_ENABLE=true -e ZED_CLUSTER_NAME=prod -e ZED_CLUSTER_NODE_ID=node-$i \
    -e ZED_CLUSTER_ADVERTISE_ADDR=http://zed$i:4080 -e ZED_CLUSTER_SECRET="$ZED_SECRET" \
    -e ZED_ETCD_ENDPOINTS=http://zed-etcd:2379 \
    riotgo/zedsearch:latest
done

curl --retry 10 --retry-connrefused -u admin:"$ZED_PASSWORD" http://localhost:4081/api/cluster/nodes

# Back up the shared metadata in zed-etcd-data; the copy runs only after a successful save.
docker exec zed-etcd etcdctl snapshot save /etcd-data/snapshot.db &&
  docker cp zed-etcd:/etcd-data/snapshot.db ./etcd-snapshot.db

# Restore with every node stopped: `etcdutl snapshot restore` into a new volume, then
# empty the in-sync sets before the nodes start, since a replica listed in an old
# snapshot may have missed later writes. Steps: pkg/cluster/README.md, "Backup and restore".
```

### Kubernetes

[k8s/cluster.yaml](../k8s/cluster.yaml) 在 Service `zedsearch` 之后运行一个三节点 StatefulSet `zedsearch-cluster`，并附带单节点 etcd（生产环境请运行三个成员）：

```sh
# needs cert-manager for the node TLS certificates; nodes serve HTTPS
kubectl create namespace zedsearch
kubectl -n zedsearch create secret generic zedsearch-admin \
    --from-literal=ZED_FIRST_ADMIN_USER=admin --from-literal=ZED_FIRST_ADMIN_PASSWORD='your_password_zed#123'
kubectl -n zedsearch create secret generic zedsearch-cluster \
    --from-literal=ZED_CLUSTER_SECRET="$(openssl rand -hex 32)"
kubectl apply -f k8s/cluster.yaml
kubectl -n zedsearch wait --for=jsonpath='{.status.readyReplicas}'=3 statefulset/zedsearch-cluster --timeout=10m
kubectl -n zedsearch port-forward svc/zedsearch 4080:4080 &
kubectl -n zedsearch get secret zedsearch-tls -o jsonpath='{.data.ca\.crt}' | base64 -d > zedsearch-ca.crt

curl --retry 10 --retry-connrefused --cacert zedsearch-ca.crt -u admin:'your_password_zed#123' https://localhost:4080/api/cluster/nodes
```

# 为什么选择 ZedSearch

Elasticsearch 及同类引擎都是非常优秀的产品，但它们复杂，需要大量内存和其他资源，并背负着十多年的设计历史。
我构建 ZedSearch，是为了让全文与向量搜索、可观测性和数据分析无需大量工作就能更轻松、更快速且免费地使用。

# 特性

go + gin（或使用 `-tags fiber` 切换为 fiber v3）+ react

1. 查询速度快，索引文件更小
2. 提供全文索引和向量索引能力
3. 单个二进制文件即可安装和运行。Releases 中提供多个平台的二进制文件。
4. 使用 React 编写的数据查询 Web UI（嵌入在二进制文件中）
5. 兼容 Elasticsearch 的数据写入 API（单条记录和批量 API）
6. 开箱即用的身份认证
7. 无模式（Schema less）—— 无需预先定义 schema，同一索引中的不同文档可以拥有不同的字段。
8. 索引可存储在磁盘、S3、MinIO 等
9. 聚合以及广泛的 Elasticsearch API 兼容性，支持完整功能
10. 多语言分析，包括中日韩（CJK）
11. 可选启用的[日志索引](../pkg/logs/README.md)，支持事件时间规范化和日志搜索默认配置，可写入 JSON、Splunk HEC、Loki、OTLP/HTTP JSON（兼容 OpenObserve）及 Logstash 事件
12. kNN 向量搜索和地理查询（`geo_distance`、`geo_bounding_box`、`geo_polygon`、`geo_shape`）
13. 融合全文与 kNN 命中的混合搜索：Elasticsearch `rrf` 和 `linear` 检索器（权重、`minmax`/`l2_norm`）、旧版 `rank.rrf`，以及带内联 `search_pipeline`（`normalization-processor`、`score-ranker-processor` RRF）的 OpenSearch `hybrid` 查询
14. 通过 Elasticsearch SQL API（`/es/_sql`, `/api/_sql`, `/es/_sql/translate`）执行 SQL 查询：`SELECT … WHERE` (`LIKE`, `IN`, `BETWEEN`, `IS NULL`, `MATCH()`, `QUERY()`), `COUNT`/`SUM`/`AVG`/`MIN`/`MAX`, `GROUP BY` (`HISTOGRAM`, `DATE_HISTOGRAM`), `HAVING`, `ORDER BY`, `LIMIT`，输出 JSON、txt、csv 或 tsv；并支持将 MySQL `CREATE TABLE` [schema 用作 mappings](../docs/sql-mappings.md)
15. 高可用[集群](../pkg/cluster/README.md)：基于 etcd 协调的分区所有权、带 fencing 的切换、副本以及 scatter-gather 搜索
16. 通过 OTLP/HTTP 导出 OpenTelemetry 追踪（`zed_tracing_enable`）；每个请求都有跨节点传递的 `X-Trace-Id`
17. 数据分层：hot（本地磁盘）、warm（对象存储）和 cold（只读对象存储，所有节点共享），可通过 `/api/index/{index}/_tier` 或索引生命周期（`warm_after`、`cold_after`、`delete_after`）及 ILM 策略（`/es/_ilm/policy`）切换
18. 同义词集（`/es/_synonyms`），支持重新加载搜索分析器；查询规则（`/es/_query_rules`）可置顶或排除文档
19. [排序学习](../docs/learning-to-rank.md)（Learning to rank）重打分，支持线性、树和 XGBoost 模型（`/es/_ml/trained_models`），纯 Go 实现
20. 更多 Elasticsearch API：`_msearch`、`_count`、`_delete_by_query`、`_reindex`、`_field_caps`、别名、索引模板、`_cat/indices`、`_cat/health` 和 `_cluster/health`

## 企业版

1. 跨集群搜索（CCS）：注册远程集群（`/api/cluster/remotes`、`/es/_cluster/settings`、`/es/_remote/info`），通过 `/es/<alias>:<index>/_search` 搜索
2. 跨集群复制（CCR）：基于 OpenSearch replication API 的 follower 索引和自动跟随模式（`/es/_plugins/_replication/{index}/_start`、`_pause`、`_resume`、`_stop`、`_status`、`_autofollow`）
3. 单个索引在[集群](../pkg/cluster/README.md#scale-out-of-a-single-index)中横向扩展：`settings.cluster_shards` 将索引分布到多个分片索引，各自拥有 owner 和副本；按 id 路由文档、scatter-gather 搜索，并汇总 `_count` / `_delete_by_query`；支持 `_cluster/health?level=indices|shards` 和可选的部分搜索结果
4. 推理端点（`/es/_inference`）：通过 OpenAI 兼容（Ollama、vLLM、LocalAI）、Cohere、Jina 和 Hugging Face TEI 服务进行文本向量化和重排序；支持 `semantic_text` 字段、`semantic` 与 `neural` 查询、`text_similarity_reranker` 检索器以及 OpenSearch `rerank` 响应处理器
5. Fleet 与 `zedagent`（`agent/`）：注册 agent、管理策略、采集日志文件和系统指标，也可独立运行 agent；Web UI 提供 Fleet 视图
6. OpenSearch 风格的分片[集群引擎](../pkg/nodes/README.md)（分片分配、法定人数协调、节点间恢复、快照、冷热分层），以及实验性的 Raft + gRPC [分布式节点](../cmd/distribution/README.md)
7. 遵循 robots 的[网页爬虫](../pkg/crawler/README.md)（`cmd/zedcrawl`），支持 PageRank 并批量写入 ZedSearch

# 基准测试

七个搜索应用查询，50,000 篇文档，返回前 10 条并统计精确总数，在 MacBook Pro M1 上测试，所有服务均运行在 Docker 中：带过滤的词项查询、两个字段的 OR、对全部文档按价格排序、第 101 页、terms 和 histogram 聚合，以及高亮。除 QPS 外数值越低越好；“—”表示该引擎无法表达此查询（Meilisearch 没有数值直方图，OpenObserve 不支持高亮）。

| 查询                       |     ZedSearch | ZincSearch 0.4.10 | Elasticsearch 9.5 | OpenSearch 3.9 | Meilisearch 1.56 | OpenObserve 1.1 |
| -------------------------- | ------------: | ----------------: | ----------------: | -------------: | ---------------: | --------------: |
| `filtered` (1 个客户端)    |   **0.89 ms** |           3.43 ms |           1.38 ms |        1.44 ms |          1.87 ms |         9.44 ms |
| `filtered` (8 个客户端)    | **3,216 QPS** |           471 QPS |         2,742 QPS |      3,066 QPS |        1,924 QPS |         321 QPS |
| `sort_price` (5 万篇文档)  |   **0.74 ms** |           76.0 ms |           2.52 ms |        1.58 ms |          1.09 ms |         4.40 ms |
| `multi_field` title + body |   **0.63 ms** |           2.04 ms |           1.44 ms |        1.51 ms |          1.19 ms |         21.0 ms |
| `deep_page` from 1000      |   **1.24 ms** |           3.40 ms |           1.42 ms |        1.47 ms |          12.7 ms |         18.1 ms |
| `agg_terms` `category`     |   **1.48 ms** |           5.55 ms |           1.66 ms |        2.12 ms |          1.63 ms |         18.6 ms |
| `agg_histogram` `price`    |   **1.00 ms** |           20.1 ms |           1.67 ms |        1.72 ms |                — |         18.7 ms |
| `highlight` `body`         |   **0.81 ms** |           2.27 ms |           1.96 ms |        1.97 ms |          1.92 ms |               — |

### 单一查询（v2）

同一批测试中的 v2 查询，每种只测一种查询类型。Meilisearch 无法表达 OR 和精确短语。

| 查询                       |     ZedSearch | ZincSearch 0.4.10 | Elasticsearch 9.5 | OpenSearch 3.9 | Meilisearch 1.56 | OpenObserve 1.1 |
| -------------------------- | ------------: | ----------------: | ----------------: | -------------: | ---------------: | --------------: |
| `term` rare                |   **0.50 ms** |           1.03 ms |           1.43 ms |        1.16 ms |          1.14 ms |         15.7 ms |
| `term` mid                 |   **0.58 ms** |           1.82 ms |           1.28 ms |        1.27 ms |          1.16 ms |         17.6 ms |
| `term` keyword             |   **0.57 ms** |           0.82 ms |           1.75 ms |        2.32 ms |          1.03 ms |         5.59 ms |
| `bool` should              |   **0.63 ms** |           1.12 ms |           1.61 ms |        1.75 ms |                — |         26.7 ms |
| `bool` must                |   **1.01 ms** |           1.79 ms |           2.36 ms |        3.30 ms |          1.28 ms |         24.1 ms |
| `range`                    |   **0.64 ms** |           2.56 ms |           1.32 ms |        1.28 ms |          1.32 ms |         5.31 ms |
| `match_all`                |   **0.66 ms** |           4.12 ms |           1.48 ms |        1.38 ms |          1.03 ms |         4.68 ms |
| `prefix` `w1*`             |   **0.71 ms** |          214.5 ms |           1.87 ms |        2.66 ms |          1.32 ms |         11.9 ms |
| `match_phrase`             |   **10.3 ms** |           55.6 ms |           12.7 ms |        12.6 ms |                — |         16.3 ms |
| `bool` should (8 个客户端) | **5,179 QPS** |         1,292 QPS |         2,707 QPS |      2,616 QPS |                — |         131 QPS |

### 资源占用

Docker 镜像（未压缩）、同样 50,000 篇文档的文本索引（`_flush` 后 ZedSearch、Elasticsearch 与 OpenSearch 均约 25 MB），以及整个测试期间的内存 / CPU（100% = 1 个 vCPU），数据为三次运行的中位数。

| 资源                 |   ZedSearch | ZincSearch 0.4.10 | Elasticsearch 9.5 | OpenSearch 3.9 | Meilisearch 1.56 |     OpenObserve 1.1 |
| -------------------- | ----------: | ----------------: | ----------------: | -------------: | ---------------: | ------------------: |
| Docker 镜像          | **56.4 MB** |           72.4 MB |          1,195 MB |       1,311 MB |           370 MB |              434 MB |
| 文本索引，5 万篇文档 |     25.9 MB |          133.3 MB |           25.8 MB |        25.7 MB |           454 MB | 14.2 MB（未建索引） |
| 空闲内存             |  **14 MiB** |            64 MiB |         2,674 MiB |      2,699 MiB |          179 MiB |             387 MiB |
| 峰值内存             | **388 MiB** |           858 MiB |         3,185 MiB |      3,191 MiB |        1,014 MiB |             919 MiB |
| 平均 CPU             |    **134%** |              366% |              157% |           156% |             230% |                140% |
| 峰值 CPU             |        553% |              710% |              620% |           529% |             545% |            **519%** |

### 向量搜索

20,000 条 128 维余弦向量，k=10，HNSW（M=16，ef_construction 100，100 个候选），通过 HTTP 在同一台机器和同一语料上测试。召回率、QPS 和上传速度越高越好；向量索引为上传后、`_flush` 前的数据增长量。

| 指标                    |        ZedSearch | Elasticsearch 9.5 | OpenSearch 3.9 | Meilisearch 1.56 | Qdrant 1.20 | Milvus 3.0 | Weaviate 1.40 |
| ----------------------- | ---------------: | ----------------: | -------------: | ---------------: | ----------: | ---------: | ------------: |
| Recall@10               |            0.939 |         **0.956** |          0.823 |            0.485 |       0.891 |      0.685 |         0.595 |
| 延迟，1 个客户端        |      **1.47 ms** |           2.56 ms |        2.09 ms |          4.71 ms |     1.84 ms |    2.70 ms |       2.28 ms |
| QPS，8 个客户端         |    **1,923 QPS** |           983 QPS |      1,385 QPS |        1,025 QPS |   1,653 QPS |  1,827 QPS |     1,706 QPS |
| 上传 + 建索引           | **10,070 vec/s** |       3,004 vec/s |    1,770 vec/s |        377 vec/s | 4,609 vec/s |  999 vec/s |   3,103 vec/s |
| 向量索引，2 万 × 128 维 |          28.3 MB |           63.9 MB |        75.6 MB |      **25.8 MB** |     41.4 MB |    34.3 MB |       75.6 MB |

### 向量搜索，3 节点集群

三次运行的中位数：三个节点、1 个副本，运行在同一台 8 vCPU 的 Docker 虚拟机上，ZedSearch 使用 etcd 和 `document` 复制。各节点共享 CPU，因此衡量的是复制开销，而非横向扩展。

| 指标                          |     ZedSearch ×3 |     OpenSearch ×3 |
| ----------------------------- | ---------------: | ----------------: |
| Recall@10                     |        **0.960** |             0.905 |
| 延迟，1 个客户端              |      **1.81 ms** |           3.59 ms |
| QPS，8 个客户端               |    **1,611 QPS** |           970 QPS |
| 上传 + 建索引                 |  **4,157 vec/s** |       1,451 vec/s |
| `_flush` 后向量索引，所有节点 |      **56.5 MB** |           70.4 MB |
| 空闲 / 峰值内存，所有节点     | **78 / 902 MiB** | 4,517 / 5,360 MiB |

# 截图

## 搜索界面

![Search screen](../docs/hots/search-26.png)

## 索引界面

![Index screen](../docs/hots/index-26.png)

# 入门

## 快速开始

查看 [快速开始](../docs/web/quickstart.md)

# 发布版本

ZedSearch 已有数百个生产环境部署。

各平台的二进制文件见 [Releases 页面](https://github.com/vcaesar/zedsearch/releases/latest)。默认归档文件未使用 UPX 压缩；为了更小的下载体积，所有 Linux 版本和 Windows amd64 版本还额外提供经 [UPX](https://upx.github.io/) 压缩的 `*_upx.tar.gz`（启动略慢，且部分杀毒软件可能会误报压缩过的 `.exe` 文件）。

## 构建

设置 `ZED_FIRST_ADMIN_USER` / `ZED_FIRST_ADMIN_PASSWORD` 或配置 `conf/zed.toml`（见下文），然后在仓库根目录运行：

```sh
go run cmd/zedsearch/main.go      # API-only, :4080
go run cmd/zedsearch/main.go web  # with the web UI (Node.js 24+ and npm)
```

`web` 会生成 `test/zedsearch-web`，一个内嵌 UI 的独立二进制文件。

### 配置

配置按以下顺序生效：内置默认值（[`pkg/config/default.toml`](../pkg/config/default.toml)），然后是工作目录下可选的 `conf/zed.toml`，最后是非空的环境变量。每个键名转为大写即为对应的环境变量，例如 `zed_server_port` → `ZED_SERVER_PORT`。

```toml
# conf/zed.toml
zed_first_admin_user = "admin"
zed_first_admin_password = "change-me"
zed_server_port = "4080"
zed_data_path = "./data"
zed_log_level = "info"

[Shard]
zed_shard_num = 3
```

- 只需列出要修改的键；分组的键需保留 `default.toml` 中的表头（`[Shard]`、`[S3]`、`[Etcd]` 等）。
- 未知的键会导致启动失败。时长单位为纳秒，大小单位为字节。
- 首个管理员凭据仅在首次启动时用于创建管理员用户；登录后请修改密码，切勿提交真实凭据。

# 社区

- 如何开发并为 ZedSearch 做贡献

  请查看[贡献指南](../CONTRIBUTING.md)。另请查看[路线图](../docs/web/roadmap.md)

# 示例

你可以使用 ZedSearch 索引和搜索任何数据。[examples/](../examples) 中有索引单个文档、加载 Word 文件并进行搜索的 Python 脚本。

使用 ZincSearch 索引和搜索 Enron 邮件数据集的社区项目（ZedSearch 保留了其 `/api` 接口）：

1. https://github.com/jorgeloaiza48/Enron-Email-DataSet
1. https://github.com/jhojanperlaza/email_search_engine
1. https://github.com/carlosarraes/zinmail
1. https://github.com/devjopa/golab-search
1. https://github.com/avaco2312/zincsearch
1. https://github.com/paolorossig/email-indexer
1. https://github.com/ulimonte05/zincsearching
