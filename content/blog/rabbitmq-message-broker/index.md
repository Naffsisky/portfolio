---
title: 'RabbitMQ: Exchange, Queue, Routing, dan Perbandingan dengan Kafka'
date: '2026-11-21'
template: 'post'
draft: false
slug: 'rabbitmq-message-broker'
category: 'Technology'
tags:
  - 'RabbitMQ'
  - 'Message Broker'
  - 'AMQP'
  - 'Kafka'
  - 'Docker'
  - 'Distributed Systems'
  - 'Data Engineering'
description: 'Panduan RabbitMQ: exchange, queue, binding, ack, prefetch, DLQ, quorum queue, instalasi Docker, praktik Python, dan tabel perbandingan dengan Kafka.'
seoTitle: 'RabbitMQ: Exchange, Queue, Routing, dan Perbandingan Kafka'
seoDescription: 'Belajar RabbitMQ dari konsep sampai praktik: exchange/queue/binding, ack/prefetch, DLQ, fanout, competing consumers, dan perbandingan dengan Kafka.'
socialImage: 'https://is3.cloudhost.id/public-data/project-images/blog/rabbitmq-message-broker/00-cover.png'
---

Di [artikel Kafka](/blog/kafka-event-streaming), kita melihat log event yang bisa dibaca ulang. RabbitMQ mengambil pendekatan berbeda: **broker pesan** yang berfokus pada routing, pengiriman, acknowledgment, dan distribusi kerja.

Keduanya sering dibandingkan—dan sering salah dibandingkan. RabbitMQ bukan “Kafka versi lebih kecil”, dan Kafka bukan “RabbitMQ yang lebih cepat”. Keduanya menyelesaikan masalah yang berbeda.

Artikel ini membahas RabbitMQ dari konsep, instalasi, penggunaan, sampai tips produksi, lalu menutup dengan **tabel perbandingan Kafka vs RabbitMQ** yang bisa dipakai saat memilih.

## Apa itu RabbitMQ

RabbitMQ adalah message broker yang mengimplementasikan **AMQP 0-9-1** (dan mendukung protokol lain lewat plugin). Producer tidak mengirim pesan langsung ke queue; ia mengirim ke **exchange**, lalu exchange merutekan pesan ke satu atau banyak queue berdasarkan **binding** dan **routing key**.

Alur dasar:

```text
Producer → Exchange → Binding → Queue → Consumer
```

Komponen utama:

| Komponen | Peran |
|---|---|
| **Producer** | Mengirim pesan ke exchange |
| **Exchange** | Menentukan ke queue mana pesan dirutekan |
| **Binding** | Aturan hubungan exchange → queue |
| **Routing key** | Label yang dipakai exchange untuk memilih binding |
| **Queue** | Tempat pesan menunggu consumer |
| **Consumer** | Membaca dan meng-ack pesan |
| **Vhost** | Namespace isolasi (user, queue, exchange) |
| **DLX/DLQ** | Exchange/queue untuk pesan gagal atau expired |

### Jenis exchange

| Exchange | Routing |
|---|---|
| **Direct** | Routing key harus sama persis |
| **Topic** | Pola wildcard, misalnya `order.*` |
| **Fanout** | Broadcast ke semua queue yang terikat |
| **Headers** | Berdasarkan header, bukan routing key |

### Ack, prefetch, dan redelivery

Consumer bisa memakai **manual ack**: pesan dianggap selesai setelah `basic_ack`. Jika consumer mati sebelum ack, RabbitMQ mengirim ulang pesan ke consumer lain. Ini memberi **at-least-once delivery**.

**Prefetch** (`basic_qos`) membatasi jumlah pesan yang belum di-ack per consumer. Tanpa prefetch, satu consumer bisa “menelan” banyak pesan dan membuat consumer lain idle.

### Durability dan quorum

Agar pesan bertahan saat broker restart:

- Exchange dan queue harus **durable**.
- Pesan harus **persistent** (`delivery_mode=2`).
- Gunakan **publisher confirms** untuk memastikan broker menerima pesan.
- Untuk HA, gunakan **quorum queue** (Raft) dan cluster minimal 3 node.

Tanpa kombinasi ini, “durable” hanya bertahan pada sebagian skenario.

## Kapan memakai RabbitMQ

Cocok untuk:

- **Task queue** dan distribusi pekerjaan ke banyak worker.
- **Routing** pesan berdasarkan topik, header, atau pola.
- **Background jobs**: email, image resize, report generation.
- **Microservice decoupling** dengan pesan pendek.
- **Pub/sub** lewat fanout exchange.
- **Retry dan dead-letter** untuk pesan yang gagal.
- **Request/reply** dengan reply queue (RPC pattern).

Kurang cocok untuk:

- Menyimpan event jangka panjang dan replay dari offset (gunakan Kafka).
- Stream analitik volume sangat tinggi dengan retensi besar.
- Event sourcing sebagai source of truth.
- Log aggregation skala besar.

## Instalasi dengan Docker

Lab memakai RabbitMQ management dan client Python.

```bash
docker network create --subnet=172.38.0.0/24 rabbit-lab

docker run -d --name rabbitmq --hostname rabbitmq \
  --network rabbit-lab --ip 172.38.0.10 \
  -p 5673:5672 -p 15673:15672 \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS='AdminPass123!' \
  -e RABBITMQ_DEFAULT_VHOST=/ \
  rabbitmq:4.3-management
```

Management UI: `http://localhost:15673` — login `admin` / `AdminPass123!`.

Client Python:

```dockerfile
FROM python:3.12-slim
RUN pip install --no-cache-dir pika
WORKDIR /app
COPY scripts /app
CMD ["sleep", "infinity"]
```

```bash
docker build -t rabbit-client:1.0 ./image
docker run -d --name rabbit-client \
  --network rabbit-lab --ip 172.38.0.20 \
  rabbit-client:1.0
```

`pika` adalah client Python untuk AMQP 0-9-1. Di aplikasi produksi, gunakan koneksi yang di-reuse, bukan membuka koneksi baru per pesan.

## Membuat topology

Contoh deklarasi exchange, queue, binding, dan DLQ:

```python
ch.exchange_declare("orders.topic", exchange_type="topic", durable=True)
ch.exchange_declare("orders.dlx", exchange_type="fanout", durable=True)

ch.queue_declare("orders.all", durable=True)
ch.queue_bind("orders.all", "orders.topic", routing_key="order.*")

ch.queue_declare(
    "orders.created",
    durable=True,
    arguments={
        "x-dead-letter-exchange": "orders.dlx",
        "x-dead-letter-routing-key": "failed",
        "x-message-ttl": 5000,
    },
)
ch.queue_bind("orders.created", "orders.topic", routing_key="order.created")

ch.queue_declare("orders.dlq", durable=True)
ch.queue_bind("orders.dlq", "orders.dlx")
```

Topology:

```text
orders.topic (topic)
├── order.created → orders.created (TTL 5s, DLX)
├── order.paid    → orders.paid
└── order.*       → orders.all
orders.dlx (fanout) → orders.dlq
```

![Arsitektur RabbitMQ|Producer mengirim ke exchange; binding menentukan queue; consumer meng-ack pesan.](https://is3.cloudhost.id/public-data/project-images/blog/rabbitmq-message-broker/01-lab-topology.png)

## Produce dan consume

```python
ch.basic_publish(
    exchange="orders.topic",
    routing_key="order.created",
    body=json.dumps({"id": 1, "status": "created"}),
    properties=pika.BasicProperties(
        content_type="application/json",
        delivery_mode=2,
    ),
    mandatory=True,
)
```

`mandatory=True` memberi tahu publisher jika pesan tidak bisa dirutekan ke queue. Tanpa ini, pesan bisa hilang diam-diam.

Consumer dengan manual ack:

```python
def callback(channel, method, properties, body):
    print(method.routing_key, body.decode())
    channel.basic_ack(method.delivery_tag)

ch.basic_qos(prefetch_count=10)
ch.basic_consume(queue="orders.all", on_message_callback=callback)
ch.start_consuming()
```

![Produce dan consume|Enam event dengan routing key berbeda masuk ke queue yang sesuai dan diproses consumer.](https://is3.cloudhost.id/public-data/project-images/blog/rabbitmq-message-broker/02-topology.png)

## Competing consumers

Untuk distribusi kerja, jalankan dua consumer pada queue yang sama:

```text
jobs queue
├── consumer A → job 1, 4, 6, 8
└── consumer B → job 2, 3, 5, 7
```

Dengan `prefetch_count=1`, setiap consumer mengambil satu pesan, memproses, lalu ack. RabbitMQ membagi pesan secara round-robin; consumer yang lebih cepat akan mengambil lebih banyak.

![Competing consumers|Dua consumer berbagi queue jobs; delapan job terbagi 4/4.](https://is3.cloudhost.id/public-data/project-images/blog/rabbitmq-message-broker/03-competing.png)

Praktik penting:

- **Ack setelah proses selesai**, bukan sebelum.
- **Idempotent consumer** karena pesan bisa dikirim ulang.
- **Prefetch** mencegah satu consumer memonopoli queue.
- **Jangan** melakukan proses berat di callback tanpa timeout.
- **Ordering tidak dijamin** saat ada beberapa consumer; jika urutan per entity penting, gunakan satu consumer atau routing ke queue yang sesuai.

## DLQ, TTL, dan fanout

Pesan yang expired atau di-reject bisa dipindahkan ke **dead-letter queue**:

```text
orders.created (TTL 5s, DLX)
        │ expired/rejected
        ▼
orders.dlx (fanout) → orders.dlq
```

![DLQ dan fanout|Pesan expired masuk ke DLQ; fanout mengirim satu notifikasi ke queue email dan SMS.](https://is3.cloudhost.id/public-data/project-images/blog/rabbitmq-message-broker/04-dlq-fanout.png)

DLQ berguna untuk:

- Pesan yang gagal diproses berulang kali.
- Pesan expired yang perlu diaudit.
- Retry dengan delay (TTL + DLX).
- Memisahkan “poison message” agar tidak memblokir queue utama.

Fanout exchange dipakai untuk **pub/sub**: satu event dikirim ke banyak queue, masing-masing untuk consumer berbeda.

## Management UI

Buka `http://localhost:15673`:

![RabbitMQ management UI|Queues, fitur durable/TTL/DLX, ready/unacked, dan rates terlihat di satu layar.](https://is3.cloudhost.id/public-data/project-images/blog/rabbitmq-message-broker/05-queues-ui.png)

Yang perlu dipantau:

- **Ready** — pesan menunggu consumer.
- **Unacked** — pesan yang sudah dikirim tetapi belum di-ack.
- **Incoming/deliver rates** — throughput.
- **Consumers** — jumlah consumer per queue.
- **Memory/disk alarms** — broker bisa memblokir publisher.
- **Connections/channels** — kebocoran koneksi.

## Expert tips

### 1. Ack di waktu yang tepat

Ack setelah pekerjaan selesai. Jika ack sebelum proses, pesan hilang saat consumer crash. Jika tidak pernah ack, pesan menumpuk di unacked.

### 2. Gunakan prefetch

`basic_qos(prefetch_count=N)` membatasi pesan in-flight. Nilai terlalu besar membuat consumer lain idle; terlalu kecil membuat throughput turun. Ukur dengan beban nyata.

### 3. Idempotent consumer

RabbitMQ memberi **at-least-once**. Pesan bisa dikirim ulang. Gunakan idempotency key, deduplikasi, atau operasi yang aman diulang.

### 4. Durable + persistent + confirm

Untuk pesan penting:

- `durable=True` pada exchange/queue.
- `delivery_mode=2` pada message.
- Publisher confirms.
- Quorum queue untuk HA.

### 5. Quorum queue untuk produksi

Quorum queue berbasis Raft dan direkomendasikan untuk data penting. Classic mirrored queue sudah tidak menjadi pilihan utama. Quorum queue membutuhkan cluster minimal 3 node untuk toleransi kegagalan.

### 6. DLX + retry dengan backoff

Jangan requeue tanpa batas; pesan bermasalah akan berputar selamanya. Gunakan retry queue dengan TTL, lalu DLQ setelah percobaan habis.

### 7. Jangan mengirim payload besar

RabbitMQ menyimpan pesan di memori/disk. Payload besar memperlambat broker. Simpan file di object storage dan kirim referensinya.

### 8. Reuse connection dan channel dengan benar

Connection mahal; channel ringan tetapi tidak thread-safe. Gunakan satu connection per aplikasi dan channel per thread/worker sesuai model konkurensi.

### 9. Pantau flow control

Jika broker kehabisan memori/disk, publisher bisa diblokir. Ini bukan bug; ini backpressure. Siapkan alert dan capacity planning.

### 10. Amankan broker

- Gunakan vhost per aplikasi/tenant.
- User dengan permission minimal.
- TLS untuk koneksi.
- Jangan expose management UI ke publik.
- Audit user dan queue.

### 11. Rancang routing key

Routing key adalah kontrak. Dokumentasikan pola seperti `order.created`, `order.paid`, `user.signup`. Hindari key yang terlalu dinamis atau tidak konsisten.

### 12. Uji kegagalan

Matikan consumer, penuhi queue, restart broker, dan lihat apakah pesan hilang/duplikat. Uji juga skenario disk penuh dan network partition.

## Troubleshooting

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| Pesan tidak masuk queue | Binding/routing key salah | Cek exchange type, binding, `mandatory` |
| Queue menumpuk | Consumer lambat/mati | Tambah consumer, cek prefetch, cek error |
| Unacked tinggi | Consumer tidak ack | Cek callback, timeout, exception |
| Pesan hilang | Queue tidak durable/pesan tidak persistent | Durable + persistent + confirm |
| Pesan berulang | Redelivery setelah consumer crash | Idempotent consumer, ack timing |
| DLQ tidak terisi | DLX/binding salah | Cek `x-dead-letter-exchange`, routing key |
| Broker memblokir publisher | Memory/disk alarm | Tambah resource, bersihkan queue, alurkan ke disk |
| Rebalance/consumer putus | Network/heartbeat | Cek timeout, network, broker load |
| Management UI lambat | Queue/connection banyak | Batasi rate, arsipkan queue, scale UI |

## Perbandingan Kafka vs RabbitMQ

Ini bagian yang paling sering ditanyakan. Tidak ada pemenang universal; pilih berdasarkan model masalah.

| Aspek | Kafka | RabbitMQ |
|---|---|---|
| **Model** | Distributed append-only log | Message broker (exchange/queue) |
| **Tujuan utama** | Event streaming, log, replay | Task queue, routing, work distribution |
| **Throughput** | Sangat tinggi (juta event/detik per cluster) | Tinggi, tetapi biasanya lebih rendah per node |
| **Latency** | Rendah (ms), bisa naik karena batching | Sangat rendah (sub-ms hingga ms) |
| **Ordering** | Per partition; key menentukan partition | Per queue; competing consumer membagi pesan |
| **Retention** | Configurable, event tetap ada setelah dibaca | Pesan biasanya dihapus setelah ack (kecuali stream/quorum) |
| **Replay** | Ya, dari offset | Tidak lazim; queue bukan log |
| **Routing** | Topic/partition, filter di consumer | Direct/topic/fanout/headers, DLX |
| **Scaling consumer** | Consumer group + partition | Competing consumers + cluster |
| **Delivery** | At-least-once, exactly-once dengan transaksi | At-least-once dengan ack/redelivery |
| **Operasional** | KRaft, partition, rebalance, storage | Erlang cluster, queue, memory/disk alarm |
| **Ekosistem** | Connect, Streams, ksqlDB, Schema Registry | Plugins, shovel/federation, management UI |
| **Cocok untuk** | Event log, CDC, analytics, replay | Job queue, routing, retry, pub/sub |

### Plus dan minus

| | Kafka | RabbitMQ |
|---|---|---|
| **Plus** | Throughput tinggi, retention/replay, ekosistem streaming kuat | Routing fleksibel, latency rendah, ack/retry jelas, mudah dipahami |
| **Minus** | Operasional lebih kompleks, ordering hanya per partition, tidak ideal untuk routing kompleks | Throughput lebih rendah, tidak untuk replay jangka panjang, queue bisa menumpuk |
| **Hindari jika** | Butuh task queue sederhana dengan routing kompleks | Butuh event log besar dengan replay dan analitik |

### Cara memilih

Pilih **Kafka** jika:

- Event perlu disimpan dan dibaca ulang.
- Ada banyak consumer independen untuk stream yang sama.
- Throughput dan skalabilitas horizontal adalah prioritas.
- Anda membangun event sourcing, CDC, atau data pipeline.
- Ordering per key sudah cukup.

Pilih **RabbitMQ** jika:

- Anda butuh distribusi kerja ke banyak worker.
- Routing kompleks (topic, header, fanout) penting.
- Pesan harus segera diproses, bukan disimpan lama.
- Anda butuh retry, DLQ, dan ack yang mudah dipahami.
- Volume tidak menuntut streaming platform besar.

### Pola hybrid

Banyak sistem memakai keduanya:

```text
Aplikasi → RabbitMQ → worker (email, resize, notifikasi)
Aplikasi → Kafka → event log → analytics/warehouse/CDC
```

Gunakan RabbitMQ untuk **perintah/tugas** dan Kafka untuk **fakta/event jangka panjang**. Jembatani dengan outbox pattern atau Kafka Connect, bukan mengirim dua kali tanpa konsistensi.

## Checklist

- [ ] Memahami exchange, queue, binding, dan routing key.
- [ ] Bisa memilih exchange type yang tepat.
- [ ] Bisa produce/consume dengan manual ack.
- [ ] Memahami prefetch dan competing consumers.
- [ ] Bisa membuat DLQ dan retry dengan TTL.
- [ ] Memahami durable/persistent/publisher confirm.
- [ ] Tahu kapan memakai quorum queue.
- [ ] Bisa memantau ready/unacked/rates.
- [ ] Bisa menjelaskan perbedaan Kafka vs RabbitMQ.
- [ ] Tahu kapan memakai keduanya.

## Kesimpulan

RabbitMQ adalah broker yang kuat untuk **routing dan distribusi kerja**: exchange menentukan tujuan, queue menampung pesan, consumer meng-ack setelah selesai, dan DLQ menangani kegagalan. Modelnya dekat dengan kebutuhan aplikasi sehari-hari: kirim tugas, retry, dan pastikan pesan tidak hilang.

Kafka dan RabbitMQ bukan saingan langsung. Kafka unggul untuk event log, throughput, dan replay; RabbitMQ unggul untuk routing, latency, dan task queue. Memilih dengan benar berarti memahami bentuk masalah, bukan mengikuti tren.

Di lab ini kita sudah mempraktikkan topic exchange, fanout, competing consumers, DLQ/TTL, dan management UI. Pola-pola ini cukup untuk membangun sistem antrean yang sehat—dan cukup untuk tahu kapan harus beralih ke Kafka.
