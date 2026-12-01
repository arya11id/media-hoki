# PANDUAN INSTALASI AI NEWSROOM — UNTUK AGENT PELAKSANA

**Versi panduan:** 1.0 (24 November 2026)  
**Target:** AI Newsroom M1–M2 + React Agent Control Center (development lokal)  
**Paket sumber:** `ai-newsroom-m1-m2-control-center.zip`  
**Sistem yang disarankan:** Ubuntu 24.04 LTS, atau Windows 11 + WSL2 Ubuntu + Docker Desktop  
**Output yang wajib dicapai:** Login dashboard, 13 role agent terdaftar, PostgreSQL dan Redis berfungsi, 1 RSS terbaca, workflow mock dievaluasi, laporan hasil instalasi dibuat.

> **PENTING:** Paket adalah **overlay** source code aplikasi, **bukan project Laravel lengkap**. Harus dibuat Laravel 12 baru, lalu file overlay digabung. Jangan mencoba `composer install` langsung pada direktori `backend/` dari ZIP karena tidak menyertakan seluruh skeleton Laravel, `composer.json`, atau `vendor/`.
>
> **Batas MVP:** empat agent Discovery yang dijalankan; sembilan role lain sudah terdaftar pada dashboard tetapi belum memiliki pipeline produksi penuh. `NEWSROOM_AI_MODE=mock` **tidak** melakukan evaluasi berita sungguhan dan hasilnya **bukan** rekomendasi editorial yang tervalidasi. Publikasi sosial media belum tersedia.

---

## A. INSTRUKSI OPERASIONAL UNTUK AGENT INSTALASI

Anda adalah **senior DevOps + Laravel engineer** yang diberi tugas memasang proyek ini dari awal, bertahap, dan memverifikasi hasil tiap tahap. Kerjakan sesuai urutan; jangan mengasumsikan layanan telah terpasang. Untuk Windows, utamakan **WSL2 Ubuntu** agar perintah Linux konsisten. Jangan memasang paket OS atau mengganti konfigurasi sistem tanpa izin pemilik mesin bila membutuhkan hak administrator.

**Aturan eksekusi:**
1. Lakukan *preflight* dan laporkan apakah mesin menggunakan Ubuntu asli atau WSL2; periksa port `8000`, `5433`, `6379`, `8642`, `20128`.
2. Mulai dalam **mock mode**. **Jangan meminta kunci Hermes, 9Router, atau Brave sebelum smoke test lokal berhasil**.
3. Jangan mencetak `.env`, token, password, atau secret ke log/chat. Gunakan placeholder, environment variables, atau secret store.
4. Jangan menjalankan `migrate:fresh`, `db:wipe`, `docker compose down -v`, atau perintah destruktif pada data yang ada. Jika port/database dipakai layanan lain, minta persetujuan untuk memilih port alternatif.
5. Periksa `composer`, `npm`, `artisan`, migrasi, endpoint health dan queue di setiap tahap. Jika error, diagnosa penyebabnya dan perbaiki; jangan melompati tahap.
6. **Jangan mengekspos** Laravel dev server, API internal, Redis, PostgreSQL, Hermes, MCP, atau 9Router ke internet; gunakan `127.0.0.1`.
7. Kerjakan perubahan hanya di workspace proyek. Jangan mengubah sumber arsip tanpa membuat salinan kerja.
8. Integrasi AI nyata baru boleh diaktifkan setelah pengguna menyediakan kredensial/otorisasi dan memilih layanan berbiaya.
9. Akhiri dengan laporan `INSTALL_REPORT.md` berisi: environment, versi tool, langkah selesai, hasil verifikasi, masalah yang tersisa, dan URL dashboard. **Jangan sertakan secret**.
10. Jangan menyatakan “berhasil” untuk integrasi yang belum benar-benar diuji.

### Definition of Done (MVP instalasi)

- [ ] `php artisan --version` menunjukkan Laravel 12.
- [ ] `docker compose ... ps` menunjukkan PostgreSQL dan Redis berjalan serta sehat (jika healthcheck tersedia).
- [ ] `php artisan migrate:status` menunjukkan migrasi newsroom berhasil.
- [ ] `php artisan newsroom:seed-agents` berhasil dan database memuat **13 agent definitions**.
- [ ] Admin bisa login ke `http://127.0.0.1:8000/newsroom/login`.
- [ ] Dashboard React tampil tanpa error JavaScript fatal.
- [ ] Minimal satu RSS source ada dan `newsroom:scan --now` mendispatch job.
- [ ] Worker memproses job; kandidat dan workflow tampak di dashboard atau API.
- [ ] Workflow mock menunjukkan jejak agent dan keputusan akhir (biasanya `needs_review` karena tidak diverifikasi).
- [ ] Feature test dijalankan dan hasil *pass/fail* dicatat secara jujur.
- [ ] `INSTALL_REPORT.md` dibuat.

---

## B. PERSIAPAN MESIN

### B1. Pilih sistem kerja

**Pilihan disarankan:** Windows 11 + WSL2 Ubuntu 24.04 + Docker Desktop dengan WSL Integration aktif; atau server/PC Ubuntu 24.04 asli.

Pada Windows, lakukan pemasangan WSL2 dan Docker Desktop melalui proses resmi dan aktifkan integrasi Ubuntu. Jalankan seluruh perintah berikutnya **di terminal Ubuntu/WSL**, bukan PowerShell, kecuali pemeriksaan awal WSL/Docker Desktop. Simpan proyek di filesystem Linux (`~/projects/ai-newsroom`), bukan `/mnt/c`, untuk menghindari masalah permission dan performa.

### B2. Pemeriksaan prasyarat

```bash
uname -a
php -v || true
composer --version || true
node -v || true
npm -v || true
python3 --version || true
docker --version || true
docker compose version || true
php -m | grep -Ei 'pdo_pgsql|pgsql|redis|mbstring|xml|curl|zip|openssl|fileinfo|dom|tokenizer' || true
```

Minimal kebutuhan:

| Komponen | Versi rekomendasi | Fungsi |
|---|---|---|
| PHP | 8.3 atau kompatibel Laravel 12 (minimal 8.2) | Backend |
| Composer | 2.x | Dependensi PHP |
| Node.js | LTS yang kompatibel Vite yang terpasang (cek `node --version`) | React/Vite |
| Python | 3.11+ | FastMCP |
| Docker + Compose v2 | Versi stabil | PostgreSQL dan Redis |
| PostgreSQL | 16 di Compose | Penyimpanan |
| Redis | 7 di Compose | Queue/cache |

> Bila mesin sudah memiliki PHP/Node/Composer yang cocok, **jangan install ulang**. Contoh apt di bawah untuk Ubuntu dengan paket tersedia, bukan kewajiban mengikuti versi paket secara kaku.

### B3. Memasang dependensi (Ubuntu)

```bash
sudo apt update
sudo apt install -y git unzip curl ca-certificates software-properties-common \
  php-cli php-common php-mbstring php-xml php-curl php-zip php-pgsql php-redis \
  python3 python3-venv python3-pip
```

Composer: gunakan paket resmi/distribusi yang terpercaya; misalnya `sudo apt install composer` **jika versinya memenuhi Composer 2**. Untuk Node.js, pakai Node LTS melalui pengelola versi seperti `nvm` atau paket resmi, kemudian cek `node -v` dan `npm -v`. Instal Docker Engine/Compose atau gunakan Docker Desktop WSL Integration sesuai sistem; jangan otomatis mengunduh skrip instalasi tak diperiksa.

### B4. Memeriksa konflik port

```bash
for port in 8000 5433 6379 8642 20128; do
  echo "=== $port ==="
  ss -ltn "( sport = :$port )" || true
done
```

Port `5433` dan `6379` akan digunakan container database/cache; `8000` dipakai Laravel. Hermes (`8642`) dan 9Router (`20128`) hanya diperlukan pada tahap AI nyata. Jika konflik, ubah port host di Compose dan `.env` secara konsisten.

---

## C. EKSTRAK ARSIP DAN BANGUN LARAVEL 12

Anggap file `ai-newsroom-m1-m2-control-center.zip` sudah berada dalam lokasi yang dapat diakses agent, misalnya `~/Downloads/` atau mount file yang diberikan pengguna. **Jangan menganggap lokasi file pasti sama pada setiap mesin**; cari dan konfirmasi dulu.

```bash
mkdir -p ~/projects/ai-newsroom
cd ~/projects/ai-newsroom

# Ganti jalur arsip dengan lokasi sebenarnya:
unzip /PATH/TO/ai-newsroom-m1-m2-control-center.zip

# Periksa isi overlay:
ls -la ai-newsroom-m1-m2/
ls ai-newsroom-m1-m2/backend/app/Services/Newsroom

# Buat Laravel baru:
composer create-project laravel/laravel backend-app '^12.0'

# Gabungkan overlay ke skeleton Laravel:
cp -a ai-newsroom-m1-m2/backend/. backend-app/
```

**Catatan penggabungan:** file overlay `bootstrap/app.php`, `routes/web.php`, `routes/api.php`, `routes/console.php`, serta `vite.config.js` **akan menggantikan file standar**. Hal ini disengaja untuk instalasi Laravel baru yang bersih. Jangan lakukan overlay ini pada aplikasi Laravel lain yang sudah memiliki route/bisnis, karena perubahan dapat menimpa konfigurasi existing.

```bash
cd ~/projects/ai-newsroom/backend-app
cp .env.example .env
php artisan key:generate
php artisan --version
php artisan list | grep newsroom
```

Jika `php artisan list` tidak menampilkan `newsroom:scan`, `newsroom:seed-demo`, `newsroom:seed-agents`, `newsroom:create-admin`, periksa overlay, autoload Composer, dan `bootstrap/app.php`.

---

## D. JALANKAN POSTGRESQL & REDIS

Dari root workspace:

```bash
cd ~/projects/ai-newsroom
docker compose -f ai-newsroom-m1-m2/infra/docker-compose.yml up -d
docker compose -f ai-newsroom-m1-m2/infra/docker-compose.yml ps
```

Konfigurasi bawaan Compose:

| Layanan | Host lokal | Database/User | Credential demo |
|---|---|---|---|
| PostgreSQL | `127.0.0.1:5433` | `newsroom` / `newsroom` | `newsroom_dev_only` |
| Redis | `127.0.0.1:6379` | — | tanpa password untuk loopback development |

**Jangan gunakan password default ini pada deployment produksi.** Volume persistent milik Compose menyimpan data lintas restart; jangan hapus volume saat troubleshooting kecuali benar-benar memahami konsekuensinya.

Uji database:

```bash
docker compose -f ai-newsroom-m1-m2/infra/docker-compose.yml exec -T postgres \
  pg_isready -U newsroom

docker compose -f ai-newsroom-m1-m2/infra/docker-compose.yml exec -T redis \
  redis-cli ping
```

Output Redis yang diharapkan: `PONG`.

---

## E. KONFIGURASI `.env` LARAVEL

Buka `~/projects/ai-newsroom/backend-app/.env`. **Gabungkan nilai** di bawah dengan nilai standar Laravel. Jangan mengganti seluruh `.env` dengan file `.env.newsroom.example` sebab file tersebut hanya contoh variabel tambahan.

```dotenv
APP_NAME="AI Newsroom"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5433
DB_DATABASE=newsroom
DB_USERNAME=newsroom
DB_PASSWORD=newsroom_dev_only

CACHE_STORE=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=file
REDIS_CLIENT=phpredis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379

NEWSROOM_AI_MODE=mock
NEWSROOM_INTERNAL_KEY=REPLACE_WITH_LONG_RANDOM_SECRET
NEWSROOM_FETCH_MAX_BYTES=1048576
NEWSROOM_FETCH_TIMEOUT=12

NINEROUTER_BASE_URL=http://127.0.0.1:20128/v1
NINEROUTER_API_KEY=
NINEROUTER_MODEL=
NINEROUTER_MODEL_FAST=
NINEROUTER_MODEL_BALANCED=
NINEROUTER_MODEL_REASONING=
NINEROUTER_MODEL_VISION=
NINEROUTER_MODEL_ANALYTICS=

HERMES_BASE_URL=http://127.0.0.1:8642/v1
HERMES_API_KEY=
HERMES_MODEL=hermes-agent
BRAVE_SEARCH_API_KEY=
```

Generate random internal key menggunakan Python (jangan cetak ke log bersama secret lainnya):

```bash
python3 - <<'PY'
from pathlib import Path
import secrets
p=Path.home()/'projects/ai-newsroom/backend-app/.env'
text=p.read_text()
text=text.replace('NEWSROOM_INTERNAL_KEY=REPLACE_WITH_LONG_RANDOM_SECRET',
                  'NEWSROOM_INTERNAL_KEY='+secrets.token_urlsafe(48))
p.write_text(text)
print('Internal API key generated in .env (value hidden)')
PY
```

**Catatan:** gunakan `REDIS_CLIENT=phpredis` hanya jika `php -m` menunjukkan modul Redis tersedia. Jika tidak, instal ekstensi atau gunakan client Predis dengan dependensi `composer require predis/predis` dan atur `REDIS_CLIENT=predis`.

Terapkan konfigurasi:

```bash
cd ~/projects/ai-newsroom/backend-app
php artisan config:clear
php artisan cache:clear
php artisan migrate --force
php artisan migrate:status
```

Jika migrasi gagal, catat pesan error persisnya. Periksa `DB_HOST/PORT`, PHP `pdo_pgsql`, kesehatan container, dan isi file migrasi. **Jangan hapus database secara otomatis**.

---

## F. SEED AGENT, RSS, DAN ADMIN

```bash
cd ~/projects/ai-newsroom/backend-app
php artisan newsroom:seed-demo
php artisan newsroom:seed-agents
php artisan newsroom:create-admin admin@example.org
```

Perintah admin meminta password secara interaktif. Gunakan password kuat minimal 12 karakter yang dipilih pemilik sistem; jangan kirim password lewat laporan atau chat. Ganti `admin@example.org` dengan email admin sebenarnya.

Seeder demo menambahkan sumber RSS NASA `https://www.nasa.gov/feed/`, untuk smoke test saja. Feed eksternal bisa berubah atau menolak request; kegagalan satu sumber bukan bukti sistem rusak. Jika demo feed tidak lagi valid, tambahkan RSS aktif yang sah melalui dashboard dan ulangi scan.

Verifikasi jumlah role tanpa membuka shell SQL manual jika tidak perlu:

```bash
php artisan tinker --execute='echo App\Models\AgentDefinition::count();'
```

Hasil yang diharapkan: `13`. Pada tahap MVP, **hanya empat Discovery Agent yang memiliki pipeline terimplementasi**, meski seluruh role telah terdaftar.

---

## G. INSTALL FRONTEND REACT DAN JALANKAN LOKAL

```bash
cd ~/projects/ai-newsroom/backend-app
npm install
npm install react react-dom
npm install -D @vitejs/plugin-react
npm run build
```

Jika `npm run build` gagal karena versi Node/Vite, gunakan Node LTS yang memenuhi persyaratan `engines` dari package terpasang. **Jangan mengubah kode React sebelum memastikan dependensi kompatibel.**

Untuk development, jalankan tiga terminal terpisah:

**Terminal 1 — Laravel Web:**

```bash
cd ~/projects/ai-newsroom/backend-app
php artisan serve --host=127.0.0.1 --port=8000
```

**Terminal 2 — Redis queue worker:**

```bash
cd ~/projects/ai-newsroom/backend-app
php artisan queue:work redis --queue=rss-fetch,agent-discovery --tries=3 --timeout=180
```

**Terminal 3 — Vite development server (opsional jika sudah build):**

```bash
cd ~/projects/ai-newsroom/backend-app
npm run dev
```

Buka browser: **http://127.0.0.1:8000/newsroom/login**. Login dengan admin yang dibuat. Jika hanya menjalankan `npm run build`, Laravel akan menggunakan asset hasil build; `npm run dev` dipakai untuk hot-reload pengembangan.

**Untuk pemeriksaan web:**

```bash
curl -I http://127.0.0.1:8000/up
curl -I http://127.0.0.1:8000/newsroom/login
php artisan route:list --path=newsroom
```

Endpoint data dashboard membutuhkan login sesi; akses tanpa login seharusnya dialihkan/ditolak, bukan mengembalikan data sensitif.

---

## H. PENGUJIAN END-TO-END MODE MOCK

Dengan `NEWSROOM_AI_MODE=mock`, worker berjalan, dan sumber RSS aktif:

```bash
cd ~/projects/ai-newsroom/backend-app
php artisan newsroom:scan --now
```

Alternatif: klik pemindaian dari dashboard. Pastikan worker terminal menerima pekerjaan, lalu periksa:

1. Menu **RSS Sources**: ada sumber feed aktif.
2. Menu **News Candidates**: artikel baru muncul (jika feed menyediakan artikel baru).
3. Menu **Workflow Monitor**: masing-masing kandidat memiliki proses dan status.
4. Detail workflow: hasil `news_scout`, `trend_analyst`, `fact_checker`, `content_evaluator` tercatat.
5. Status akhirnya lazimnya `needs_review`, karena mock tidak menyediakan verifikasi fakta nyata.

Jika berita tidak muncul: cek log Laravel dan job queue:

```bash
php artisan queue:failed
php artisan queue:work redis --queue=rss-fetch,agent-discovery --once -vvv
php artisan tinker --execute='echo "sources=".App\Models\RssSource::count()." candidates=".App\Models\NewsCandidate::count()." workflows=".App\Models\Workflow::count();'
tail -n 80 storage/logs/laravel.log
```

**Jangan** menganggap RSS kosong berarti error kode. Validasi dahulu HTTP response, feed XML/Atom, sertifikat, DNS, dan apakah sumber benar-benar mengirim item yang sesuai filter.

### Test otomatis

```bash
php artisan test --filter=NewsroomWorkflowTest
php artisan test --filter=NewsroomDashboardTest
```

Jika test gagal karena database pengujian, sediakan database test terisolasi dan jangan izinkan test menghapus data development/produksi. Laporkan hasil tes aktual, jangan mengarang hasil pass.

---

## I. MENGAKTIFKAN MCP SERVER (SETELAH MOCK LULUS)

MCP yang tersedia pada paket adalah **stdio FastMCP server** yang berkomunikasi dengan internal API Laravel. Ia menyediakan empat tool: `list_rss_sources`, `get_candidates`, `get_candidate`, dan `submit_evaluation_request`. MCP ini **belum** menyediakan tool browsing/web research sendiri; web research yang ada saat ini ditangani adaptor Laravel/Brave.

```bash
cd ~/projects/ai-newsroom/ai-newsroom-m1-m2/mcp-server
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Saat mendaftarkan MCP ke Hermes, pastikan proses MCP menerima environment:

```text
NEWSROOM_API_URL=http://127.0.0.1:8000/api/internal/newsroom
NEWSROOM_INTERNAL_KEY=<NILAI_DARI_BACKEND_APP_ENV>
```

Kunci API harus sama dengan Laravel, tetapi **jangan menyalin nilainya ke source code, repository, atau laporan**. Jangan jalankan `python server.py` tanpa perlu sambil mengharapkan server HTTP di port tertentu: server ini menggunakan **stdio** dan biasanya diluncurkan otomatis oleh client MCP (Hermes). Ketika menjalankan manual, proses dapat tampak menunggu input; itu normal untuk stdio.

Daftarkan perintah Python `.venv/bin/python` dan path `server.py` sebagai tool MCP stdio **sesuai sintaks CLI Hermes yang benar pada versi terpasang**. Verifikasi dengan help/dokumentasi CLI Hermes saat instalasi; jangan menebak flag `hermes mcp add`. Kemudian uji satu tool read-only seperti `list_rss_sources`.

**Persyaratan:** karena MCP memanggil Laravel di `127.0.0.1:8000`, jika Hermes/MCP berada di container atau host berbeda, alamat loopback itu tidak menunjuk ke mesin Laravel. Gunakan nama service internal/private networking yang tepat.

---

## J. HERMES + 9ROUTER — OPSIONAL, AKTIFKAN TERAKHIR

Tahap ini hanya dijalankan setelah pengguna mengonfirmasi layanan, kredensial, dan biaya. **Jangan klaim konfigurasi universal** karena CLI Hermes, pemetaan model 9Router, serta fitur tool calling dapat berubah antarversi.

### J1. Verifikasi 9Router secara terpisah

- Pasang dan konfigurasi 9Router dari dokumentasi/respository resmi yang dipilih pengguna.
- Jalankan instance pada jaringan lokal/privat; default starter mengasumsikan `http://127.0.0.1:20128/v1`.
- Pastikan API key dan provider/model upstream tersedia.
- Uji `/v1/models` dengan kunci valid, **jangan bocorkan kunci**.
- Pilih **model ID yang benar-benar muncul** untuk `NINEROUTER_MODEL` dan alias per agent.
- Uji endpoint chat completion serta output JSON sederhana secara terpisah sebelum mengubah mode Laravel.

Contoh pemeriksaan (token disediakan dari environment shell, bukan hardcoded):

```bash
curl -fsS http://127.0.0.1:20128/v1/models \
  -H "Authorization: Bearer ${NINEROUTER_API_KEY}" | head -c 1000
```

Jangan jalankan command di atas apabila output menampilkan token atau metadata sensitif yang tidak perlu dibagikan.

### J2. Aktifkan mode router lebih dahulu

Pada `backend-app/.env`:

```dotenv
NEWSROOM_AI_MODE=router
NINEROUTER_BASE_URL=http://127.0.0.1:20128/v1
NINEROUTER_API_KEY=<SECRET>
NINEROUTER_MODEL=<REAL_MODEL_ID>
```

Kemudian:

```bash
php artisan config:clear
php artisan queue:restart
```

Mode `router`: News Scout tetap deterministik, sedangkan Trend Analyst, Fact Checker, dan Content Evaluator menggunakan 9Router. Jika `BRAVE_SEARCH_API_KEY` kosong, web research tidak berjalan; hasil fact check **bukan** verifikasi independen. Pantau biaya, token, status, dan error.

### J3. Aktifkan Hermes sesudah router sehat

- Instal Hermes dari sumber resminya; verifikasi versi, API server, dan perintah konfigurasi yang berlaku.
- Konfigurasi model Hermes melalui custom OpenAI-compatible provider yang mengarah ke 9Router. Ini konfigurasi **terpisah** dari `.env` Laravel.
- Jalankan Hermes API secara privat; starter mengasumsikan `http://127.0.0.1:8642/v1`.
- Daftarkan MCP stdio internal dan uji tool read-only.
- Konfigurasikan `.env` Laravel:

```dotenv
NEWSROOM_AI_MODE=hermes
HERMES_BASE_URL=http://127.0.0.1:8642/v1
HERMES_API_KEY=<SECRET>
HERMES_MODEL=hermes-agent
```

- Jalankan `php artisan config:clear`, restart queue worker, uji satu kandidat saja dahulu.
- Jika terjadi error kompatibilitas, kembali ke `NEWSROOM_AI_MODE=mock` atau `router` sambil diagnosis; **jangan** memaksa full automation.

**Perilaku kode saat ini:** `hermes` hanya digunakan untuk memilih shortlist News Scout; tiga langkah discovery setelahnya menggunakan 9Router. MCP merupakan tool internal tambahan dan bukan syarat mock mode. Periksa service `ModelRouter.php` dan `DiscoveryPipeline.php` sebelum mengklaim end-to-end agent tool-calling berjalan sepenuhnya.

---

## K. TROUBLESHOOTING CEPAT

| Gejala | Kemungkinan masalah | Pemeriksaan / tindak lanjut |
|---|---|---|
| `php: command not found` | PHP belum terpasang atau PATH salah | Instal PHP CLI dan ekstensi Laravel |
| `composer: command not found` | Composer belum terpasang | Pasang Composer 2, cek PATH |
| `could not find driver` | `pdo_pgsql` tidak aktif | `php -m`, instal `php-pgsql` untuk PHP CLI aktif |
| `Connection refused` PostgreSQL | Container mati atau port salah | `docker compose ... ps`, `.env DB_PORT=5433` |
| `Class Redis not found` | phpredis tidak aktif | Aktifkan `php-redis` atau pakai Predis |
| Dashboard putih | Vite/React gagal build | `npm run build`, browser console, `storage/logs` |
| Login gagal | Admin belum dibuat atau password salah | Jalankan `newsroom:create-admin`, lihat error validasi |
| Queue tidak bergerak | Worker tidak aktif/queue salah | Pastikan `rss-fetch,agent-discovery`, cek `queue:failed` |
| Tidak ada kandidat | Sumber RSS kosong, invalid atau diblokir | Uji feed URL dan log fetch, pilih feed lain |
| Kandidat ada, workflow kosong | Job evaluation gagal/belum diproses | Periksa queue dan `storage/logs/laravel.log` |
| Semua `needs_review` | Normal dalam mock/no independent evidence | Jangan turunkan policy untuk sekadar memaksa `selected` |
| `401` internal API | Header/key tidak cocok | Sinkronkan `NEWSROOM_INTERNAL_KEY` MCP–Laravel |
| `429`/timeout provider | Limit API atau layanan down | Rate limit, backoff, kurangi concurrency, cek biaya |
| Hermes tak bisa akses 9Router | Salah base URL antar-container | Gunakan service DNS Docker, bukan `127.0.0.1` lintas-container |

---

## L. CHECKLIST KEAMANAN SEBELUM SERVER PUBLIK

**Starter ini ditujukan untuk development lokal. Jangan langsung deploy publik.** Sebelum produksi wajib:

- [ ] `APP_ENV=production`, `APP_DEBUG=false`, URL/TLS yang benar.
- [ ] Password database/Redis/internal key diganti dan secrets tidak disimpan di Git.
- [ ] Dashboard memakai RBAC admin (starter hanya mensyaratkan user login).
- [ ] Middleware API internal dibatasi jaringan privat dan kredensial per-service.
- [ ] Rate limit, egress firewall, anti-SSRF DNS rebinding, redirect policy, dan host allowlist ditinjau.
- [ ] Kredensial platform sosial media disimpan terenkripsi; approval wajib.
- [ ] Jadwal Laravel diset dengan cron supervisor yang benar; worker menggunakan Supervisor/systemd, bukan terminal manual.
- [ ] Backups PostgreSQL, retention policy, audit logs, dan alerts tersedia.
- [ ] Kontrak MCP/tool permissions dan prompt-injection protections diuji.
- [ ] Ada pengujian end-to-end di staging dengan provider AI sesungguhnya.
- [ ] Hak cipta gambar RSS dan sumber berita diverifikasi sebelum digunakan untuk posting.

---

## M. FORMAT LAPORAN YANG WAJIB DIKIRIM AGENT

Buat `INSTALL_REPORT.md` seperti struktur ini:

```markdown
# AI Newsroom Installation Report

## Environment
- OS / WSL:
- PHP / Composer / Laravel:
- Node / npm / Python:
- Docker / Compose:

## Installed Components
- [ ] Laravel skeleton + overlay
- [ ] PostgreSQL
- [ ] Redis
- [ ] Migrations
- [ ] 13 agent definitions
- [ ] Admin account (email only, no password)
- [ ] React/Vite dashboard
- [ ] RSS scanning
- [ ] Mock discovery workflow
- [ ] MCP (optional)
- [ ] 9Router (optional)
- [ ] Hermes (optional)

## Validation
- `php artisan migrate:status`:
- `php artisan test --filter=NewsroomWorkflowTest`:
- `php artisan test --filter=NewsroomDashboardTest`:
- Number of RSS sources:
- Number of candidates/workflows:
- Dashboard URL:

## Problems / Pending Tasks
- Issue, diagnosis, attempted fix, status

## Security Notes
- No secrets committed or shared
- Local-only network exposure confirmed

## Suggested Next Action
- One concrete next task
```

---

## N. RUJUKAN FILE DALAM PAKET

- `ai-newsroom-m1-m2/README.md` — instruksi asli paket.
- `ai-newsroom-m1-m2/backend/.env.newsroom.example` — daftar konfigurasi spesifik aplikasi.
- `ai-newsroom-m1-m2/infra/docker-compose.yml` — PostgreSQL/Redis.
- `ai-newsroom-m1-m2/backend/bootstrap/app.php` — routing dan Artisan command registration.
- `ai-newsroom-m1-m2/backend/routes/web.php` — route dashboard.
- `ai-newsroom-m1-m2/backend/routes/api.php` — internal API.
- `ai-newsroom-m1-m2/backend/config/newsroom.php` — AI mode/model aliases.
- `ai-newsroom-m1-m2/backend/app/Services/Newsroom/DiscoveryPipeline.php` — end-to-end discovery.
- `ai-newsroom-m1-m2/backend/app/Services/Newsroom/ModelRouter.php` — integrasi Hermes/9Router.
- `ai-newsroom-m1-m2/mcp-server/server.py` — MCP stdio internal.

**Prioritas agent pelaksana:** selesaikan A–H, buktikan M1–M2 mock berjalan, baru pertimbangkan I–J. **Tidak perlu memasang Hermes atau 9Router untuk membuktikan aplikasi web, Redis queue, dan pemrosesan mock sudah bekerja.**
