# Sistem Informasi & Keuangan Pondok Nurul Ulum

Repositori ini disiapkan untuk memublikasikan halaman web **Pondok Nurul Ulum** ke **GitHub Pages** tanpa mengubah konsep dan alur aplikasi yang sudah dirancang sebelumnya (portal informasi/wali santri, pendaftaran & data santri, pencatatan transaksi/pemasukan, pengeluaran, pengaturan pondok, serta reset data).

## Struktur File di Repositori

- `index.html` — Halaman utama aplikasi web (portal informasi & wali santri, data/pendaftaran santri, transaksi pemasukan, pengeluaran, pengaturan, dan reset database) dengan lapisan kompatibilitas *backend* (`fetch` ke URL Google Apps Script Web App jika diisi, atau mode penyimpanan lokal/demo di browser bila belum menghubungkan URL Web App).
- `Code.gs` — Skrip Google Apps Script (`doGet` dan `doPost`) untuk menyambungkan `index.html` ke Google Spreadsheet sebagai basis data utama tanpa mengubah konsep fitur yang ada.
- `.github/workflows/deploy-pages.yml` — Workflow otomatis GitHub Actions untuk memublikasikan repositori ini ke GitHub Pages setiap ada *push* ke cabang `main`.
- `.gitignore` — Daftar berkas/folder yang diabaikan oleh Git.

## Cara Publikasi ke GitHub Pages

1. Buat repositori baru di **GitHub** (misalnya `pondok-nurul-ulum`) dan atur menjadi **Public**.
2. Unggah seluruh isi folder ini ke repositori tersebut (pastikan `index.html` berada di direktori utama/*root* repositori).
3. Di repositori GitHub, buka **Settings** > **Pages** > pada **Source**, pilih **GitHub Actions** (atau pilih **Deploy from a branch** > branch `main` > folder `/ (root)`).
4. Tunggu proses *build/deploy* selesai, lalu buka tautan `https://<username-anda>.github.io/<nama-repo>/`.

## Menghubungkan ke Google Apps Script (Opsional / Untuk Sinkronisasi Spreadsheet)

1. Buka [script.google.com](https://script.google.com), buat proyek baru, lalu salin isi `Code.gs` ke editor Apps Script dan hubungkan ke Google Spreadsheet Anda.
2. Klik **Deploy** > **New deployment** > pilih jenis **Web app**, atur **Execute as** ke **Me**, dan **Who has access** ke **Anyone** (atau sesuai kebutuhan pondok), lalu salin **Web app URL** (`https://script.google.com/macros/s/.../exec`).
3. Buka `index.html` dan isi konstanta `APPS_SCRIPT_WEB_APP_URL` dengan URL Web App tersebut agar seluruh aksi (`refreshData`, `registerSantri`, `updateSantri`, `saveTransaksi`, `savePengeluaran`, `updateSettings`, dan `resetDatabase`) tersimpan langsung ke Google Spreadsheet. Jika dibiarkan kosong, aplikasi tetap dapat dijalankan dan diuji secara lokal di browser menggunakan `localStorage` tanpa mengubah alur antarmuka.
