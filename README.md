# Eccedentediast Hosting — Website Ecosystem

Website ekosistem **Eccedentediast Hosting** dalam satu file statis (`index.html`) yang ringan, responsif, dan siap langsung di-deploy ke **GitHub Pages**, **Cloudflare Pages**, atau **VPS (Nginx)**.

## Isi Repo

- `index.html` — halaman utama lengkap (Landing, Pricing, Infrastructure, Docs, Status, Dashboard, dwibahasa `EN`/`ID`, 4 mata uang, mode gelap ungu violet & mode terang, modal QRIS).
- `nginx.conf.example` — contoh konfigurasi Nginx jika ingin di-hosting langsung di VPS.
- `.gitignore` — file standar untuk mengabaikan file sampah editor/OS.

## Cara Upload ke GitHub (Drag & Drop)

1. Ekstrak file zip ini.
2. Buat repository baru di GitHub (misalnya `eccedentediast-web`, boleh *Public* atau *Private*).
3. Klik **Add file → Upload files**.
4. Seret semua isi folder (`index.html`, `README.md`, `nginx.conf.example`, `.gitignore`) ke halaman upload.
5. Klik **Commit changes**.

## Cara Edit Konten

Buka `index.html` menggunakan **VS Code** atau editor teks, lalu cari bagian `<script>` untuk mengubah:

- **Harga & paket server** (Free Tier, Bots & Apps, Game Servers)
- **Teks bahasa `EN` dan `ID`**
- **`STATUS_CONFIG`** — isi URL **Uptime Kuma** jika halaman status sudah aktif
- **`AUTH_CONFIG`** — aktifkan tombol SSO Discord / Google setelah backend terhubung

## Opsi Deploy

### A. Cloudflare Pages (Paling Ringan & Direkomendasikan)

1. Buka Cloudflare Dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
2. Pilih repository `eccedentediast-web`.
3. Biarkan **Build command** kosong dan **Output directory** ke `/`.
4. Klik **Save and Deploy**, lalu sambungkan custom domain `eccedentediast.biz.id` (biarkan subdomain `panel.` tetap seperti semula).

### B. Langsung di VPS (Nginx + HTTPS)

1. Upload/clone repo ke `/var/www/eccedentediast`:
   ```bash
   sudo mkdir -p /var/www/eccedentediast
   sudo git clone https://github.com/USERNAME/eccedentediast-web.git /var/www/eccedentediast
   ```
2. Salin konfigurasi Nginx:
   ```bash
   sudo cp /var/www/eccedentediast/nginx.conf.example /etc/nginx/sites-available/eccedentediast
   sudo ln -s /etc/nginx/sites-available/eccedentediast /etc/nginx/sites-enabled/
   sudo nginx -t && sudo systemctl reload nginx
   ```
3. Arahkan DNS **A record** `@` dan `www` ke IP VPS kamu (tanpa mengubah record `panel`).
4. Pasang SSL gratis:
   ```bash
   sudo certbot --nginx -d eccedentediast.biz.id -d www.eccedentediast.biz.id
   ```
5. Setiap kali ada perubahan di GitHub, cukup jalankan di VPS:
   ```bash
   cd /var/www/eccedentediast && sudo git pull
   ```

### C. Upload / Edit Cepat dari Termux

```bash
pkg install git unzip -y
mkdir -p ~/eccedentediast-web && cd ~/eccedentediast-web
unzip ~/storage/downloads/eccedentediast-web-github.zip -d .
git init
git add .
git commit -m "Initial launch Eccedentediast Hosting"
git branch -M main
git remote add origin https://github.com/USERNAME/eccedentediast-web.git
git push -u origin main
```

Setelah terhubung ke GitHub, setiap kali selesai edit cukup jalankan `git add . && git commit -m "update" && git push`.
