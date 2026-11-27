---
title: 'APM Open Source: Memantau Aplikasi seperti Datadog dengan OpenTelemetry dan SigNoz'
date: '2026-11-26'
template: 'post'
draft: false
slug: 'apm-opentelemetry-signoz'
category: 'Technology'
tags:
  - 'APM'
  - 'OpenTelemetry'
  - 'SigNoz'
  - 'Observability'
  - 'DevOps'
  - 'Docker'
description: 'Panduan APM open source: konsep metrics, traces, dan logs; instalasi SigNoz dengan Docker; instrumentasi OpenTelemetry di Node.js; service map, trace waterfall, log correlation, dan tips produksi.'
seoTitle: 'APM Open Source seperti Datadog: OpenTelemetry + SigNoz'
seoDescription: 'Belajar APM open source dengan OpenTelemetry dan SigNoz: instalasi Docker, instrumentasi Node.js, trace waterfall, service map, logs, metrics, dan alerting.'
socialImage: ''
---

Datadog memberi gambaran lengkap tentang aplikasi: latency, error rate, trace, log, dan service map dalam satu tempat. Masalahnya, model harganya mengikuti volume data dan jumlah host. Untuk lab, proyek sampingan, atau tim kecil, tagihannya bisa lebih besar daripada biaya server aplikasinya.

Alternatif open source-nya sudah matang. **OpenTelemetry** menjadi standar instrumentasi, dan **SigNoz** menyediakan backend serta UI yang mendekati pengalaman APM Datadog: traces, metrics, logs, service map, dan alerting dalam satu dashboard. Keduanya bisa dijalankan sendiri dengan Docker.

Artikel ini bukan sekadar daftar tools. Saya benar-benar menjalankan lab-nya: SigNoz v0.151.0, dua service Node.js yang saling memanggil, traffic buatan, lalu mengambil screenshot dari dashboard yang dihasilkan. Semua gambar di bawah berasal dari lab tersebut.

## Apa itu APM

**Application Performance Management (APM)** adalah cara mengukur dan mendiagnosis performa aplikasi dari sudut pandang yang relevan: request pengguna, service, dan dependensi. APM menjawab pertanyaan seperti:

- Endpoint mana yang paling lambat?
- Error muncul di service mana?
- Request yang gagal melewati span apa saja?
- Perubahan hari ini memperburuk latency atau tidak?

APM modern berdiri di atas tiga pilar:

| Pilar | Isi | Menjawab |
|---|---|---|
| **Metrics** | Angka agregat: request rate, latency, error rate, CPU | Seberapa sehat sistem secara umum? |
| **Traces** | Perjalanan satu request lintas service dan span | Di mana waktu habis dan error terjadi? |
| **Logs** | Kejadian detail dengan konteks | Apa yang sebenarnya terjadi saat itu? |

Yang membuat APM berbeda dari monitoring biasa adalah **korelasi**. Dari grafik error rate, Anda bisa membuka trace yang gagal, lalu melihat log yang terikat ke trace tersebut. Tanpa korelasi, tiga pilar itu hanya tiga dashboard terpisah.

### Istilah yang perlu dipahami

| Istilah | Arti |
|---|---|
| **Trace** | Satu perjalanan request, terdiri dari banyak span |
| **Span** | Satu unit kerja: query, HTTP call, fungsi, atau operasi |
| **Attribute** | Metadata pada span, misalnya `http.status_code` atau `order.id` |
| **Context propagation** | Membawa trace ID antar service lewat HTTP header |
| **Service map** | Grafik service dan dependensinya |
| **Sampling** | Mengambil sebagian trace agar biaya dan volume terkendali |
| **RED** | Rate, Errors, Duration—tiga metrik dasar untuk service |

Untuk service, metode **RED** biasanya lebih berguna daripada melihat CPU saja: berapa request per detik, berapa yang gagal, dan berapa lama durasinya. CPU tinggi belum tentu masalah pengguna; error rate dan latency yang naik sudah pasti.

## Memilih tools open source

Ada beberapa kombinasi yang umum. Tidak ada yang mutlak paling baik; pilih berdasarkan seberapa banyak komponen yang ingin Anda operasikan.

| Tool | Kekuatan | Konsekuensi |
|---|---|---|
| **SigNoz** | All-in-one traces, metrics, logs, service map, alerting; OTLP-native | Butuh ClickHouse dan beberapa container; instalasi baru lewat Foundry |
| **Grafana LGTM** | Fleksibel, dashboard matang, bisa dipakai untuk banyak sumber | Harus merakit Loki, Tempo, Mimir/Prometheus, dan Grafana |
| **Jaeger + Prometheus + Grafana** | Tracing klasik yang sederhana | Korelasi logs dan APM UI tidak menyatu |
| **Uptrace** | OTLP-native, ringan, UI rapi | Ekosistem lebih kecil dibanding SigNoz/Grafana |
| **Apache SkyWalking** | Kuat untuk ekosistem Java dan agent-based APM | Tidak OTel-first, komponen lebih berat |
| **Netdata** | Monitoring infrastruktur real-time yang sangat mudah | Bukan APM tracing yang mendalam |

Untuk lab ini saya memilih **SigNoz** karena tiga alasan: satu UI untuk tiga pilar, instrumentasi memakai OpenTelemetry standar, dan instalasinya bisa dijalankan dengan Docker Compose. Lisensinya MIT untuk kode inti, dengan sebagian fitur enterprise di direktori terpisah.

Yang penting: **instrumentasi tetap OpenTelemetry**. Kalau nanti Anda pindah backend—ke Grafana Tempo, Datadog, atau layanan cloud—kode aplikasi tidak perlu diubah. Yang berubah hanya endpoint collector.

## Arsitektur lab

Lab ini punya dua service Node.js:

```text
Load generator
      │
      ▼
demo-api :8090  ──HTTP──►  demo-payment :8081
      │                          │
      └──────── OTLP HTTP 4318 ──┘
                   │
                   ▼
        SigNoz OTel Collector
                   │
                   ▼
     ClickHouse (traces, metrics, logs)
                   │
                   ▼
            SigNoz UI :8080
```

- **demo-api** menerima request `/checkout`, `/orders`, dan `/slow`.
- **demo-payment** menerima `/charge` dan sesekali mengembalikan error.
- Keduanya mengirim traces, metrics, dan logs lewat OTLP HTTP ke collector SigNoz.
- Collector menulis ke ClickHouse; SigNoz UI membaca dan mengagregasinya.

Beban dibuat bervariasi: `/slow` sengaja lambat, `/checkout` memanggil payment, dan payment menolak sekitar 12% transaksi. Tujuannya agar dashboard menampilkan latency dan error yang benar-benar bisa didiagnosis.

## Penerapan SigNoz

Sejak v0.130, manifest Docker Compose lama di SigNoz sudah deprecated. Instalasi resmi sekarang memakai **Foundry**, yang merender Compose sesuai platform lalu menjalankannya.

### 1. Install Foundry

```bash
curl -fsSL https://signoz.io/foundry.sh | bash
```

Installer menaruh `foundryctl` di `~/.local/bin`. Pastikan direktori itu ada di `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
foundryctl version
```

### 2. Buat casting file

`casting.yaml` mendeskripsikan deployment yang diinginkan:

```yaml
apiVersion: v1alpha1
kind: Installation
metadata:
  name: signoz
spec:
  deployment:
    flavor: compose
    mode: docker
```

### 3. Deploy

```bash
foundryctl cast -f casting.yaml
```

Jika Docker hanya bisa diakses lewat root, jalankan dengan `sudo`. Foundry akan memeriksa Docker, merender Compose ke `pours/deployment/`, dan menyalakan stack.

Port yang perlu terbuka:

| Port | Fungsi |
|---|---|
| `8080` | UI SigNoz |
| `4317` | OTLP gRPC |
| `4318` | OTLP HTTP |

Buka `http://localhost:8080`, lalu buat akun admin pertama. Tidak ada password default.

### Komponen yang berjalan

| Container | Peran |
|---|---|
| `signoz-signoz-0` | API dan UI SigNoz |
| `signoz-ingester-1` | OpenTelemetry Collector |
| `signoz-telemetrystore-clickhouse-0-0` | Penyimpanan traces, metrics, logs |
| `signoz-telemetrykeeper-clickhousekeeper-0` | Koordinasi ClickHouse |
| `signoz-metastore-postgres-0` | Metadata SigNoz |
| `signoz-telemetrystore-migrator` | Migrasi skema saat start |

Di lab ini, seluruh stack memakai sekitar **900 MB RAM** saat idle. Sisakan minimal 4 GB untuk Docker agar ClickHouse dan collector tidak restart loop. Disk akan tumbuh sesuai retensi; atur TTL di ClickHouse untuk deployment jangka panjang.

## Instrumentasi aplikasi

Aplikasi demo memakai Express dan OpenTelemetry JS SDK 2.x. dependensi utamanya:

```json
{
  "dependencies": {
    "@opentelemetry/api": "^1.9.0",
    "@opentelemetry/api-logs": "^0.208.0",
    "@opentelemetry/auto-instrumentations-node": "^0.67.0",
    "@opentelemetry/exporter-logs-otlp-http": "^0.208.0",
    "@opentelemetry/exporter-metrics-otlp-http": "^0.208.0",
    "@opentelemetry/exporter-trace-otlp-http": "^0.208.0",
    "@opentelemetry/resources": "^2.2.0",
    "@opentelemetry/sdk-logs": "^0.208.0",
    "@opentelemetry/sdk-metrics": "^2.2.0",
    "@opentelemetry/sdk-node": "^0.208.0",
    "@opentelemetry/semantic-conventions": "^1.38.0",
    "express": "^4.21.2"
  }
}
```

### Inisialisasi SDK

File `tracing.js` dijalankan **sebelum** aplikasi, sehingga auto-instrumentation bisa membungkus HTTP, Express, dan `fetch`:

```js
const { NodeSDK } = require('@opentelemetry/sdk-node')
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-http')
const { OTLPMetricExporter } = require('@opentelemetry/exporter-metrics-otlp-http')
const { OTLPLogExporter } = require('@opentelemetry/exporter-logs-otlp-http')
const { PeriodicExportingMetricReader } = require('@opentelemetry/sdk-metrics')
const { BatchLogRecordProcessor } = require('@opentelemetry/sdk-logs')
const { resourceFromAttributes } = require('@opentelemetry/resources')
const { ATTR_SERVICE_NAME, ATTR_SERVICE_VERSION } = require('@opentelemetry/semantic-conventions')
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node')

const endpoint = process.env.OTEL_EXPORTER_OTLP_ENDPOINT || 'http://127.0.0.1:4318'

const sdk = new NodeSDK({
  resource: resourceFromAttributes({
    [ATTR_SERVICE_NAME]: process.env.OTEL_SERVICE_NAME || 'demo-api',
    [ATTR_SERVICE_VERSION]: '1.0.0',
    'deployment.environment.name': 'lab',
  }),
  traceExporter: new OTLPTraceExporter({ url: `${endpoint}/v1/traces` }),
  metricReader: new PeriodicExportingMetricReader({
    exporter: new OTLPMetricExporter({ url: `${endpoint}/v1/metrics` }),
    exportIntervalMillis: 5000,
  }),
  logRecordProcessor: new BatchLogRecordProcessor(
    new OTLPLogExporter({ url: `${endpoint}/v1/logs` })
  ),
  instrumentations: [
    getNodeAutoInstrumentations({
      '@opentelemetry/instrumentation-fs': { enabled: false },
    }),
  ],
})

sdk.start()
```

`service.name` adalah kunci utama di SigNoz: nilai inilah yang muncul di daftar service dan service map. `deployment.environment.name` memungkinkan filter `production`, `staging`, atau `lab`.

### Span manual, metric, dan log

Auto-instrumentation sudah membuat span HTTP. Untuk operasi bisnis, tambahkan span manual agar trace punya konteks:

```js
const { trace, SpanStatusCode } = require('@opentelemetry/api')
const tracer = trace.getTracer('demo-app', '1.0.0')

await tracer.startActiveSpan('checkout.process', async (span) => {
  span.setAttribute('order.id', orderId)
  span.setAttribute('order.amount_idr', amount)

  try {
    const response = await fetch(`${PEER_URL}/charge`, {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ orderId, amount }),
    })

    span.setAttribute('payment.status_code', response.status)
    if (!response.ok) throw new Error(`payment service returned ${response.status}`)

    span.setStatus({ code: SpanStatusCode.OK })
    res.json({ ok: true, orderId })
  } catch (error) {
    span.recordException(error)
    span.setStatus({ code: SpanStatusCode.ERROR, message: error.message })
    res.status(502).json({ ok: false, error: error.message })
  } finally {
    span.end()
  }
})
```

Metric kustom dibuat dari meter yang sama:

```js
const { metrics } = require('@opentelemetry/api')
const meter = metrics.getMeter('demo-app', '1.0.0')

const requestCounter = meter.createCounter('demo_requests_total')
const requestDuration = meter.createHistogram('demo_request_duration_ms', { unit: 'ms' })
const paymentCounter = meter.createCounter('demo_payments_total')

requestCounter.add(1, { 'http.route': req.path, 'http.status_code': res.statusCode })
requestDuration.record(elapsedMs, { 'http.route': req.path })
paymentCounter.add(1, { result: 'declined' })
```

Dan log dikirim lewat OTel Logs SDK. Karena `context` diambil dari span yang aktif, SigNoz bisa mengaitkan log ke trace:

```js
const { logs, SeverityNumber } = require('@opentelemetry/api-logs')
const { context } = require('@opentelemetry/api')
const logger = logs.getLogger('demo-app', '1.0.0')

logger.emit({
  context: context.active(),
  severityNumber: res.statusCode >= 500 ? SeverityNumber.ERROR : SeverityNumber.INFO,
  severityText: res.statusCode >= 500 ? 'ERROR' : 'INFO',
  body: `${req.method} ${req.path} -> ${res.statusCode}`,
  attributes: { 'service.name': SERVICE_NAME, duration_ms: elapsedMs },
})
```

### Menjalankan dua service

Kedua service memakai image yang sama; perbedaannya hanya environment:

```yaml
services:
  payment:
    build: .
    environment:
      ROLE: payment
      PORT: 8081
      OTEL_SERVICE_NAME: demo-payment
      OTEL_EXPORTER_OTLP_ENDPOINT: http://signoz-ingester:4318
    networks:
      - signoz-network

  api:
    build: .
    environment:
      ROLE: api
      PORT: 8080
      PEER_URL: http://payment:8081
      OTEL_SERVICE_NAME: demo-api
      OTEL_EXPORTER_OTLP_ENDPOINT: http://signoz-ingester:4318
    ports:
      - "8090:8080"
    depends_on:
      - payment
    networks:
      - signoz-network

networks:
  signoz-network:
    external: true
```

`signoz-network` adalah network yang dibuat Foundry. Jika collector Anda berada di host yang sama tetapi di luar network itu, gunakan `http://host.docker.internal:4318` dan pastikan port 4318 dipublikasikan.

Di Dockerfile, pastikan tracing dimuat lebih dulu:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json ./
RUN npm install --omit=dev --no-audit --no-fund
COPY tracing.js server.js ./
ENV NODE_OPTIONS="--require ./tracing.js"
CMD ["node", "server.js"]
```

## Menjalankan lab dan menghasilkan traffic

```bash
docker compose up -d --build
```

Setelah kedua service hidup, buat traffic selama beberapa menit:

```bash
for i in $(seq 1 600); do
  curl -s http://localhost:8090/checkout >/dev/null
  curl -s http://localhost:8090/orders >/dev/null
  curl -s "http://localhost:8090/slow?ms=$((RANDOM % 800 + 100))" >/dev/null
  sleep 0.15
done
```

Tiga endpoint itu sengaja berbeda karakter:

- `/checkout` memanggil payment dan bisa gagal dengan 502.
- `/orders` mensimulasikan query yang cukup cepat.
- `/slow` memberi latency tinggi agar grafik P99 terlihat.

### 1. Daftar service

![Daftar service|Setelah beberapa menit traffic, demo-api dan demo-payment muncul dengan P99 latency, error rate, dan operations per second.](/blog/apm-opentelemetry-signoz/images/01-services.png)

Halaman ini adalah pintu masuk pertama saat ada masalah. Perhatikan bahwa `demo-payment` punya error rate lebih tinggi (10,72%) daripada `demo-api` (3,52%). Artinya, akar masalah kemungkinan ada di payment, bukan di API yang memanggilnya.

### 2. Detail service

![Detail service|Grafik P50/P90/P99, request rate, Apdex, dan tabel key operations untuk demo-api pada window 10 menit.](/blog/apm-opentelemetry-signoz/images/02-service-detail.png)

Halaman detail memecah latency per operasi. Di lab ini, `GET /slow` memang punya P99 sekitar 890 ms karena endpoint-nya sengaja diberi delay. Yang lebih menarik: `GET /checkout` punya error rate 7,5%, dan tabel menunjukkan operasi mana yang menyumbang error.

### 3. Trace waterfall

![Trace waterfall|Satu trace GET /checkout yang berakhir 502: 15 span, 5 error, dan waktu terbesar di payment.charge.](/blog/apm-opentelemetry-signoz/images/03-trace-waterfall.png)

Ini bagian yang paling mirip Datadog dan paling berguna saat debugging. Trace di atas menunjukkan:

- `GET /checkout` di `demo-api` berakhir **502**.
- Span `checkout.process` memanggil `POST /charge` ke `demo-payment`.
- `payment.charge` berdurasi sekitar **168 ms** dan berstatus error.
- Total ada 15 span dan 5 error dalam satu trace.

Dengan waterfall, Anda tidak perlu menebak. Terlihat jelas bahwa waktu dan error terjadi di service payment, bukan di API.

### 4. Service map

![Service map|Node demo-payment berwarna oranye karena error, sementara demo-api hijau; garis menunjukkan hubungan pemanggilan.](/blog/apm-opentelemetry-signoz/images/04-service-map.png)

Service map memberi gambaran topologi saat insiden. Warna node membantu melihat service mana yang tidak sehat, dan ukuran node memberi petunjuk volume atau kepentingan relatif. Untuk sistem dengan puluhan service, tampilan ini lebih cepat dibaca daripada daftar tabel.

### 5. Logs

![Logs explorer|Log dari kedua service, lengkap dengan severity INFO/ERROR; baris 502 di demo-api terlihat di bagian bawah.](/blog/apm-opentelemetry-signoz/images/05-logs.png)

Log di SigNoz bisa difilter berdasarkan `service.name`, severity, dan atribut lain. Karena log dikirim lewat OTel dengan konteks span, Anda bisa melompat dari log error ke trace yang menghasilkan log tersebut—dan sebaliknya.

### 6. Metrics

![Metrics explorer|Metric kustom dari OpenTelemetry muncul bersama metric otomatis, lengkap dengan tipe, unit, jumlah sample, dan time series.](/blog/apm-opentelemetry-signoz/images/06-metrics.png)

Metric kustom seperti `demo_request_duration_ms` dan `demo_payments_total` muncul di Metrics Explorer. Di sini Anda bisa membuat grafik, memfilter berdasarkan atribut, lalu menyimpannya sebagai dashboard atau alert.

## Cara membaca alur debugging

Dari screenshot di atas, alur diagnosisnya bisa direkonstruksi seperti ini:

1. **Lihat daftar service.** `demo-payment` punya error rate 10,72%, jauh di atas `demo-api`.
2. **Buka detail service.** Tabel key operations menunjukkan operasi mana yang error dan berapa P99-nya.
3. **Buka trace yang gagal.** Waterfall menunjukkan `payment.charge` sebagai span terakhir yang error.
4. **Buka log terkait.** Filter `service.name = demo-payment` dan severity `ERROR` untuk melihat pesan aslinya.
5. **Perbaiki dan verifikasi.** Setelah deploy, bandingkan error rate dan P99 pada window yang sama.

Yang membuat alur ini cepat adalah **trace ID yang konsisten**. Tanpa propagasi context, Anda hanya punya tiga dashboard yang tidak saling terhubung.

## Alerting

SigNoz bisa membuat alert dari metrics, traces, dan logs. Contoh aturan yang masuk akal untuk service:

- Error rate `> 5%` selama 5 menit.
- P99 latency `> 1 detik` selama 10 menit.
- Tidak ada data dari service selama 5 menit.
- Jumlah log severity `ERROR` naik dua kali lipat dibanding baseline.

Notifikasi bisa dikirim ke Slack, webhook, email, atau channel lain. Seperti biasa, alert yang baik berbasis gejala yang dirasakan pengguna—error rate dan latency—bukan hanya CPU tinggi.

## Expert tips

### 1. Instrumentasi sekali, pakai di mana saja

Pakai OpenTelemetry SDK, bukan SDK khusus vendor. Endpoint collector bisa diganti tanpa mengubah kode aplikasi.

### 2. Ikuti semantic conventions

Gunakan nama standar seperti `service.name`, `http.request.method`, `http.response.status_code`, `db.system`, dan `messaging.system`. Ini membuat dashboard, alert, dan query tetap konsisten.

### 3. Kendalikan cardinality

Jangan jadikan `user_id`, `order_id`, atau URL lengkap sebagai label metric. Label dengan nilai tak terbatas akan membengkak di ClickHouse dan memperlambat query. Simpan detail seperti itu di span attribute atau log, bukan metric label.

### 4. Sampling dengan sadar

Untuk traffic besar, head sampling di SDK menghemat bandwidth. Tetapi jangan buang error: gunakan tail sampling di collector untuk selalu menyimpan trace yang error atau lambat.

### 5. Kirim lewat collector, bukan langsung ke backend

Aplikasi cukup tahu satu endpoint OTLP. Collector menangani batching, retry, sampling, dan routing. Ini juga memudahkan perubahan backend di kemudian hari.

### 6. Log harus terstruktur dan tidak berisi secret

Kirim log sebagai atribut, bukan string campuran. Jangan pernah menulis password, token, atau data pribadi ke log—observability bukan alasan untuk melanggar privasi.

### 7. Atur retensi sejak awal

Traces dan logs bisa tumbuh cepat. Tentukan berapa lama data disimpan, pasang TTL di ClickHouse, dan pantau penggunaan disk. Data lama yang tidak pernah dibaca tetap memakan biaya.

### 8. Pantau sistem monitoringnya

Collector bisa drop span saat antrean penuh. Pantau `otelcol_exporter_send_failed_spans`, ukuran antrean, dan kesehatan ClickHouse. Sistem observability yang mati diam-diam lebih berbahaya daripada tidak punya sistem.

### 9. Amankan endpoint OTLP

Jangan buka 4317/4318 ke internet. Gunakan network internal, TLS, dan autentikasi. Siapa pun yang bisa mengirim data bisa membanjiri penyimpanan atau memalsukan telemetry.

### 10. Mulai dari satu service

Tidak perlu menginstrumentasi seluruh sistem sekaligus. Mulai dari service yang paling sering bermasalah, pastikan trace dan log-nya berguna, lalu perluas.

### 11. Definisikan SLI dan SLO

Error rate dan latency lebih bermakna jika ada target. Misalnya: 99% request checkout berhasil dalam 500 ms. Alert dan dashboard seharusnya mengarah ke target itu.

### 12. Uji saat data hilang

Matikan collector atau putus jaringan, lalu lihat perilaku aplikasi. Apakah aplikasi tetap melayani request? Apakah ada retry yang berlebihan? Runbook yang belum diuji adalah asumsi.

## Troubleshooting

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| Tidak ada data di SigNoz | Endpoint OTLP salah atau collector belum siap | Cek `OTEL_EXPORTER_OTLP_ENDPOINT`, port 4318, dan log collector |
| Service tidak muncul | `service.name` kosong atau time range salah | Set resource attribute dan pilih window waktu yang benar |
| `connection refused` ke 4318 | Collector tidak berjalan atau beda network | Cek `docker ps`, network Compose, dan DNS service |
| Trace terputus antar service | Context tidak dipropagasikan | Pastikan HTTP client terinstrumentasi dan header `traceparent` diteruskan |
| Log tidak terhubung ke trace | Logger tidak memakai context span aktif | Kirim `context: context.active()` saat emit log |
| Metric kustom tidak muncul | Interval ekspor belum jalan atau nama salah | Tunggu minimal satu interval (5 detik di lab), cek Metrics Explorer |
| Query lambat / memori tinggi | Cardinality atribut terlalu besar | Kurangi label unik, gunakan span attribute untuk detail |
| ClickHouse disk penuh | Retensi terlalu panjang | Set TTL, hapus data lama, tambah disk |
| Collector restart loop | RAM kurang dari kebutuhan | Beri minimal 4 GB untuk Docker, cek `docker logs` |
| Waktu antar service tidak cocok | Clock skew | Aktifkan NTP di semua host dan container |

## Checklist

- [ ] Paham perbedaan metrics, traces, dan logs serta korelasinya.
- [ ] Bisa menjelaskan trace, span, attribute, dan context propagation.
- [ ] SigNoz berjalan dan UI bisa diakses.
- [ ] Aplikasi mengirim traces, metrics, dan logs lewat OTLP.
- [ ] Service muncul di daftar dan service map.
- [ ] Bisa membaca trace waterfall untuk menemukan span yang error.
- [ ] Log bisa difilter dan dikaitkan ke trace.
- [ ] Metric kustom muncul dan bisa dibuat grafik.
- [ ] Alert rule untuk error rate dan latency sudah dibuat.
- [ ] Retensi dan kapasitas disk sudah diperhitungkan.
- [ ] Endpoint OTLP tidak terbuka ke publik.
- [ ] Stack bisa dimatikan dan dibersihkan tanpa meninggalkan volume.

## Kesimpulan

APM open source bukan lagi kompromi. OpenTelemetry memberi instrumentasi yang portabel, dan SigNoz menyediakan UI yang cukup lengkap untuk melihat service, trace, log, metric, dan service map dalam satu tempat. Untuk kebutuhan yang mirip Datadog—tanpa tagihan per host—kombinasi ini sangat masuk akal.

Di lab ini, dua service Node.js yang saling memanggil berhasil dimonitor dari ujung ke ujung: daftar service menunjukkan error rate, detail service memecah latency per operasi, trace waterfall menunjukkan `payment.charge` sebagai sumber 502, dan log memberi konteks tambahan. Semua itu berasal dari instrumentasi OpenTelemetry yang sama, tanpa kode khusus SigNoz.

Harga yang dibayar adalah operasional: ClickHouse, collector, retensi, backup, dan keamanan endpoint. Kalau tim Anda belum siap mengelola itu, layanan observability managed seperti Grafana Cloud atau Datadog tetap pilihan yang wajar. Namun untuk tim yang sudah nyaman dengan Docker dan ingin kontrol penuh atas data telemetry, SigNoz adalah titik awal yang kuat.

Langkah berikutnya yang masuk akal: tambahkan sampling di collector, hubungkan alert ke Slack, instrumentasi database dan queue, lalu bandingkan biaya storage sebelum dan sesudah retensi diatur. Observability yang baik bukan yang paling banyak datanya, tetapi yang paling cepat mengantar Anda dari gejala ke akar masalah.
