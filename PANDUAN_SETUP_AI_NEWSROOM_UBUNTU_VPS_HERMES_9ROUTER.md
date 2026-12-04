# PANDUAN INSTALASI & DEPLOYMENT AI NEWSROOM — UBUNTU VPS

**Versi dokumen:** 2.0 — 4 Desember 2026  
**Target:** Ubuntu VPS (tanpa Docker) yang **sudah menjalankan Hermes Agent dan 9Router**.  
**Pelaksana:** OpenCode / AI coding agent dengan akses terminal VPS.  
**Basis source:** `ai-newsroom-m1-m2-control-center.zip` (overlay Laravel 12 + React).  
**Status:** Panduan instalasi dan adaptasi; **bukan** pernyataan bahwa instalasi pada VPS sudah diuji/berhasil.

> **PENTING:** Jangan menginstal ulang, memindahkan, me-restart, atau mengubah konfigurasi Hermes dan 9Router yang ada tanpa persetujuan. **Jangan menggunakan Docker atau WSL.** Utamakan audit read-only, backup, dan operasi yang tidak mengganggu aplikasi lain di VPS. Semua nilai path, port, nama user, domain, model, dan service harus diperiksa dan diganti berdasarkan temuan nyata.

## A. Gambaran target

```text
Internet (HTTPS)
       |
       v
 Nginx :443
       |
       +--> Laravel 12 / PHP-FPM --> PostgreSQL (localhost)
       |           |              --> Database queues + cache
       |           |              --> Nginx-served React/Vite build
       |           |
       |           +--> Hermes API (localhost, existing)
       |           +--> 9Router API (localhost, existing)
       |
       +--> /api/internal/newsroom/*  (BLOCK public; localhost-only + X-Internal-Key)

 systemd/Supervisor --> Laravel queue workers
 cron             --> php artisan schedule:run every minute
 Hermes Agent     --> optional stdio News MCP Server, only after review
```

**Perubahan dari panduan Windows 11:** Seluruh aplikasi Laravel, React build, PostgreSQL, worker, dan scheduler sekarang berada di **VPS Ubuntu yang sama** dengan Hermes/9Router. **Tidak memerlukan SSH tunnel Windows → VPS** untuk komunikasi antarservice lokal. SSH hanya diperlukan untuk akses administrator ke server. Host API lokal dapat memakai `127.0.0.1` bila memang proses terikat pada interface loopback; jangan menebak port.

### Apa yang benar-benar ada dalam ZIP

- Overlay backend Laravel M1–M2: models, migration, RSS fetch, workflow, evaluator, AI adapter, dan command.
- Dashboard React registry 13 agent, RSS sources, news candidates, workflow log; dashboard login Laravel.
- MCP server Python opsional (`mcp-server/server.py`) dengan **empat** tool internal via stdio.
- Mode `mock`, `router`, dan `hermes`. Dalam mode `hermes`, **Scout** memanggil Hermes dan **Trend/FactCheck/Evaluator** tetap memanggil 9Router.
- **Belum** ada pipeline 13 agent aktif, editor Brain Studio, Laya, Humanizer ID yang terintegrasi, Visual Studio carousel, atau publikasi Meta siap-pakai. Dokumen rancangan fitur tersebut terpisah.
- ZIP adalah **overlay**, bukan full Laravel project. Jangan menjalankan isi `infra/docker-compose.yml`; file tersebut diabaikan.

## B. Aturan OpenCode dan persetujuan

1. Periksa server dan source sebelum perubahan; jangan mengasumsikan OS/versi, port, path, service, atau nama database.
2. Pastikan sumber berasal dari file ZIP yang diberikan pengguna. Jika hanya ada dokumen, minta lokasi ZIP yang tersedia di server; jangan mengunduh arsip dari URL yang tidak diberikan.
3. Selalu **backup** bila menambahkan file ke project lama; untuk instalasi awal, buat folder aplikasi baru dan database baru.
4. Jangan menampilkan kredensial. Jangan commit `.env`. Hindari menaruh API key pada argumen command yang bisa masuk shell history/process list.
5. Jangan membuka port internal (5432, 8642, 20128, MCP) ke internet. Jangan mengubah firewall global yang memengaruhi aplikasi lain tanpa izin.
6. Mulai dengan `NEWSROOM_AI_MODE=mock`, uji end-to-end, lalu beralih ke Hermes/9Router setelah health, auth, dan model terverifikasi. Live AI mungkin menimbulkan biaya.
7. Untuk instruksi yang memerlukan `sudo apt install`, Nginx config, database, cron, dan supervisor: minta/konfirmasikan izin perubahan pada VPS sebelum dieksekusi.
8. Buat `INSTALL_REPORT_UBUNTU.md` yang memuat langkah dilakukan, status nyata, path, URL publik, pemeriksaan, dan masalah tersisa **tanpa secret**.
9. Jangan mengklaim sistem siap produksi tanpa validasi HTTPS, keamanan endpoint internal, cron/worker, backup, dan akses admin.

## C. Audit awal VPS (read-only)

```bash
cat /etc/os-release
uname -a
whoami
id
pwd
free -h
df -h
php -v || true
composer --version || true
node -v || true
npm -v || true
psql --version || true
nginx -v 2>&1 || true
sudo ss -ltnp | grep -E ':(80|443|5432|8642|20128)\b' || true
systemctl list-units --type=service --state=running | grep -Ei 'hermes|9router|nginx|postgres|supervisor|php' || true
```

### C1. Temukan API Hermes yang **sudah terpasang**

```bash
command -v hermes || true
hermes --help | head -40 || true
# Hanya nama setting, JANGAN print nilai API key:
for f in "$HOME/.hermes/.env" "$HOME/.hermes/config.yaml"; do
  [ ! -f "$f" ] || echo "Config found: $f"
done
if [ -f "$HOME/.hermes/.env" ]; then
  grep -E '^API_SERVER_(ENABLED|HOST|PORT)=' "$HOME/.hermes/.env" || true
fi
sudo ss -ltnp | grep -E ':8642\b' || true
curl --silent --show-error --max-time 5 -i http://127.0.0.1:8642/health || true
```

Periksa konfigurasi `gateway.api_server` pada YAML secara hati-hati; jangan mencetak keseluruhan file bila berisi secret. Contoh port Hermes **8642** hanya default, bukan kepastian. Jika akses `curl` mengembalikan 401/403, itu dapat berarti layanan aktif dengan autentikasi; verifikasi sesuai dokumentasi versi terpasang. Jangan mengaktifkan API server/menjalankan `hermes gateway` baru jika berisiko menimpa proses yang sudah aktif. Untuk API resmi Hermes, base URL kompatibel OpenAI biasanya berakhiran `/v1`.

### C2. Temukan API 9Router yang **sudah terpasang**

```bash
sudo ss -ltnp | grep -E ':20128\b' || true
curl --silent --show-error --max-time 5 -i http://127.0.0.1:20128/v1/models || true
# 401/403 bukan berarti port mati; uji dengan credential secara aman jika tersedia.
```

Jika port berbeda, identifikasi proses/service dari `ss` dan konfigurasi 9Router yang ditemukan. Hindari menampilkan env/proses lengkap bila berpotensi memuat API key. **Jangan** mengasumsikan ID model; periksa `/v1/models` dengan token dari secret store yang sudah ada.

### C3. Definisikan parameter deploy

Catat dahulu, tanpa rahasia, pada laporan:

```text
APP_ROOT=/var/www/ai-newsroom
APP_USER=newsroom             # contoh, sesuaikan
DOMAIN=newsroom.example.com   # domain nyata (wajib untuk HTTPS publik)
PHP_VERSION=8.x               # gunakan versi yang kompatibel
HERMES_URL_INTERNAL=http://127.0.0.1:<actual>/v1
NINEROUTER_URL_INTERNAL=http://127.0.0.1:<actual>/v1
```

## D. Paket sistem Ubuntu — hanya jika belum terpasang

Gunakan paket Ubuntu resmi dan versi yang cocok dengan Laravel 12/Vite. Contoh untuk OS dengan repo PHP modern yang memadai:

```bash
sudo apt update
sudo apt install -y \
  nginx postgresql postgresql-contrib \
  php-cli php-fpm php-pgsql php-mbstring php-xml php-curl \
  php-zip php-bcmath php-intl php-gd unzip git curl ca-certificates \
  supervisor
php -v
php -m | grep -Ei 'pdo_pgsql|pgsql|mbstring|xml|curl|zip|openssl'
```

**Stop** jika PHP terpasang tidak memenuhi persyaratan Laravel/project. Gunakan repositori dan prosedur yang cocok dengan versi Ubuntu; jangan menambah PPA acak atau mengganti PHP default server bersama tanpa pemeriksaan dependensi aplikasi lainnya.

**Composer:** jika belum tersedia, instal dari <https://getcomposer.org/download/> menggunakan prosedur resmi dan verifikasi signature installer. Jangan menjalankan `curl | sh` tanpa verifikasi.  
**Node.js:** jika belum tersedia, instal versi LTS yang kompatibel dengan `vite` menggunakan sumber resmi/installer tepercaya, lalu cek `node -v && npm -v`. Jangan otomatis menaikkan Node global jika dipakai project lain.  
**Python:** tidak dibutuhkan untuk Laravel, RSS, 9Router client, dan React. **Hanya opsional** bila hendak menjalankan MCP server Python dari ZIP, Laya, atau tooling Humanizer berbasis Python; cek Python/venv di VPS terlebih dahulu.

## E. Instal PostgreSQL lokal

Jangan memakai database produksi aplikasi lain. Buat role dan database yang terpisah. Jalankan setelah persetujuan:

```bash
sudo systemctl status postgresql --no-pager
sudo -u postgres psql
```

Di prompt `psql`:

```sql
CREATE ROLE newsroom LOGIN PASSWORD 'GANTI_PASSWORD_RAHASIA_KUAT';
CREATE DATABASE newsroom OWNER newsroom;
\q
```

**Perhatian:** memasukkan password literal dalam riwayat/terminal bisa tercatat; buat password secara aman dan jaga terminal/log. Alternatifnya jalankan `\password newsroom` setelah membuat role tanpa password literal. Jangan mencantumkannya di laporan. Pastikan PostgreSQL hanya listen lokal bila tidak diperlukan jaringan eksternal. Cek port dan koneksi:

```bash
sudo ss -ltnp | grep -E ':5432\b' || true
psql -h 127.0.0.1 -U newsroom -d newsroom -W -c 'SELECT current_database(), current_user;'
```

Perintah `-W` meminta password secara interaktif. Jangan menaruh password asli dalam perintah atau shell history.

Untuk deployment awal pilih `QUEUE_CONNECTION=database`, `CACHE_STORE=database`, `SESSION_DRIVER=database`. Redis opsional bila dibutuhkan kelak; **Laravel Horizon memerlukan Redis** dan tidak dipakai pada konfigurasi awal ini.

## F. Pasang overlay Laravel 12 tanpa Docker

Contoh lokasi staging. Ganti arsip dengan path yang benar dari user:

```bash
mkdir -p "$HOME/ai-newsroom-stage"
cd "$HOME/ai-newsroom-stage"
unzip -l /path/to/ai-newsroom-m1-m2-control-center.zip | head -100
unzip -q /path/to/ai-newsroom-m1-m2-control-center.zip -d source
# Periksa file overlay:
ls source/ai-newsroom-m1-m2/backend/routes/web.php
ls source/ai-newsroom-m1-m2/backend/database/migrations
```

Buat project baru di folder yang disetujui (jangan timpa folder lama):

```bash
composer create-project laravel/laravel backend-app '^12.0'
cp -a source/ai-newsroom-m1-m2/backend/. backend-app/
cd backend-app
# Jangan salin file env dari overlay secara mentah:
cp .env.example .env
php artisan key:generate
php artisan --version
```

**Deployment path:** setelah proses build dan tes, pindahkan project ke `$APP_ROOT` melalui `rsync`/release symlink sesuai strategi server. Jangan menyalin langsung ke `/var/www` sebagai root tanpa kontrol kepemilikan. Pilihan sederhana untuk VPS baru: deploy ke `/var/www/ai-newsroom` dan set owner user deploy, group `www-data`. Hindari `chmod -R 777`; folder `storage` dan `bootstrap/cache` perlu writable oleh proses PHP-FPM/worker.

Perhatikan file overlay `routes/web.php`, `routes/api.php`, `bootstrap/app.php`, `vite.config.js`; file ini **menimpa** bawaan skeleton Laravel baru. Jika proyek sebelumnya sudah ada, lakukan merge selektif, bukan `cp -a` tanpa audit.

## G. Konfigurasi `.env` pada VPS

Buat `.env` hasil gabungan skeleton Laravel dan konfigurasi di bawah ini. Gunakan secret sungguhan dari sumber aman, jangan menyimpan di Git atau membagikan isinya.

```dotenv
APP_NAME="AI Newsroom"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://newsroom.example.com

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=newsroom
DB_USERNAME=newsroom
DB_PASSWORD=<DATABASE_PASSWORD_SECRET>

QUEUE_CONNECTION=database
CACHE_STORE=database
SESSION_DRIVER=database

NEWSROOM_AI_MODE=mock
NEWSROOM_INTERNAL_KEY=<RANDOM_SECRET_MIN_32_CHARS>
NEWSROOM_FETCH_MAX_BYTES=1048576
NEWSROOM_FETCH_TIMEOUT=12

HERMES_BASE_URL=http://127.0.0.1:<ACTUAL_HERMES_PORT>/v1
HERMES_API_KEY=<EXISTING_HERMES_API_KEY>
HERMES_MODEL=hermes-agent

NINEROUTER_BASE_URL=http://127.0.0.1:<ACTUAL_9ROUTER_PORT>/v1
NINEROUTER_API_KEY=<EXISTING_9ROUTER_API_KEY>
NINEROUTER_MODEL=<MODEL_ID_VERIFIED_FROM_9ROUTER>
NINEROUTER_MODEL_FAST=<OPTIONAL_VALID_ID>
NINEROUTER_MODEL_BALANCED=<OPTIONAL_VALID_ID>
NINEROUTER_MODEL_REASONING=<OPTIONAL_VALID_ID>
NINEROUTER_MODEL_VISION=<OPTIONAL_VALID_ID>
NINEROUTER_MODEL_ANALYTICS=<OPTIONAL_VALID_ID>

BRAVE_SEARCH_API_KEY=
```

`<...>` **adalah placeholder, bukan nilai valid**. Jangan biarkan placeholder tersimpan pada mode live; hapus alias model opsional yang belum tersedia agar resolver fallback ke `NINEROUTER_MODEL`. Host/port 127.0.0.1 hanya berlaku jika layanan di VPS yang sama benar-benar mendengarkan pada interface itu. `HERMES_MODEL` bisa berbeda per profil; cek `/v1/models`. Key API aplikasi Laravel tidak otomatis mengatur Hermes → 9Router; konfigurasi koneksi model Hermes yang sudah ada harus diperiksa secara read-only.

```bash
php artisan config:clear
php artisan migrate --force
php artisan newsroom:seed-agents
php artisan newsroom:seed-demo        # OPSIONAL; feed contoh, bukan untuk produksi
php artisan newsroom:create-admin admin@example.com
php artisan route:list --path=newsroom
php artisan test --filter=NewsroomWorkflowTest
php artisan test --filter=NewsroomDashboardTest
```

Jika migration Laravel default belum menyediakan tabel `jobs`, `cache`, dan `sessions`, audit migrasi; gunakan `php artisan make:queue-table`, `php artisan make:cache-table`, dan `php artisan make:session-table` **hanya jika belum ada**, lalu `php artisan migrate --force`. Jangan menambahkan tabel duplikat.

## H. React build untuk production

```bash
cd /path/to/backend-app
npm install
npm install react react-dom
npm install -D @vitejs/plugin-react
npm run build
ls -l public/build/manifest.json
```

Jangan menjalankan `npm run dev` sebagai layanan publik permanen. Production memakai asset dari `public/build`. Simpan `package-lock.json` dan gunakan `npm ci` pada deploy berikutnya bila lockfile sudah stabil. Jalankan `composer install --no-dev --prefer-dist --optimize-autoloader` saat deploy final setelah verifikasi dependensi dan test.

## I. Nginx + HTTPS

Pastikan ada domain nyata yang DNS-nya mengarah ke IP VPS. **Jangan menerbitkan layanan ini ke internet sebelum membatasi endpoint internal dan akses admin.** Gunakan template Nginx di bawah ini setelah mengganti domain, path root, dan PHP-FPM socket yang benar (`ls /run/php/php*-fpm.sock`).

```nginx
server {
    listen 80;
    server_name newsroom.example.com;
    root /var/www/ai-newsroom/public;
    index index.php;
    charset utf-8;

    # Blok seluruh endpoint internal dari virtual host publik.
    # Jika MCP diaktifkan, sediakan virtual host LOOPBACK terpisah.
    location ^~ /api/internal/newsroom/ {
        return 403;
    }

    location / { try_files $uri $uri/ /index.php?$query_string; }
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.X-fpm.sock;
    }
    location ~ /\. { deny all; }
}
```

**Penting:** contoh Nginx ini secara sengaja memblokir **semua** permintaan ke internal API melalui virtual host publik, termasuk dari localhost. Jika integrasi MCP diaktifkan, buat *server block* kedua yang hanya `listen 127.0.0.1:<INTERNAL_PORT>` dan meneruskan ke `public/index.php` dengan konfigurasi PHP-FPM yang benar, serta tetap mensyaratkan `X-Internal-Key`. Set `NEWSROOM_API_URL=http://127.0.0.1:<INTERNAL_PORT>/api/internal/newsroom` untuk MCP. Uji bahwa virtual host publik selalu 403, tetapi virtual host lokal dengan secret valid berhasil. Jangan memakai `php artisan serve` sebagai backend internal permanen di produksi.

Setelah konfigurasi valid:

```bash
sudo nginx -t
# Lakukan reload hanya setelah persetujuan karena bisa memengaruhi vhost lain.
sudo systemctl reload nginx
```

Aktifkan TLS dengan Certbot/plugin Nginx yang sesuai distro setelah DNS aktif, lalu cek `https://newsroom.example.com/up`. Arahkan HTTP ke HTTPS, set `SESSION_SECURE_COOKIE=true`, pastikan `.env` tidak dapat diunduh, dan audit Laravel trusted proxy/header jika ada reverse proxy.

## J. Queue worker dan Scheduler Ubuntu

Untuk database queue, gunakan Supervisor atau systemd. Contoh Supervisor **setelah** app path benar:

```ini
; /etc/supervisor/conf.d/ai-newsroom-worker.conf
[program:ai-newsroom-worker]
process_name=%(program_name)s_%(process_num)02d
command=/usr/bin/php /var/www/ai-newsroom/artisan queue:work database --queue=rss-fetch,agent-discovery --sleep=3 --tries=3 --timeout=150 --max-time=3600
numprocs=2
directory=/var/www/ai-newsroom
user=newsroom
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
redirect_stderr=true
stdout_logfile=/var/log/ai-newsroom-worker.log
stopwaitsecs=180
```

Catatan: PATH PHP mungkin berbeda. Pastikan `queue` connection name dan `--queue` sesuai job aktual. **Penting:** `retry_after` koneksi queue harus **lebih tinggi** daripada worker `--timeout` untuk menghindari job ganda; sesuaikan dengan `config/queue.php` dan latency Hermes (contoh 210–240 detik). Saat deploy gunakan `php artisan queue:restart` agar worker memuat kode baru secara aman, bukan membunuh proses sembarangan.

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl status ai-newsroom-worker:*
```

Scheduler: satu entri cron per menit untuk menjalankan Laravel Scheduler (yang di overlay menjadwalkan `newsroom:scan` setiap lima menit):

```cron
* * * * * cd /var/www/ai-newsroom && /usr/bin/php artisan schedule:run >> /dev/null 2>&1
```

Pasang cron pada user deploy yang dapat membaca `.env` dan menulis log/cache, bukan root. Jika ada scheduler lain untuk Laravel ini, hindari duplikasi. Cek `php artisan schedule:list` sebelum memasang cron.

## K. Pengujian bertahap — wajib sebelum live

### K1. Layanan dasar

```bash
cd /var/www/ai-newsroom
php artisan --version
php artisan migrate:status
php artisan route:list --path=newsroom
php artisan schedule:list
php artisan test --filter=NewsroomWorkflowTest
php artisan test --filter=NewsroomDashboardTest
```

Verifikasi `/up`, `/newsroom/login`, login admin, registry 13 role (bukan berarti semua sudah berfungsi), serta halaman RSS/candidates/workflows. Dashboard memerlukan build asset. Periksa error `storage/logs/laravel.log` dengan meredaksi secrets.

### K2. Mock RSS/discovery

Pastikan ada sumber RSS valid HTTPS di dashboard; feed contoh NASA bisa berubah/tidak tersedia dan bukan bukti keberhasilan jika gagal. Dalam `.env`: `NEWSROOM_AI_MODE=mock`, lalu `php artisan config:clear` (atau `php artisan config:cache` dalam deployment terkendali).

```bash
php artisan newsroom:scan --now
php artisan queue:work database --queue=rss-fetch,agent-discovery --stop-when-empty --tries=3
php artisan queue:failed
```

Periksa kandidat, artefak agent, dan workflow di dashboard. Catat nilai aktual; mode mock bisa memberikan `needs_review`, bukan `selected`, karena tanpa bukti verifikasi eksternal.

### K3. Verifikasi koneksi AI internal (tanpa menampilkan token)

```bash
curl --silent --show-error --max-time 5 -i http://127.0.0.1:<ACTUAL_HERMES_PORT>/health
curl --silent --show-error --max-time 5 -i http://127.0.0.1:<ACTUAL_9ROUTER_PORT>/v1/models
```

Untuk endpoint yang butuh auth, lakukan tes dengan secret yang dibaca secara aman dari environment/secret store, tanpa menuliskannya pada shell history dan tanpa memuat seluruh respons sensitif ke laporan. Pastikan model dari 9Router tersedia dan Hermes benar-benar dapat menjalankan permintaan sederhana. Verifikasi penggunaan token/biaya sebelum request live. **Jangan berasumsi `/health` Hermes sama dengan base `/v1`**: health lazimnya root `/health`.

### K4. Mode Router

Set `NEWSROOM_AI_MODE=router` dan nilai 9Router valid, reload konfigurasi/worker dengan aman, lalu proses **satu** kandidat baru yang dipilih. Evaluasi keluaran, struktur JSON, error, rate limits, dan biaya. Scout pada mode `router` adalah deterministik (lihat `DiscoveryPipeline.php`). Jika web search API tidak dikonfigurasi atau bukti belum cukup, hasil dapat tetap `needs_review`.

### K5. Mode Hermes

Set `NEWSROOM_AI_MODE=hermes` jika Hermes API key, model alias, dan koneksi runtime tersedia; jalankan **satu** kandidat baru. Pastikan log menunjukkan News Scout via Hermes dan tiga role analisis lain via 9Router. `HERMES_API_KEY` yang benar harus sesuai aturan autentikasi API Server Hermes terpasang. Jangan ubah konfigurasi model Hermes → 9Router tanpa persetujuan.

### K6. MCP opsional

Paket menyediakan MCP Python stdio: tools `list_rss_sources`, `get_candidates`, `get_candidate`, `submit_evaluation_request`. MCP memanggil endpoint Laravel internal memakai `NEWSROOM_API_URL` dan `NEWSROOM_INTERNAL_KEY`. **Jangan membuka MCP via internet**, dan jangan me-register ke Hermes sebelum endpoint internal localhost benar dan tool telah ditinjau. Jika dipilih: gunakan Python venv di VPS, `pip install -r mcp-server/requirements.txt`, dan registrasikan berdasarkan perintah `hermes mcp --help` versi yang terpasang. Python hanya dibutuhkan untuk jalur ini, bukan aplikasi Laravel inti.

## L. Keamanan & kesiapan operasi 24 jam

- `APP_DEBUG=false`, TLS/HTTPS, admin password kuat, single-admin policy; **MVP belum memaksa RBAC selain session auth** untuk dashboard.
- Batasi `/api/internal/newsroom/*` terhadap akses internet; perlukan header `X-Internal-Key` dan firewall/ACL internal.
- Laravel dan Hermes/9Router di localhost saja; hindari menampilkan dashboard internal 9Router/Hermes publik.
- `storage`, `bootstrap/cache` permission minimal; `.env` 0600/0640 tergantung PHP-FPM, tidak di web root.
- Cron dan queue worker disupervisi; test setelah reboot; ada log rotation dan pemantauan disk/memori/DB.
- Backup PostgreSQL dan media, serta prosedur restore yang diuji; jangan simpan backup bersama source publik.
- SSRF pada RSS fetcher: pembatasan URL aplikasi saja belum cukup; terapkan perlindungan DNS/egress di tingkat jaringan.
- Jangan mempublikasikan konten sosial secara otomatis berdasarkan skor mock atau artikel tanpa verifikasi cukup.
- Meta OAuth/publishing dan Agent Brain Studio adalah **blueprint terpisah**, belum diimplementasikan pada ZIP ini.
- Uji deployment staging lebih dahulu bila VPS menampung layanan lain.

## M. Troubleshooting cepat

| Gejala | Cek / tindakan aman |
|---|---|
| HTTP 502 | `systemctl status php*-fpm`, socket Nginx, permission path |
| HTTP 500 | Laravel log, `.env`, DB, migration, `storage` permission |
| Dashboard tanpa style | `npm run build`, `public/build/manifest.json`, root Nginx |
| Job menumpuk | queue worker Supervisor, `QUEUE_CONNECTION=database`, failed jobs |
| Scheduler tidak jalan | `schedule:list`, cron user, `php` path, lock cache |
| Hermes 401/403 | API server key, model alias, akses auth; jangan menghapus auth |
| 9Router 401/404 | base `/v1`, model ID, key, upstream availability |
| RSS tidak ada kandidat | sumber/feed valid, `newsroom:scan`, queue, HTTP timeout, filter |
| Workflow `needs_review` | Bisa normal: bukti riset belum cukup, bukan error otomatis |
| Internal API bisa diakses publik | **BLOCK deployment publik**, perbaiki Nginx/firewall terlebih dahulu |

## N. Laporan akhir untuk OpenCode

Buat `/var/www/ai-newsroom/INSTALL_REPORT_UBUNTU.md` (atau lokasi pelaporan yang disetujui) berisi:

1. Versi OS, PHP, Composer, Node, PostgreSQL, Laravel (tanpa secret).
2. Lokasi project, pemilik file, domain/URL final, status HTTPS.
3. Status Hermes dan 9Router yang sudah ada (**tidak diubah/diinstal ulang**); base URL loopback dan hasil HTTP check tanpa key.
4. Mode yang diuji: `mock`, `router`, `hermes`; tanggal/jam dan hasil masing-masing.
5. Migrasi, login dashboard, 13 role registry, RSS, queue, scheduler, Nginx, Supervisor.
6. Hasil tes Laravel; event/artefak workflow yang benar-benar muncul.
7. Proteksi endpoint internal dari internet, status backup, pembatasan akses admin.
8. Error, perbaikan, rollback/backups, langkah yang belum selesai.
9. Daftar perubahan file atau service yang benar-benar dilakukan; jangan menulis “berhasil” untuk item yang belum diuji.

### Instruksi singkat untuk agent installer

> Audit VPS Ubuntu dan paket ZIP sebelum membuat perubahan. Hermes Agent dan 9Router **sudah terpasang** dan wajib dipertahankan. Instal overlay Laravel+React pada project Laravel 12 baru, PostgreSQL lokal, database queue, worker Supervisor, cron dan Nginx HTTPS tanpa Docker. Gunakan mock lebih dulu, pastikan dashboard/queue/RSS lulus, kemudian verifikasi koneksi localhost ke Hermes dan 9Router tanpa mengubah service. Batasi API internal, simpan kredensial aman, dan buat INSTALL_REPORT_UBUNTU.md. Untuk langkah berdampak pada server bersama, backup dan minta persetujuan.

## Referensi resmi (untuk konfirmasi saat instalasi)

- Laravel 12 Deployment: https://laravel.com/docs/12.x/deployment
- Laravel 12 Queues: https://laravel.com/docs/12.x/queues
- Laravel 12 Task Scheduling: https://laravel.com/docs/12.x/scheduling
- Hermes API Server: https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server
- 9Router OpenAI-Compatible Integration: https://github.com/decolua/9router/blob/master/gitbook/content/en/integration/other-tools.md

