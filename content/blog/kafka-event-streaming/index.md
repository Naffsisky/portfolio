---
title: 'Kafka: Event Streaming, Topic, Partition, dan Consumer Group'
date: '2026-11-21'
template: 'post'
draft: false
slug: 'kafka-event-streaming'
category: 'Technology'
tags:
  - 'Kafka'
  - 'Event Streaming'
  - 'Message Broker'
  - 'Docker'
  - 'Distributed Systems'
  - 'Data Engineering'
description: 'Panduan Kafka dari konsep sampai praktik: topic, partition, offset, producer, consumer group, retention, replay, instalasi Docker KRaft, dan tips produksi.'
seoTitle: 'Kafka: Event Streaming, Topic, Partition, dan Consumer Group'
seoDescription: 'Belajar Kafka: cara kerja log terdistribusi, topic/partition/offset, consumer group, instalasi Docker KRaft, CLI, monitoring lag, dan tips expert.'
socialImage: 'https://is3.cloudhost.id/public-data/project-images/blog/kafka-event-streaming/00-cover.png'
---

Kafka sering disebut “message broker”, tetapi itu terlalu sempit. Kafka adalah **log event terdistribusi**: producer menulis event ke topic, event disimpan berurutan di partition, dan consumer membacanya dengan offset yang bisa diulang.

Perbedaan cara pandang ini penting. Kalau Anda memakai Kafka hanya seperti antrean tugas, Anda akan kehilangan kekuatan utamanya—**retention dan replay**—dan mungkin memilih alat yang salah.

Artikel ini membahas Kafka dari konsep, instalasi, penggunaan, sampai tips produksi, dengan lab Docker nyata.

## Apa itu Kafka

Kafka adalah platform event streaming terdistribusi. Komponen utamanya:

| Komponen | Peran |
|---|---|
| **Broker** | Proses Kafka yang menyimpan log dan melayani client |
| **Topic** | Nama log/stream, misalnya `orders` |
| **Partition** | Pecahan log yang berurutan dan independen |
| **Offset** | Posisi event di dalam partition |
| **Producer** | Menulis event ke topic |
| **Consumer** | Membaca event dari topic |
| **Consumer group** | Kumpulan consumer yang berbagi pekerjaan |
| **KRaft** | Metadata cluster tanpa ZooKeeper (Kafka modern) |

Satu topic punya beberapa partition. Setiap partition adalah **append-only log**:

```text
Partition 0: [0] [1] [2] [3] → waktu
Partition 1: [0] [1] [2] → waktu
Partition 2: [0] [1] [2] [3] [4] → waktu
```

Event baru selalu ditambahkan di akhir. Consumer tidak menghapus event saat membacanya; ia hanya menyimpan **offset** (posisi terakhir yang sudah diproses). Karena event tetap ada sampai retention habis, consumer bisa membaca ulang dari awal.

### Ordering

Kafka hanya menjamin urutan **di dalam satu partition**, bukan di seluruh topic. Jika Anda perlu urutan per entity (misalnya per `order_id`), gunakan key yang sama agar event masuk ke partition yang sama:

```text
key = order-1 → hash(key) → partition 2
key = order-2 → hash(key) → partition 0
```

Semua event dengan key `order-1` akan berurutan di partition yang sama.

### Consumer group

Consumer group memungkinkan scaling:

```text
Topic orders (3 partition)
        │
Consumer group analytics
├── consumer-1 → partition 0
├── consumer-2 → partition 1
└── consumer-3 → partition 2
```

Satu partition hanya dibaca oleh satu consumer dalam group yang sama. Jika consumer lebih banyak daripada partition, sebagian consumer menganggur. Ini alasan jumlah partition menentukan batas paralelisme consumer group.

Group yang berbeda punya offset sendiri. `analytics` dan `billing` bisa membaca topic yang sama secara independen.

### Retention, compaction, dan replay

- **Retention** — event dihapus setelah waktu atau ukuran tertentu (`retention.ms`, `retention.bytes`).
- **Compaction** — Kafka menyimpan nilai terakhir per key, bukan semua event; cocok untuk state/changelog.
- **Replay** — consumer baru atau group baru bisa membaca dari awal selama data masih ada.

Retention adalah alasan Kafka cocok untuk event sourcing, audit stream, dan pipeline yang perlu dihitung ulang. Jika data langsung dihapus setelah dibaca, itu pola queue, bukan log.

## Kapan memakai Kafka

Cocok untuk:

- **Event streaming** antar-service: order, payment, inventory.
- **Log/metrics aggregation** dengan volume tinggi.
- **Change Data Capture (CDC)** dari database.
- **Event sourcing** dan audit trail.
- **Real-time analytics** dan feed ke warehouse.
- **Decoupling** producer dan consumer dengan buffer yang tahan lama.

Kurang cocok untuk:

- Request/response latency rendah dengan routing kompleks.
- Tugas kecil yang cukup memakai queue sederhana.
- Data yang harus dihapus segera setelah diproses (bukan log).
- Tim yang belum siap mengoperasikan cluster terdistribusi.

## Instalasi dengan Docker (KRaft)

Kafka modern tidak membutuhkan ZooKeeper. Lab ini memakai satu broker KRaft dan Kafka UI.

```bash
docker network create --subnet=172.37.0.0/24 kafka-lab

docker run -d --name kafka --hostname kafka \
  --network kafka-lab --ip 172.37.0.10 \
  -e CLUSTER_ID='MkU3OEVBNTcwNTJENDM2Qk' \
  -e KAFKA_NODE_ID=1 \
  -e KAFKA_PROCESS_ROLES='broker,controller' \
  -e KAFKA_LISTENERS='PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093' \
  -e KAFKA_ADVERTISED_LISTENERS='PLAINTEXT://172.37.0.10:9092' \
  -e KAFKA_CONTROLLER_LISTENER_NAMES='CONTROLLER' \
  -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP='CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT' \
  -e KAFKA_CONTROLLER_QUORUM_VOTERS='1@172.37.0.10:9093' \
  -e KAFKA_INTER_BROKER_LISTENER_NAME='PLAINTEXT' \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
  -e KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=1 \
  -e KAFKA_TRANSACTION_STATE_LOG_MIN_ISR=1 \
  apache/kafka:4.4.0

docker run -d --name kafka-ui \
  --network kafka-lab --ip 172.37.0.20 \
  -p 8082:8080 \
  -e KAFKA_CLUSTERS_0_NAME=lab \
  -e KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=172.37.0.10:9092 \
  -e DYNAMIC_CONFIG_ENABLED=true \
  kafbat/kafka-ui:latest
```

Penjelasan:

- **`KAFKA_PROCESS_ROLES=broker,controller`** menjalankan broker dan controller dalam satu node—cukup untuk lab.
- **`KAFKA_CONTROLLER_QUORUM_VOTERS`** menentukan voter KRaft.
- **`KAFKA_ADVERTISED_LISTENERS`** adalah alamat yang dikembalikan ke client. Jika salah, client bisa connect lalu gagal metadata.
- **Replication factor 1** hanya untuk lab. Produksi minimal 3 broker dan replication factor 3.

![Arsitektur Kafka|Producer menulis ke topic 3 partition; consumer group membaca dengan offset dan lag.](https://is3.cloudhost.id/public-data/project-images/blog/kafka-event-streaming/01-lab-topology.png)

### docker-compose.yml

```yaml
services:
  kafka:
    image: apache/kafka:4.4.0
    hostname: kafka
    networks:
      kafka-lab:
        ipv4_address: 172.37.0.10
    environment:
      CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qk
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://172.37.0.10:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@172.37.0.10:9093
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1

  kafka-ui:
    image: kafbat/kafka-ui:latest
    ports:
      - "8082:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: lab
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: 172.37.0.10:9092
      DYNAMIC_CONFIG_ENABLED: "true"
    networks:
      kafka-lab:
        ipv4_address: 172.37.0.20

networks:
  kafka-lab:
    ipam:
      config:
        - subnet: 172.37.0.0/24
```

## Penggunaan dasar

Masuk ke container broker:

```bash
docker exec -it kafka bash
export PATH=/opt/kafka/bin:$PATH
```

### Membuat topic

```bash
kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders --partitions 3 --replication-factor 1

kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --topic orders
```

### Produce

```bash
printf 'order-1:{"id":1,"status":"created","amount":120}\norder-2:{"id":2,"status":"created","amount":80}\n' \
  | kafka-console-producer.sh --bootstrap-server localhost:9092 \
      --topic orders \
      --reader-property parse.key=true \
      --reader-property key.separator=:
```

Key `order-1` menentukan partition. Value adalah JSON event.

### Consume

```bash
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders --from-beginning --max-messages 5 \
  --formatter-property print.key=true
```

![Kafka CLI|Topic 3 partition, event dengan key, consumer group analytics, dan lag 1→0 setelah diproses.](https://is3.cloudhost.id/public-data/project-images/blog/kafka-event-streaming/02-kafka-cli.png)

Urutan output bisa tidak sama dengan urutan produce karena event tersebar di partition. Itu normal: Kafka menjaga urutan per partition, bukan global.

### Consumer group dan lag

```bash
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders --group analytics --timeout-ms 4000 \
  --formatter-property print.key=true

kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group analytics
```

`LAG` adalah selisih `LOG-END-OFFSET` dan `CURRENT-OFFSET`. Lag naik berarti consumer tertinggal; lag 0 berarti sudah memproses semua event yang tersedia.

### Kafka UI

Buka `http://localhost:8082`, pilih cluster **lab**:

![Kafka UI: topics|Topic orders dengan 3 partition dan jumlah message.](https://is3.cloudhost.id/public-data/project-images/blog/kafka-event-streaming/03-ui-topics.png)

![Kafka UI: consumer groups|Group analytics terlihat dengan consumer lag.](https://is3.cloudhost.id/public-data/project-images/blog/kafka-event-streaming/04-ui-consumers.png)

UI berguna untuk inspeksi cepat, tetapi jangan menjadi satu-satunya alat monitoring. Produksi butuh metrik dan alert.

## Python client (contoh aplikasi)

CLI bagus untuk belajar; aplikasi memakai client library. Contoh `confluent-kafka`:

```python
from confluent_kafka import Producer, Consumer

producer = Producer({"bootstrap.servers": "localhost:9092"})
producer.produce("orders", key="order-1", value='{"id":1}')
producer.flush()

consumer = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "analytics",
    "auto.offset.reset": "earliest",
})
consumer.subscribe(["orders"])

while True:
    msg = consumer.poll(1.0)
    if msg is None:
        continue
    if msg.error():
        print(msg.error())
        continue
    print(msg.key(), msg.value())
```

Untuk produksi, tambahkan error handling, graceful shutdown, idempotence, dan monitoring lag.

## Expert tips

### 1. Pilih key dengan sadar

Key menentukan partition dan urutan. Key yang terlalu dominan membuat **hot partition**; key acak menyebar beban tetapi kehilangan urutan per entity. Gunakan key yang punya cardinality cukup dan sesuai kebutuhan ordering.

### 2. Jumlah partition adalah keputusan jangka panjang

Partition menentukan paralelisme consumer. Menambah partition tidak bisa mengurangi; menambahnya saat runtime mengubah mapping key dan bisa memutus urutan. Rencanakan dengan proyeksi throughput.

### 3. Jangan lebih banyak consumer daripada partition

Consumer group dengan 5 consumer pada topic 3 partition akan membuat 2 consumer idle. Tambah partition atau kurangi consumer.

### 4. Retention harus disengaja

Atur `retention.ms` dan `retention.bytes` sesuai kebutuhan replay dan biaya disk. Jangan biarkan default tanpa perhitungan. Untuk data state, pertimbangkan `cleanup.policy=compact`.

### 5. Gunakan idempotent producer dan transaksi bila perlu

Aktifkan `enable.idempotence=true` untuk mencegah duplikasi akibat retry. Untuk operasi multi-topic yang harus atomik, gunakan transaksi dan `isolation.level=read_committed`.

### 6. Batch dan compression

Producer mengirim batch; aktifkan compression (`lz4` atau `zstd`) untuk mengurangi bandwidth dan disk. Ukuran batch terlalu kecil membuat throughput turun.

### 7. Replication dan min ISR

Produksi minimal replication factor 3 dan `min.insync.replicas=2` dengan `acks=all`. Konfigurasi ini mengurangi risiko kehilangan data saat broker gagal.

### 8. Pantau lag, under-replicated partition, dan disk

Metrik penting:

- Consumer lag per group/partition.
- Under-replicated partitions (`UnderReplicatedPartitions`).
- Offline partitions.
- Disk usage dan segment count.
- Request latency dan throughput.
- JVM/GC dan network.

### 9. Schema dan kontrak event

Gunakan Schema Registry atau kontrak JSON yang jelas. Perubahan schema tanpa kompatibilitas bisa memecahkan consumer. Terapkan versioning dan kompatibilitas backward/forward.

### 10. Amankan Kafka

Aktifkan TLS/SASL, ACL per topic/group, network isolation, dan audit. Jangan mengekspos broker ke internet. Untuk multi-tenant, pisahkan topic dan quota.

### 11. Jangan jadikan Kafka database transaksi

Kafka bukan pengganti database operasional. Ia menyimpan log event; query kompleks dan transaksi relational tetap di database. Gunakan Kafka untuk aliran event, bukan sumber kebenaran semua state.

### 12. Uji kegagalan

Matikan broker, penuhi disk, putus network, dan lihat perilaku producer/consumer. Runbook yang belum diuji adalah asumsi.

## Troubleshooting

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| Producer timeout | Broker/advertised listener salah | Cek `KAFKA_ADVERTISED_LISTENERS`, DNS, firewall |
| Consumer tidak mendapat data | Group offset sudah di akhir | `--from-beginning` atau group baru, cek lag |
| Lag terus naik | Consumer lambat/kurang partition | Tambah consumer/partition, optimasi processing |
| Hot partition | Key terlalu dominan | Ubah key atau partition strategy |
| Under-replicated partition | Broker down/disk penuh | Cek broker, disk, network, ISR |
| Duplikasi event | Retry tanpa idempotence | Aktifkan idempotent producer, dedup di consumer |
| Data hilang | `acks` rendah/replication 1 | `acks=all`, replication 3, min ISR 2 |
| Disk penuh | Retention tidak diatur | Set retention/compaction, tambah disk |
| Rebalance terus-menerus | Consumer lambat/heartbeat timeout | Naikkan timeout, cek GC/network |

## Checklist

- [ ] Memahami topic, partition, offset, dan consumer group.
- [ ] Bisa membuat topic dan memilih jumlah partition.
- [ ] Bisa produce/consume dengan key dan membaca lag.
- [ ] Memahami retention, compaction, dan replay.
- [ ] Tahu ordering hanya per partition.
- [ ] Bisa menjelaskan delivery semantics dan idempotence.
- [ ] Bisa mengonfigurasi replication/min ISR untuk produksi.
- [ ] Bisa memantau lag dan under-replicated partition.
- [ ] Memahami security Kafka (TLS/SASL/ACL).
- [ ] Tahu kapan Kafka bukan pilihan yang tepat.

## Kesimpulan

Kafka adalah log event terdistribusi, bukan sekadar antrean. Topic dan partition menyimpan event secara berurutan, offset memungkinkan replay, dan consumer group memungkinkan scaling. Kekuatan utamanya adalah **retention dan throughput**, bukan routing yang kompleks atau request/response latency rendah.

Di lab ini kita membuat topic 3 partition, produce event dengan key, consume dari awal, membuat consumer group, dan melihat lag berubah dari 1 menjadi 0. Semua konsep produksi—partitioning, idempotence, replication, retention, monitoring—berakar pada model log yang sama.

Di artikel berikutnya kita akan membahas **[RabbitMQ](/blog/rabbitmq-message-broker)**, broker yang modelnya berbeda: exchange, queue, binding, acknowledgment, dan routing. Kita juga akan membandingkan Kafka dan RabbitMQ secara langsung agar pemilihan alat tidak sekadar ikut tren.
