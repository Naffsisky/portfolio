---
title: 'HashiCorp Vault: Penjelasan, Penerapan, dan Cara Penggunaan'
date: '2026-11-26'
template: 'post'
draft: false
slug: 'hashicorp-vault-panduan'
category: 'Technology'
tags:
  - 'Vault'
  - 'Secrets Management'
  - 'Security'
  - 'DevOps'
  - 'Docker'
  - 'PostgreSQL'
description: 'Panduan HashiCorp Vault dari konsep sampai praktik: seal/unseal, token, policy, secrets engine, KV v2, AppRole, kredensial database dinamis, transit, dan deployment production.'
seoTitle: 'HashiCorp Vault: Konsep, Penerapan & Cara Penggunaan'
seoDescription: 'Belajar HashiCorp Vault: cara kerja seal/unseal, token, policy, dan secrets engine; deployment Docker Raft; praktik KV v2, AppRole, database dinamis, dan transit.'
socialImage: ''
---

Setiap aplikasi butuh secret: password database, API key, private key, token. Pola paling umum—menaruhnya di `.env` atau environment variable—bekerja sampai jumlah service, environment, dan orang yang punya akses bertambah. Di titik itu tidak ada yang tahu secret mana masih dipakai, siapa yang membacanya, dan bagaimana mencabutnya saat bocor.

**HashiCorp Vault** menjawab masalah itu dengan mengubah secret menjadi layanan: setiap permintaan punya identitas, policy, TTL, dan jejak audit. Bukan sekadar file terenkripsi.

Artikel ini membahas tiga hal: **penjelasan konsep**, **penerapan di server sendiri**, dan **cara penggunaan** sehari-hari—dari KV sampai kredensial database dinamis. Untuk integrasi Vault Agent ke aplikasi Next.js di VPS, lihat [Setup HashiCorp Vault](/blog/hashicorp-vault-setup).

## Masalah yang diselesaikan Vault

Sebelum memakai Vault, kenali dulu masalah yang ingin dihilangkan. Kalau masalahnya tidak ada, Vault hanya menambah komponen yang harus dijaga.

| Masalah | Pola tanpa Vault | Dengan Vault |
|---|---|---|
| **Secret sprawl** | `.env` tersebar di laptop, server, CI, dan chat | Satu sumber kebenaran dengan akses terpusat |
| **Tidak ada audit** | Tidak ada catatan siapa membaca secret apa | Semua request tercatat di audit device |
| **Rotasi manual** | Ganti password database satu per satu | Rotasi terjadwal atau otomatis |
| **Tidak bisa dicabut** | Secret yang bocor tetap berlaku | Token dan lease bisa direvoke seketika |
| **Kredensial statis** | Satu user database dipakai semua service | Kredensial dinamis per instance, ber-TTL |
| **Akses terlalu luas** | Semua service memegang semua secret | Policy per identitas dan per path |

Ada satu masalah yang tidak hilang begitu saja: **secret zero**. Aplikasi tetap butuh kredensial awal untuk autentikasi ke Vault. Menyelesaikannya bisa dengan AppRole, service account Kubernetes, IAM cloud, atau response wrapping—bukan dengan menaruh root token di `.env`.

## Apa itu HashiCorp Vault

> Vault adalah layanan manajemen secret berbasis identitas: client autentikasi, menerima token dengan policy tertentu, lalu membaca secret yang diizinkan selama lease-nya berlaku.

Empat properti itu yang membedakannya dari password manager atau file `.env` terenkripsi:

| Properti | Arti |
|---|---|
| **Identity-based** | Akses ditentukan oleh identitas client, bukan lokasi file |
| **Policy-driven** | Setiap token membawa izin eksplisit per path |
| **Leased** | Secret dan token punya TTL serta bisa direvoke |
| **Auditable** | Setiap request dan response tercatat |

Vault **bukan** HSM dan **bukan** tempat menyimpan konfigurasi aplikasi. Ia menyimpan secret, mengelola kunci enkripsi, dan menerbitkan kredensial—bukan menjadi database konfigurasi umum.

Alur request-nya sederhana:

```text
Client (CLI, aplikasi, agent)
   │  1. autentikasi (AppRole, Kubernetes, OIDC, ...)
   ▼
Auth method  ──►  token + policy
   │
   │  2. request ke path secrets engine
   ▼
Secrets engine (kv, database, pki, transit)
   │
   ▼
Barrier encryption  ──►  storage backend (raft, file, consul)
```

## Konsep inti

### Seal dan unseal

Saat pertama dijalankan, Vault dalam keadaan **sealed**. Data di storage terenkripsi oleh barrier, dan kunci barrier dipecah menjadi beberapa **unseal key** dengan skema Shamir. Vault hanya bisa membuka barrier setelah sejumlah key (threshold) dimasukkan.

```bash
vault operator unseal   # key 1
vault operator unseal   # key 2
vault operator unseal   # key 3
```

Konsekuensinya: setelah restart, Vault kembali sealed dan harus di-unseal manual—kecuali memakai **auto-unseal** yang menitipkan kunci ke cloud KMS. Unseal key bukan password biasa; simpan terpisah dari server Vault, jangan di repo, dan jangan di mesin yang sama.

### Token

Setelah autentikasi, semua operasi memakai **token**. Token membawa policy, TTL, dan status renewable. Token bisa dicabut kapan saja, dan pencabutan langsung memutus akses.

**Root token** adalah superuser. Pakai hanya untuk bootstrap: aktifkan auth method, buat policy, buat admin. Setelah itu revoke atau simpan offline.

### Auth method

Auth method menentukan bagaimana client membuktikan identitasnya.

| Method | Cocok untuk |
|---|---|
| **Token** | Bootstrap dan otomasi terbatas |
| **Userpass** | Lab dan akses manusia sederhana |
| **AppRole** | Aplikasi dan service di luar Kubernetes |
| **Kubernetes** | Pod dengan service account |
| **OIDC / JWT** | SSO manusia dan workload identity |
| **AWS / Azure / GCP** | Workload yang punya identitas cloud |
| **LDAP / Cert** | Integrasi direktori atau mTLS |

### Secrets engine

Secrets engine adalah komponen yang menangani jenis secret tertentu. Setiap engine di-mount di path, misalnya `secret/`, `database/`, atau `pki/`.

| Engine | Fungsi |
|---|---|
| **KV v2** | Menyimpan key-value statis dengan versioning |
| **Database** | Membuat user database dinamis per lease |
| **PKI** | Menerbitkan dan mencabut sertifikat X.509 |
| **Transit** | Enkripsi/dekripsi tanpa menyimpan data |
| **SSH** | Menerbitkan SSH credential atau signed key |
| **Cloud** | Kredensial AWS/Azure/GCP sementara |

Perbedaan penting: **KV menyimpan secret statis**, sedangkan **database dan cloud menghasilkan kredensial dinamis**. Kredensial dinamis dibuat saat diminta, punya TTL, dan dicabut otomatis saat lease berakhir.

### Policy

Policy menentukan path apa yang boleh diakses dan dengan capability apa. Contoh untuk aplikasi yang hanya perlu membaca satu folder KV:

```hcl
# app-policy.hcl
path "secret/data/app/*" {
  capabilities = ["read"]
}

path "secret/metadata/app/*" {
  capabilities = ["list", "read"]
}
```

KV v2 memisahkan path `data/` dan `metadata/`. Ini penyebab 403 paling sering: policy sudah benar, tetapi path-nya masih gaya KV v1 (`secret/app/*`).

Capability yang tersedia: `create`, `read`, `update`, `patch`, `delete`, `list`, `sudo`, dan `deny`. `deny` selalu menang, dan `sudo` hanya untuk operasi administratif—jangan diberikan sembarangan.

### Lease dan TTL

Setiap dynamic secret punya **lease**: `lease_id`, `lease_duration`, dan opsi renew. Token juga punya lease. Saat lease berakhir, Vault mencabut kredensial—user database dihapus, sertifikat tidak lagi diperpanjang, token tidak berlaku.

Inilah alasan Vault jauh lebih kuat daripada `.env`: kebocoran secret punya masa berlaku. Dengan TTL pendek, jendela eksploitasi mengecil secara drastis.

### Audit device

Audit device mencatat setiap request dan response. Secara default nilai sensitif di-HMAC, jadi log tidak menyimpan secret mentah.

```bash
vault audit enable file file_path=/vault/logs/audit.log
vault audit list
```

Aktifkan audit **sebelum** menyimpan secret nyata. Log audit sebaiknya dikirim ke SIEM dan disimpan terpisah dari server Vault.

## Kapan memakai Vault

Vault bukan default untuk semua proyek. Pertimbangkan biaya operasionalnya.

**Gunakan Vault bila:**

- Ada banyak service dan environment yang berbagi secret.
- Butuh audit akses dan rotasi kredensial.
- Butuh kredensial database dinamis per instance.
- Butuh PKI internal atau enkripsi sebagai layanan.
- Ada kebutuhan compliance yang mengharuskan kontrol terpusat.

**Mungkin berlebihan bila:**

- Hanya satu aplikasi kecil dengan beberapa secret statis.
- Tidak ada orang yang siap mengelola unseal, backup, dan upgrade.
- Cloud secret manager atau SOPS sudah cukup untuk kebutuhan saat ini.

Untuk tim kecil, **HCP Vault** (managed) bisa menjadi jalan tengah: konsepnya sama, tetapi urusan HA, unseal, dan upgrade diserahkan ke penyedia.

## Penerapan

### Lab: single node dengan Raft

Mode `dev` cocok untuk mencoba, tetapi menyimpan data di memori dan otomatis memakai root token. Untuk lab yang mendekati production, gunakan **Raft integrated storage**.

Lab di artikel ini memakai **Vault 2.2.2** dan **PostgreSQL 16**; semua perintah dan screenshot di bawah berasal dari lab yang benar-benar dijalankan.

`config/vault.hcl`:

```hcl
ui            = true
disable_mlock = true

storage "raft" {
  path    = "/vault/data"
  node_id = "vault-1"
}

listener "tcp" {
  address     = "0.0.0.0:8200"
  tls_disable = true
}

api_addr     = "http://127.0.0.1:8200"
cluster_addr = "http://127.0.0.1:8201"
```

`docker-compose.yml`:

```yaml
services:
  vault:
    image: hashicorp/vault:2.2.2
    container_name: vault
    restart: unless-stopped
    cap_add:
      - IPC_LOCK
    ports:
      - "8200:8200"
      - "8201:8201"
    volumes:
      - ./config:/vault/config:ro
      - vault-data:/vault/data
      - vault-logs:/vault/logs
      - ./backup:/vault/backup
    # Entrypoint image sudah memuat /vault/config.
    # Jangan tambahkan -config lagi di sini.
    command: server

  postgres:
    image: postgres:16-alpine
    container_name: vault-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: vault_admin
      POSTGRES_PASSWORD: vaultadmin123
      POSTGRES_DB: appdb
    volumes:
      - pg-data:/var/lib/postgresql/data

volumes:
  vault-data:
  vault-logs:
  pg-data:
```

Ada dua jebakan yang sering muncul di langkah ini. Pertama, image resmi Vault sudah menjalankan `vault server -config=/vault/config`; menambahkan `-config` lagi di `command` membuat konfigurasi dibaca dua kali dan gagal dengan `bind: address already in use`. Kedua, named volume dibuat milik root sementara proses Vault berjalan sebagai UID 100. Jika log menunjukkan `permission denied` pada `/vault/data/vault.db`, perbaiki ownership volume:

```bash
docker compose down
docker run --rm -v vault-lab_vault-data:/vault/data alpine \
  chown -R 100:1000 /vault/data
docker compose up -d
```

Sesuaikan nama volume dengan hasil `docker volume ls`.

Jalankan, inisialisasi, lalu unseal:

```bash
docker compose up -d
export VAULT_ADDR='http://127.0.0.1:8200'

vault operator init -key-shares=5 -key-threshold=3 \
  > vault-init.txt

# Masukkan tiga unseal key dari vault-init.txt
vault operator unseal
vault operator unseal
vault operator unseal

vault status
vault login <initial-root-token>
```

`vault-init.txt` berisi lima unseal key dan root token. Simpan offline, jangan di repo, dan jangan di server yang sama. Setelah login, segera buat admin policy dan revoke root token bila tidak dipakai lagi.

Untuk lab UI, saya membuat user `admin` lewat `userpass` dengan policy yang memberi akses penuh—hanya untuk lab, bukan pola production:

```bash
vault auth enable userpass
vault policy write admin - <<EOF
path "*" {
  capabilities = ["create", "read", "update", "delete", "list", "sudo"]
}
EOF
vault write auth/userpass/users/admin \
  password='VaultLab!2026' policies=admin
```

Dashboard Vault menampilkan secrets engine aktif, konfigurasi cluster, dan storage Raft:

![Vault UI dashboard|Dashboard Vault 2.2.2 di lab: secrets engine database, secret, dan transit aktif; storage Raft; TLS masih disabled karena ini lab lokal.](/blog/hashicorp-vault-panduan/images/01-dashboard.png)

### Production: HA, TLS, dan auto-unseal

Untuk production, tiga hal ini tidak opsional.

**1. TLS.** Jangan kirim token dan secret lewat HTTP.

```hcl
listener "tcp" {
  address       = "0.0.0.0:8200"
  tls_cert_file = "/vault/config/tls/vault.crt"
  tls_key_file  = "/vault/config/tls/vault.key"
}
```

**2. Auto-unseal.** Titipkan kunci ke KMS agar Vault bisa hidup kembali tanpa manusia.

```hcl
seal "awskms" {
  region     = "ap-southeast-1"
  kms_key_id = "alias/vault-unseal"
}
```

Kredensial AWS sebaiknya datang dari instance role, bukan dari file konfigurasi. Dengan auto-unseal, Vault memakai **recovery keys**, bukan unseal keys.

**3. HA.** Jalankan 3 atau 5 node Raft. Satu leader, sisanya follower; quorum tetap terjaga saat satu node mati.

```hcl
storage "raft" {
  path    = "/vault/data"
  node_id = "vault-1"

  retry_join {
    leader_api_addr     = "https://vault-2:8200"
    leader_ca_cert_file = "/vault/config/tls/ca.crt"
  }

  retry_join {
    leader_api_addr     = "https://vault-3:8200"
    leader_ca_cert_file = "/vault/config/tls/ca.crt"
  }
}
```

Node baru bisa join manual dengan `vault operator raft join https://vault-1:8200`. Untuk deployment Kubernetes, Vault Helm chart sudah menangani konfigurasi HA dan service registration.

### Backup, audit, dan monitoring

Raft snapshot adalah backup utama. Jadwalkan, simpan di lokasi terpisah, dan **uji restore**—backup yang belum pernah direstore hanya asumsi.

```bash
docker compose exec vault \
  vault operator raft snapshot save /vault/backup/vault-$(date +%F).snap
```

Aktifkan audit device dan metrics:

```hcl
telemetry {
  prometheus_retention_time = "30s"
  disable_hostname          = true
}
```

Metrics bisa di-scrape dari `/v1/sys/metrics?format=prometheus`. Yang perlu dipantau: status sealed, keberadaan leader, latency request, jumlah lease, dan error autentikasi.

## Cara penggunaan

### Menyiapkan CLI

```bash
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='<token>'
vault status
```

Untuk production dengan TLS, tambahkan `VAULT_CACERT` bila sertifikatnya dari CA internal.

### KV v2: menyimpan dan membaca secret

```bash
vault secrets enable -path=secret kv-v2

vault kv put secret/app/config \
  DATABASE_URL='postgres://app:rahasia@db:5432/app' \
  API_KEY='sk-live-contoh'

vault kv get secret/app/config
```

KV v2 menyimpan versi. Setiap `put` membuat versi baru, sehingga rotasi dan rollback bisa dilakukan tanpa menghapus data lama.

```bash
# Baca versi tertentu
vault kv get -version=1 secret/app/config

# Rotasi: otomatis menjadi versi 2
vault kv put secret/app/config API_KEY='sk-live-rotated'

# Lihat metadata dan riwayat versi
vault kv metadata get secret/app/config

# Soft delete, undelete, dan destroy satu versi
vault kv delete -versions=1 secret/app/config
vault kv undelete -versions=1 secret/app/config
vault kv destroy -versions=1 secret/app/config

# Hapus seluruh versi dan metadata
vault kv metadata delete secret/app/config

# List
vault kv list secret/app
```

Catatan: di mode `dev`, mount `secret/` biasanya sudah ada sebagai KV v2. Lewati perintah `vault secrets enable` bila path-nya sudah dipakai.

Setelah beberapa kali rotasi, UI menampilkan key dan versi terbaru. Nilai secret disamarkan secara default:

![KV secret|Tiga key di secret/app/config pada versi 3; nilai disamarkan oleh UI dan bisa dibuka satu per satu.](/blog/hashicorp-vault-panduan/images/02-kv-secret.png)

Version History memperlihatkan setiap versi yang pernah dibuat:

![KV version history|Versi 1 sampai 3 tersimpan; versi terbaru ditandai Current dan versi lama tetap bisa dibaca atau di-rollback.](/blog/hashicorp-vault-panduan/images/03-kv-versions.png)

### Policy dan token

```bash
vault policy write app-read app-policy.hcl
vault token create -policy=app-read -ttl=1h
```

Uji dengan token hasil output:

```bash
VAULT_TOKEN='<token-baru>' vault kv get secret/app/config
```

Token sebaiknya ber-TTL pendek dan renewable. Hindari token tanpa expiry untuk aplikasi—lebih baik aplikasi meminta token baru secara berkala.

Policy yang tersimpan bisa diperiksa di UI:

![ACL policy|Policy app-read hanya memberi read pada secret/data/app/* dan list/read pada metadata; tidak ada akses ke path lain.](/blog/hashicorp-vault-panduan/images/04-policy.png)

### AppRole untuk aplikasi

AppRole memisahkan `role_id` (identitas) dan `secret_id` (kredensial), sehingga tidak ada satu nilai tunggal yang bisa dipakai selamanya.

```bash
vault auth enable approle

vault write auth/approle/role/app \
  token_policies="app-read" \
  token_ttl=1h \
  token_max_ttl=4h \
  secret_id_ttl=24h

ROLE_ID=$(vault read -field=role_id auth/approle/role/app/role-id)
SECRET_ID=$(vault write -f -field=secret_id auth/approle/role/app/secret-id)
```

Login dan ambil token:

```bash
VAULT_TOKEN=$(vault write -format=json auth/approle/login \
  role_id="$ROLE_ID" \
  secret_id="$SECRET_ID" | jq -r '.auth.client_token')
```

`secret_id` adalah bagian yang paling sensitif. Kirim lewat response wrapping atau Vault Agent, jangan lewat chat, repo, atau image container. Untuk pola Agent + template `.env`, lihat [artikel setup Vault](/blog/hashicorp-vault-setup).

Auth method yang aktif terlihat di Access Control:

![Auth methods|AppRole, token, dan userpass aktif di cluster lab; AppRole dipakai aplikasi, userpass hanya untuk akses manusia.](/blog/hashicorp-vault-panduan/images/05-auth-methods.png)

### Kredensial database dinamis

Ini fitur yang paling sering menjadi alasan orang memakai Vault. Vault membuat user database baru untuk setiap permintaan, lalu menghapusnya saat lease berakhir.

```bash
vault secrets enable database

vault write database/config/appdb \
  plugin_name=postgresql-database-plugin \
  allowed_roles="app-readonly" \
  connection_url="postgresql://{{username}}:{{password}}@db:5432/app?sslmode=disable" \
  username="vault_admin" \
  password="password-admin-awal"

# Setelah konfigurasi, Vault mengganti password admin
# dan hanya Vault yang mengetahuinya
vault write -f database/rotate-root/appdb

vault write database/roles/app-readonly \
  db_name=appdb \
  creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; GRANT SELECT ON ALL TABLES IN SCHEMA public TO \"{{name}}\";" \
  default_ttl="1h" \
  max_ttl="24h"
```

Minta kredensial:

```bash
vault read database/creds/app-readonly
```

Output berisi `username`, `password`, dan `lease_id`. Setelah satu jam, user tersebut dihapus otomatis. Untuk mencabut lebih awal:

```bash
vault lease revoke -prefix database/creds/app-readonly
```

Pola ini menghilangkan password database statis dari aplikasi. Aplikasi cukup bisa mengakses Vault; kredensial database-nya berumur pendek.

Role dynamic-nya bisa diperiksa di UI:

![Database role|Role app-readonly bertipe dynamic dengan TTL 1 jam dan max TTL 1 hari; creation statement membuat user PostgreSQL baru untuk setiap lease.](/blog/hashicorp-vault-panduan/images/06-database-role.png)

### Transit: enkripsi sebagai layanan

Transit tidak menyimpan data. Ia menyimpan kunci enkripsi dan melakukan encrypt/decrypt atas permintaan—cocok untuk data sensitif yang tetap disimpan di database aplikasi.

```bash
vault secrets enable transit
vault write -f transit/keys/app-key

CIPHERTEXT=$(vault write -field=ciphertext transit/encrypt/app-key \
  plaintext=$(printf '%s' 'data rahasia' | base64))

vault write -field=plaintext transit/decrypt/app-key \
  ciphertext="$CIPHERTEXT" | base64 -d
```

Ciphertext berformat `vault:v1:...` dan hanya bisa didekripsi oleh Vault. Rotasi kunci dilakukan dengan `vault write -f transit/keys/app-key/rotate`; data lama tetap bisa didekripsi selama `min_decryption_version` mengizinkan.

Key Transit di UI:

![Transit key|Key app-key bertipe aes256-gcm96; auto-rotation belum aktif sehingga rotasi dilakukan manual atau lewat kebijakan tersendiri.](/blog/hashicorp-vault-panduan/images/07-transit-key.png)

### HTTP API

Semua yang dilakukan CLI sebenarnya adalah panggilan HTTP. Contoh membaca KV v2:

```bash
curl -s \
  -H "X-Vault-Token: $VAULT_TOKEN" \
  "$VAULT_ADDR/v1/secret/data/app/config" | jq '.data.data'
```

Aplikasi bisa memakai SDK resmi (Go, Python, Java, .NET) atau HTTP client biasa. Yang penting: token tidak pernah ditulis ke log, dan koneksi memakai TLS.

## Alur lengkap di aplikasi

1. Admin menulis secret ke KV atau mengonfigurasi dynamic role.
2. Aplikasi (atau Vault Agent) autentikasi memakai AppRole, service account, atau identitas cloud.
3. Vault menerbitkan token dengan policy dan TTL sesuai role.
4. Aplikasi membaca secret yang diizinkan, atau meminta kredensial database dinamis.
5. Saat TTL habis, token dan kredensial dicabut otomatis.
6. Setiap langkah tercatat di audit device.

Yang perlu disiapkan aplikasi: mekanisme retry saat Vault sementara tidak tersedia, cache secret sampai mendekati expiry, dan perilaku **fail-closed**—jangan diam-diam memakai secret lama atau default password saat Vault gagal.

## Expert tips

### 1. Root token hanya untuk bootstrap

Setelah policy dan auth method siap, revoke root token. Simpan root token di tempat offline hanya untuk keadaan darurat.

### 2. Terapkan least privilege per service

Satu policy per aplikasi, satu path per kebutuhan. Jangan memakai `path "*"` hanya karena lebih cepat.

### 3. TTL pendek, bukan token abadi

Token dan kredensial berumur pendek membatasi dampak kebocoran. Renewal lebih aman daripada token tanpa expiry.

### 4. Pilih dynamic credentials bila tersedia

Untuk database dan cloud, kredensial dinamis lebih baik daripada secret statis di KV. KV tetap berguna untuk API key pihak ketiga yang tidak mendukung rotasi.

### 5. Aktifkan audit sejak hari pertama

Audit setelah insiden tidak berguna. Aktifkan sebelum secret nyata masuk, dan kirim log ke sistem terpisah.

### 6. Backup Raft dan uji restore

Snapshot yang tidak pernah direstore belum terbukti. Lakukan restore di lab secara berkala.

### 7. Pisahkan unseal key dari server

Jangan simpan unseal key di mesin Vault yang sama. Untuk production serius, gunakan auto-unseal dengan KMS.

### 8. TLS di semua listener

HTTP hanya untuk lab lokal. Gunakan sertifikat dari CA internal atau public CA, dan set `VAULT_CACERT` di client.

### 9. Lindungi secret-id dan response wrapping

`secret_id` yang bocor sama dengan identitas aplikasi yang bocor. Gunakan `secret_id_ttl`, batasi `secret_id_num_uses`, dan kirim lewat response wrapping bila memungkinkan.

### 10. Jangan simpan konfigurasi umum di Vault

Vault bukan database konfigurasi. Simpan secret saja; konfigurasi non-sensitif tetap di config repo atau parameter store.

### 11. Pantau lease dan token yang menggantung

Lease yang tidak pernah dicabut menumpuk. Audit token dan lease secara berkala, lalu revoke yang tidak terpakai.

### 12. Uji saat Vault mati

Matikan Vault di lab dan lihat reaksi aplikasi. Runbook yang belum diuji adalah asumsi.

## Troubleshooting

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| `Vault is sealed` | Vault baru restart dan belum di-unseal | Unseal dengan threshold key, atau aktifkan auto-unseal |
| `403 permission denied` | Policy tidak cocok dengan path | Cek path KV v2 (`data/`, `metadata/`) dan isi token |
| `missing client token` | `VAULT_TOKEN` kosong atau belum login | Set token atau jalankan `vault login` |
| Token expired | TTL habis dan tidak di-renew | Renew token atau minta token baru |
| `server gave HTTP response to HTTPS client` | Skema `VAULT_ADDR` salah | Samakan skema dengan listener |
| `connection refused` | Alamat, port, atau firewall | Cek `VAULT_ADDR`, port 8200, dan network |
| `permission denied` pada `/vault/data/vault.db` | Named volume dimiliki root, Vault berjalan sebagai UID 100 | `chown -R 100:1000` volume data sebelum start |
| `bind: address already in use` saat start | `-config` ditambahkan dua kali: dari entrypoint image dan dari `command` | Gunakan `command: server` saja; entrypoint sudah memuat `/vault/config` |
| `no leader` | Quorum Raft hilang | Hidupkan node, cek network, pulihkan dari snapshot |
| Secret tidak ditemukan | Path atau mount salah | Cek `vault secrets list` dan path lengkap |
| `permission denied` saat `kv list` | Tidak ada capability `list` di metadata | Tambahkan `list` pada `secret/metadata/...` |
| `x509: certificate signed by unknown authority` | CA internal belum dipercaya | Set `VAULT_CACERT` atau install CA |
| Lease habis terlalu cepat | `default_ttl` role terlalu pendek | Sesuaikan TTL dan strategi renewal |
| Unseal gagal setelah restore | Data dan kunci tidak cocok | Gunakan unseal key dari backup yang sama |

## Checklist

- [ ] Paham seal/unseal, token, policy, dan lease.
- [ ] Bisa menjalankan Vault single node dengan Raft.
- [ ] Bisa inisialisasi, unseal, dan login dengan aman.
- [ ] Bisa menyimpan, membaca, dan merotasi secret di KV v2.
- [ ] Bisa menulis policy least privilege.
- [ ] Bisa autentikasi aplikasi dengan AppRole.
- [ ] Bisa memakai kredensial database dinamis.
- [ ] Bisa memakai Transit untuk encrypt/decrypt.
- [ ] Audit device aktif dan log tersimpan terpisah.
- [ ] Backup Raft terjadwal dan restore sudah diuji.
- [ ] TLS dan auto-unseal aktif di production.
- [ ] Monitoring sealed, leader, lease, dan error autentikasi berjalan.

## Kesimpulan

HashiCorp Vault bukan sekadar tempat menyimpan `.env` yang dienkripsi. Ia mengubah cara aplikasi mendapatkan secret: lewat identitas, policy, dan lease yang bisa dicabut. Secret statis tetap ada di KV, tetapi kredensial database, cloud, dan sertifikat bisa dibuat dinamis dengan TTL pendek.

Untuk menerapkannya, urutan yang masuk akal adalah: jalankan Vault dengan Raft, inisialisasi dan unseal, aktifkan audit, buat policy, lalu pindahkan aplikasi ke AppRole atau identitas workload. Setelah itu baru tambahkan dynamic credentials dan Transit sesuai kebutuhan.

Yang paling sering diremehkan bukan fiturnya, melainkan operasionalnya: unseal key, backup, TLS, dan cara aplikasi bersikap saat Vault tidak tersedia. Vault yang aktif tetapi tidak pernah diuji restore dan tidak punya auto-unseal bisa menjadi titik gagal tunggal yang lebih berbahaya daripada `.env` yang ingin digantikan.

Lab artikel ini menjalankan Vault 2.2.2 dengan Raft dan PostgreSQL 16: inisialisasi 5/3, unseal, KV v2 sampai tiga versi, policy least privilege, AppRole, kredensial database dinamis, Transit, dan audit device. Screenshot dashboard di atas diambil dari UI Vault yang benar-benar berjalan, bukan mockup.

Untuk langkah integrasi ke aplikasi di VPS—Vault Agent, template `.env`, dan AppRole—lanjutkan ke [Setup HashiCorp Vault: dari Development hingga Integrasi Aplikasi di VPS](/blog/hashicorp-vault-setup).
