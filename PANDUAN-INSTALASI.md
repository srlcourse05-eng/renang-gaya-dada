# Panduan Instalasi: Petualangan Renang Gaya Dada

## A. Backend (Google Apps Script)
1. Buat Google Spreadsheet baru, lalu buka **Ekstensi > Apps Script**.
2. Hapus isi `Code.gs`, tempel seluruh kode `Code.gs`, lalu simpan.
3. Pilih fungsi **setupDatabase**, klik **Run**, dan izinkan akses. Sheet `Soal` (16 soal) dan `Nilai` akan terbuat.
4. **Deploy > New deployment > Web app**. Execute as: **Me**. Who has access: **Anyone**.
5. Salin URL yang berakhiran `/exec`.

## B. Isi URL di game
Buka `index.html` dengan Notepad, cari `const GAS_API_URL = '';`, tempel URL di antara tanda kutip, lalu simpan.

## C. Upload ke GitHub Pages
1. Pasang Git (https://git-scm.com) dan buat akun GitHub.
2. Buat repository **Public** bernama `renang-gaya-dada`, tanpa README.
3. Ekstrak ZIP. Buka terminal **di folder hasil ekstrak** (`index.html` harus terlihat di situ), lalu jalankan satu per satu:

```
git init
git add .
git commit -m "Upload pertama"
git branch -M main
git remote add origin https://github.com/USERNAME/renang-gaya-dada.git
git push -u origin main
```
Ganti `USERNAME`. Jika diminta identitas, jalankan `git config --global user.name "Nama"` dan `git config --global user.email "email@anda.com"`, lalu ulangi commit. Jika diminta password, pakai **Personal Access Token** (GitHub > Settings > Developer settings, centang `repo`).

4. Di repository: **Settings > Pages > Deploy from a branch > main / (root) > Save**.
5. Tunggu 1–2 menit, lalu buka `https://USERNAME.github.io/renang-gaya-dada/`.

## Catatan
- Setelah mengubah file: `git add .`, `git commit -m "update"`, `git push`.
- Setelah mengubah `Code.gs`: **Deploy > Manage deployments > Edit > New version**.
- Soal bisa diedit di sheet `Soal` (Stage 1–4, kunci A–D, setiap stage minimal satu soal).
