# C-TRACK — Dashboard Publik (GitHub + Netlify + PWA)

Versi standalone **Dashboard Publik C-TRACK (Monitoring & Timesheet Crane)** yang siap di-upload ke GitHub, di-deploy ke Netlify, dan **bisa diinstal ke HP (Android & iPhone)** sebagai aplikasi full-screen dengan logo C-TRACK.

## Isi Folder
- `index.html` — Halaman Dashboard Publik (terhubung live ke Apps Script via `fetch()`, dilengkapi PWA meta tags, Service Worker, dan tombol **Pasang**).
- `manifest.json` — Konfigurasi PWA (`standalone`, nama `C-TRACK`, warna tema navy `#0A1B3D`, dan ikon).
- `sw.js` — Service Worker ringan (mode *network-first*, tidak meng-cache data live Apps Script).
- `icons/` — Logo aplikasi C-TRACK (`icon-192.png`, `icon-512.png`, `icon-512-maskable.png`).
- `config.js` — Konfigurasi URL Web App Google Apps Script (`/exec`).
- `netlify.toml` — Konfigurasi publish directory & cache header untuk Netlify.

---

## Cara Deploy (3 Langkah)

### 1. Update & Deploy Ulang Google Apps Script
1. Pastikan file `Code_Public.gs` ada di proyek Apps Script Anda.
2. Update `Code_Admin.gs` memakai `Code_Admin_Terbaru.js` (sudah menambahkan handler `?api=publicDashboard` di `doGet(e)`).
3. **Deploy > Manage deployments > Edit > Version: New version > Deploy** (*Execute as: Me*, *Who has access: Anyone*).
4. Salin **Web app URL** (`/exec`).

### 2. Isi URL di `config.js`
Buka `config.js` dan masukkan URL `/exec` Anda.

### 3. Upload ke GitHub & Deploy ke Netlify
1. Upload seluruh isi folder `ctrack-dashboard-publik` (termasuk folder `icons/`, `manifest.json`, `sw.js`, `index.html`, `config.js`, `netlify.toml`) ke root repository GitHub.
2. Import ke Netlify (**Build command** kosong, **Publish directory** `.`).
3. Setelah live, buka dari HP:
   - **Android (Chrome):** Klik tombol **Pasang** di pojok kanan atas dashboard, atau menu (⋮) > **Instal aplikasi**.
   - **iPhone (Safari):** Ketuk **Share** > **Tambah ke Layar Utama**.
