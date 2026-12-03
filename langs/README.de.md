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

[English](../README.md) | [简体中文](README.zh.md) | [繁體中文](README.zht.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Français](README.fr.md) | Deutsch | [Español](README.es.md) | [Русский](README.ru.md) | [Português](README.pt.md)

# ZedSearch

ZedSearch ist eine Suchmaschine für Volltext- und Vektorindizierung und eine Cloud-native Observability-Plattform für Logs, Metriken, Traces, Analysen, Monitoring und KI.
Sie ist eine leichtgewichtige Alternative zu Elasticsearch, OpenSearch, Datadog und Splunk und benötigt nur einen Bruchteil der Ressourcen.
Als zugrunde liegende Indizierungsbibliothek wird [vcaesar/riot](https://github.com/vcaesar/riot) verwendet.

Im Gegensatz zu Elasticsearch, bei dem man ein paar Dutzend Stellschrauben verstehen und abstimmen muss, ist sie sehr einfach zu betreiben. Sie können ZedSearch in 1 Minute zum Laufen bringen.

Sie ist ein direkter Ersatz für Elasticsearch, wenn Sie Daten nur über die APIs einspielen und durchsuchen. Kibana wird nicht unterstützt, ZedSearch bietet eine eigene Oberfläche.

<!-- Im folgenden Video sehen Sie eine kurze Demo von ZedSearch. -->
<!-- [![Zed Youtube](../screenshots/zed-youtube.jpg)](https://www.youtube.com/watch?v=aZXtuVjt1ow) -->

# Dokumentation

Die Dokumentation ist unter [docs/web](../docs/web/index.md) verfügbar, die API-Dokumentation unter [zedsearch-docs](https://github.com/zedsearch/zedsearch-docs) oder [docs](../docs/docs.go)

# SDK

[sdk-go](https://github.com/vcaesar/zed-go), [sdk-node](https://github.com/vcaesar/zed-node), [sdk-python](https://github.com/vcaesar/zed-python), [sdk-java](https://github.com/vcaesar/zed-java) und weitere

## Homebrew

macOS und Linux, über [vcaesar/homebrew-tap](https://github.com/vcaesar/homebrew-tap):

```sh
brew install vcaesar/tap/zedsearch
```

## Docker

Images liegen auf [Docker Hub](https://hub.docker.com/r/riotgo/zedsearch) als `riotgo/zedsearch` (linux/amd64, linux/arm64, linux/arm/v7):

Setzen Sie vor dem Ausführen `ZED_FIRST_ADMIN_PASSWORD` in Ihrer Umgebung auf Ihr gewähltes Passwort:

```sh
docker run -d --name zedsearch \
    -p 4080:4080 \
    -v zedsearch-data:/data -e ZED_DATA_PATH=/data \
    -e ZED_FIRST_ADMIN_USER="admin" \
    -e ZED_FIRST_ADMIN_PASSWORD="your_password_zed#123" \
    riotgo/zedsearch:latest
```

Das benannte Volume `zedsearch-data` ist für den Container-Benutzer (uid 10001) beschreibbar; für ein Host-Verzeichnis führen Sie `mkdir -p ./data && sudo chown 10001:10001 ./data` aus und mounten `-v "$PWD/data:/data"`.

## Cluster

Die Knoten teilen sich ein etcd und verteilen den Besitz der Indizes untereinander, mit Replikaten und Failover; jeder Knoten bedient jede Anfrage. Jeder Knoten braucht eine eindeutige `ZED_CLUSTER_NODE_ID`, eine von den anderen Knoten erreichbare `ZED_CLUSTER_ADVERTISE_ADDR` und dasselbe `ZED_CLUSTER_SECRET`. Modell, Einstellungen und Grenzen siehe [pkg/cluster](../pkg/cluster/README.md).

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

[k8s/cluster.yaml](../k8s/cluster.yaml) startet ein StatefulSet `zedsearch-cluster` mit drei Knoten hinter dem Service `zedsearch`, mit einem etcd aus einem Knoten (in Produktion drei Mitglieder betreiben):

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

# Warum ZedSearch

Elasticsearch und ähnliche Engines sind sehr gute Produkte, aber sie sind komplex, brauchen viel Speicher und andere Ressourcen und tragen mehr als ein Jahrzehnt Designgeschichte mit sich.
Ich habe ZedSearch entwickelt, damit Volltext- und Vektorsuche, Observability und Datenanalyse ohne viel Aufwand einfacher, schneller und kostenlos nutzbar werden.

# Funktionen

go + gin (oder fiber v3 mit `-tags fiber`) + react

1. Schnelle Abfragen und kleinere Indexdateien
2. Bietet Volltext- und Vektorindizierung
3. Eine einzige Binärdatei für Installation und Betrieb. Binärdateien für mehrere Plattformen sind unter Releases verfügbar.
4. In React geschriebene Web-Oberfläche zum Abfragen von Daten (in die Binärdatei eingebettet)
5. Kompatibilität mit Elasticsearch-APIs für die Datenaufnahme (Einzeldatensatz- und Bulk-API)
6. Authentifizierung ab Werk
7. Schemalos – kein Schema muss vorab definiert werden, und verschiedene Dokumente im selben Index können unterschiedliche Felder haben.
8. Indexspeicherung auf Festplatte, S3, MinIO und mehr
9. Aggregationen und breite Elasticsearch-API-Kompatibilität mit vollem Funktionsumfang
10. Mehrsprachige Analyse, inklusive CJK
11. Optionale [Log-Indizes](../pkg/logs/README.md) mit Normalisierung der Ereigniszeit und Standardeinstellungen für die Log-Suche; Aufnahme von JSON, Splunk HEC, Loki und OTLP/HTTP JSON (OpenObserve-kompatibel) sowie Logstash-Ereignissen
12. kNN-Vektorsuche und Geo-Abfragen (`geo_distance`, `geo_bounding_box`, `geo_polygon`, `geo_shape`)
13. Hybride Suche, die Volltext- und kNN-Treffer fusioniert: Elasticsearch-Retriever `rrf` und `linear` (Gewichte, `minmax`/`l2_norm`), das ältere `rank.rrf` sowie die OpenSearch-Abfrage `hybrid` mit einer Inline-`search_pipeline` (`normalization-processor`, `score-ranker-processor` RRF)
14. SQL-Abfragen über die Elasticsearch-SQL-API (`/es/_sql`, `/api/_sql`, `/es/_sql/translate`): `SELECT … WHERE` (`LIKE`, `IN`, `BETWEEN`, `IS NULL`, `MATCH()`, `QUERY()`), `COUNT`/`SUM`/`AVG`/`MIN`/`MAX`, `GROUP BY` (`HISTOGRAM`, `DATE_HISTOGRAM`), `HAVING`, `ORDER BY`, `LIMIT`, Ausgabe als JSON, txt, csv oder tsv; und [MySQL-`CREATE TABLE`-Schemas als Mappings](../docs/sql-mappings.md)
15. Hochverfügbarer [Cluster](../pkg/cluster/README.md): über etcd koordinierter Partitionsbesitz, Übergabe mit Fencing, Replikate und Scatter-Gather-Suche
16. OpenTelemetry-Tracing über OTLP/HTTP (`zed_tracing_enable`); jede Anfrage erhält eine `X-Trace-Id`, die ihr über alle Knoten folgt
17. Daten-Tiers: hot (lokale Festplatte), warm (Objektspeicher) und cold (schreibgeschützter, von allen Knoten geteilter Objektspeicher), umgeschaltet über `/api/index/{index}/_tier` oder den Index-Lebenszyklus (`warm_after`, `cold_after`, `delete_after`) und ILM-Richtlinien (`/es/_ilm/policy`)
18. Synonym-Sets (`/es/_synonyms`) mit Neuladen der Such-Analyzer sowie Query-Regeln (`/es/_query_rules`), die Dokumente anheften oder ausschließen
19. [Learning to rank](../docs/learning-to-rank.md)-Rescoring mit linearen, Baum- und XGBoost-Modellen (`/es/_ml/trained_models`), in reinem Go ausgewertet
20. Weitere Elasticsearch-APIs: `_msearch`, `_count`, `_delete_by_query`, `_reindex`, `_field_caps`, Aliase, Index-Templates, `_cat/indices`, `_cat/health` und `_cluster/health`

## Enterprise

1. Clusterübergreifende Suche (CCS): Remote-Cluster registrieren (`/api/cluster/remotes`, `/es/_cluster/settings`, `/es/_remote/info`) und mit `/es/<alias>:<index>/_search` durchsuchen
2. Clusterübergreifende Replikation (CCR): Follower-Indizes und Auto-Follow-Muster über die OpenSearch-Replikations-API (`/es/_plugins/_replication/{index}/_start`, `_pause`, `_resume`, `_stop`, `_status`, `_autofollow`)
3. Scale-out eines einzelnen Index über den [Cluster](../pkg/cluster/README.md#scale-out-of-a-single-index): `settings.cluster_shards` verteilt einen Index auf Shard-Indizes mit eigenen Ownern und Replikaten, routet Dokumente nach ID, führt Scatter-Gather-Suchen aus und summiert `_count` / `_delete_by_query`; `_cluster/health?level=indices|shards` und optionale Teilergebnisse bei Suchen
4. Inferenz-Endpunkte (`/es/_inference`): Text-Embeddings und Rerank mit OpenAI-kompatiblen (Ollama, vLLM, LocalAI), Cohere-, Jina- und Hugging-Face-TEI-Diensten; `semantic_text`-Felder, `semantic`- und `neural`-Abfragen, der `text_similarity_reranker`-Retriever und der OpenSearch-`rerank`-Response-Processor
5. Fleet und `zedagent` (`agent/`): Agents registrieren, Richtlinien verwalten, Logdateien und Systemmetriken senden oder den Agent eigenständig betreiben; Fleet-Ansicht in der Web-UI
6. Shard-[Cluster-Engine](../pkg/nodes/README.md) im OpenSearch-Stil (Shard-Allokation, Quorum-Koordination, Peer-Recovery, Snapshots, Hot/Warm-Tiering) und ein experimenteller Raft + gRPC [verteilter Knoten](../cmd/distribution/README.md)
7. robots-konformer [Web-Crawler](../pkg/crawler/README.md) (`cmd/zedcrawl`) mit PageRank und Bulk-Indizierung in ZedSearch

# Benchmarks

Sieben Suchanwendungs-Abfragen über 50.000 Dokumente (Top 10 plus exakte Gesamtzahl) auf einem MacBook Pro M1, jeder Server in Docker: eine gefilterte Term-Abfrage, ein OR über zwei Felder, eine Sortierung aller Dokumente nach Preis, Seite 101, eine Terms- und eine Histogram-Aggregation sowie Hervorhebung. Niedriger ist besser, außer bei QPS; „—“ heißt, dass die Engine die Abfrage nicht ausdrücken kann (Meilisearch hat kein numerisches Histogramm, OpenObserve keine Hervorhebung).

| Abfrage                      |     ZedSearch | ZincSearch 0.4.10 | Elasticsearch 9.5 | OpenSearch 3.9 | Meilisearch 1.56 | OpenObserve 1.1 |
| ---------------------------- | ------------: | ----------------: | ----------------: | -------------: | ---------------: | --------------: |
| `filtered` (1 Client)        |   **0.89 ms** |           3.43 ms |           1.38 ms |        1.44 ms |          1.87 ms |         9.44 ms |
| `filtered` (8 Clients)       | **3,216 QPS** |           471 QPS |         2,742 QPS |      3,066 QPS |        1,924 QPS |         321 QPS |
| `sort_price` (50k Dokumente) |   **0.74 ms** |           76.0 ms |           2.52 ms |        1.58 ms |          1.09 ms |         4.40 ms |
| `multi_field` title + body   |   **0.63 ms** |           2.04 ms |           1.44 ms |        1.51 ms |          1.19 ms |         21.0 ms |
| `deep_page` from 1000        |   **1.24 ms** |           3.40 ms |           1.42 ms |        1.47 ms |          12.7 ms |         18.1 ms |
| `agg_terms` `category`       |   **1.48 ms** |           5.55 ms |           1.66 ms |        2.12 ms |          1.63 ms |         18.6 ms |
| `agg_histogram` `price`      |   **1.00 ms** |           20.1 ms |           1.67 ms |        1.72 ms |                — |         18.7 ms |
| `highlight` `body`           |   **0.81 ms** |           2.27 ms |           1.96 ms |        1.97 ms |          1.92 ms |               — |

### Einzelne Abfragen (v2)

Die v2-Abfragen aus denselben Sitzungen, jeweils nur ein Abfragetyp. Meilisearch kann weder OR noch exakte Phrasen ausdrücken.

| Abfrage                   |     ZedSearch | ZincSearch 0.4.10 | Elasticsearch 9.5 | OpenSearch 3.9 | Meilisearch 1.56 | OpenObserve 1.1 |
| ------------------------- | ------------: | ----------------: | ----------------: | -------------: | ---------------: | --------------: |
| `term` rare               |   **0.50 ms** |           1.03 ms |           1.43 ms |        1.16 ms |          1.14 ms |         15.7 ms |
| `term` mid                |   **0.58 ms** |           1.82 ms |           1.28 ms |        1.27 ms |          1.16 ms |         17.6 ms |
| `term` keyword            |   **0.57 ms** |           0.82 ms |           1.75 ms |        2.32 ms |          1.03 ms |         5.59 ms |
| `bool` should             |   **0.63 ms** |           1.12 ms |           1.61 ms |        1.75 ms |                — |         26.7 ms |
| `bool` must               |   **1.01 ms** |           1.79 ms |           2.36 ms |        3.30 ms |          1.28 ms |         24.1 ms |
| `range`                   |   **0.64 ms** |           2.56 ms |           1.32 ms |        1.28 ms |          1.32 ms |         5.31 ms |
| `match_all`               |   **0.66 ms** |           4.12 ms |           1.48 ms |        1.38 ms |          1.03 ms |         4.68 ms |
| `prefix` `w1*`            |   **0.71 ms** |          214.5 ms |           1.87 ms |        2.66 ms |          1.32 ms |         11.9 ms |
| `match_phrase`            |   **10.3 ms** |           55.6 ms |           12.7 ms |        12.6 ms |                — |         16.3 ms |
| `bool` should (8 Clients) | **5,179 QPS** |         1,292 QPS |         2,707 QPS |      2,616 QPS |                — |         131 QPS |

### Ressourcenbedarf

Docker-Image (unkomprimiert), Textindex derselben 50.000 Dokumente (nach `_flush` rund 25 MB für ZedSearch, Elasticsearch und OpenSearch) sowie Speicher / CPU über den gesamten Lauf (100 % = 1 vCPU), die Werte sind der Median aus drei Läufen.

| Ressource                |   ZedSearch | ZincSearch 0.4.10 | Elasticsearch 9.5 | OpenSearch 3.9 | Meilisearch 1.56 |           OpenObserve 1.1 |
| ------------------------ | ----------: | ----------------: | ----------------: | -------------: | ---------------: | ------------------------: |
| Docker-Image             | **56.4 MB** |           72.4 MB |          1,195 MB |       1,311 MB |           370 MB |                    434 MB |
| Textindex, 50k Dokumente |     25.9 MB |          133.3 MB |           25.8 MB |        25.7 MB |           454 MB | 14.2 MB (nicht indexiert) |
| Speicher im Leerlauf     |  **14 MiB** |            64 MiB |         2,674 MiB |      2,699 MiB |          179 MiB |                   387 MiB |
| Speicher-Spitze          | **388 MiB** |           858 MiB |         3,185 MiB |      3,191 MiB |        1,014 MiB |                   919 MiB |
| CPU Mittel               |    **134%** |              366% |              157% |           156% |             230% |                      140% |
| CPU Spitze               |        553% |              710% |              620% |           529% |             545% |                  **519%** |

### Vektorsuche

20.000 Kosinus-Vektoren mit 128 Dimensionen, k=10, HNSW (M=16, ef_construction 100, 100 Kandidaten), über HTTP auf derselben Maschine und demselben Korpus. Höher ist besser bei Recall, QPS und Upload; der Vektorindex ist das Datenwachstum nach dem Upload, vor `_flush`.

| Kennzahl                 |        ZedSearch | Elasticsearch 9.5 | OpenSearch 3.9 | Meilisearch 1.56 | Qdrant 1.20 | Milvus 3.0 | Weaviate 1.40 |
| ------------------------ | ---------------: | ----------------: | -------------: | ---------------: | ----------: | ---------: | ------------: |
| Recall@10                |            0.939 |         **0.956** |          0.823 |            0.485 |       0.891 |      0.685 |         0.595 |
| Latenz, 1 Client         |      **1.47 ms** |           2.56 ms |        2.09 ms |          4.71 ms |     1.84 ms |    2.70 ms |       2.28 ms |
| QPS, 8 Clients           |    **1,923 QPS** |           983 QPS |      1,385 QPS |        1,025 QPS |   1,653 QPS |  1,827 QPS |     1,706 QPS |
| Upload + Indexierung     | **10,070 vec/s** |       3,004 vec/s |    1,770 vec/s |        377 vec/s | 4,609 vec/s |  999 vec/s |   3,103 vec/s |
| Vektorindex, 20k × 128-d |          28.3 MB |           63.9 MB |        75.6 MB |      **25.8 MB** |     41.4 MB |    34.3 MB |       75.6 MB |

### Vektorsuche, 3-Knoten-Cluster

Mediane dreier Läufe: drei Knoten mit 1 Replik auf einer 8-vCPU-Docker-VM, ZedSearch mit etcd und `document`-Replikation. Die Knoten teilen sich die CPUs, gemessen wird also der Replikationsaufwand, nicht Scale-out.

| Kennzahl                                |     ZedSearch ×3 |     OpenSearch ×3 |
| --------------------------------------- | ---------------: | ----------------: |
| Recall@10                               |        **0.960** |             0.905 |
| Latenz, 1 Client                        |      **1.81 ms** |           3.59 ms |
| QPS, 8 Clients                          |    **1,611 QPS** |           970 QPS |
| Upload + Indexierung                    |  **4,157 vec/s** |       1,451 vec/s |
| Vektorindex nach `_flush`, alle Knoten  |      **56.5 MB** |           70.4 MB |
| Speicher Leerlauf / Spitze, alle Knoten | **78 / 902 MiB** | 4,517 / 5,360 MiB |

# Screenshots

## Suchansicht

![Search screen](../docs/hots/search-26.png)

## Indexansicht

![Index screen](../docs/hots/index-26.png)

# Erste Schritte

## Schnellstart

Siehe [Schnellstart](../docs/web/quickstart.md)

# Releases

ZedSearch hat Hunderte von Produktionsinstallationen.

Binärdateien für alle Plattformen finden Sie auf der [Release-Seite](https://github.com/vcaesar/zedsearch/releases/latest). Die Standardarchive sind nicht mit UPX komprimiert; für einen kleineren Download gibt es für alle Linux-Builds und den Windows-amd64-Build zusätzlich ein mit [UPX](https://upx.github.io/) gepacktes `*_upx.tar.gz` (etwas langsamerer Start, und manche Antivirenprogramme melden gepackte `.exe`-Dateien möglicherweise fälschlich).

## Build

Setzen Sie `ZED_FIRST_ADMIN_USER` / `ZED_FIRST_ADMIN_PASSWORD` oder konfigurieren Sie `conf/zed.toml` (siehe unten) und führen Sie im Repository-Stammverzeichnis aus:

```sh
go run cmd/zedsearch/main.go      # API-only, :4080
go run cmd/zedsearch/main.go web  # with the web UI (Node.js 24+ and npm)
```

`web` erzeugt `test/zedsearch-web`, ein eigenständiges Binary mit eingebetteter UI.

### Konfiguration

Einstellungen werden in dieser Reihenfolge angewendet: eingebaute Standardwerte ([`pkg/config/default.toml`](../pkg/config/default.toml)), dann die optionale `conf/zed.toml` im Arbeitsverzeichnis, dann nicht leere Umgebungsvariablen. Jeder Schlüssel ist in Großbuchstaben auch eine Umgebungsvariable, z. B. `zed_server_port` → `ZED_SERVER_PORT`.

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

- Tragen Sie nur die Schlüssel ein, die Sie ändern; gruppierte Schlüssel behalten ihren Tabellen-Header aus `default.toml` (`[Shard]`, `[S3]`, `[Etcd]`, ...).
- Unbekannte Schlüssel lassen den Start fehlschlagen. Zeitdauern sind in Nanosekunden, Größen in Bytes angegeben.
- Die Zugangsdaten des ersten Administrators legen nur beim ersten Start den Admin-Benutzer an; ändern Sie das Passwort nach der Anmeldung und committen Sie nie echte Zugangsdaten.

# Community

- Wie man ZedSearch entwickelt und dazu beiträgt

  Siehe den [Leitfaden für Beiträge](../CONTRIBUTING.md). Siehe auch die [Roadmap](../docs/web/roadmap.md)

# Beispiele

Mit ZedSearch können Sie beliebige Daten indizieren und durchsuchen. [examples/](../examples) enthält Python-Skripte, die ein Dokument indizieren, Word-Dateien laden und sie durchsuchen.

Community-Projekte, die den Enron-E-Mail-Datensatz mit ZincSearch indizieren und durchsuchen (ZedSearch behält dessen `/api`-Endpunkte bei):

1. https://github.com/jorgeloaiza48/Enron-Email-DataSet
1. https://github.com/jhojanperlaza/email_search_engine
1. https://github.com/carlosarraes/zinmail
1. https://github.com/devjopa/golab-search
1. https://github.com/avaco2312/zincsearch
1. https://github.com/paolorossig/email-indexer
1. https://github.com/ulimonte05/zincsearching
