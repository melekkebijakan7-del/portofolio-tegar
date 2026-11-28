# Portofolio Tegar Fransciskus Silalahi, S.H.

Website statis (HTML + GSAP + Lenis, semua pustaka sudah ada di `assets/vendor`). Tanpa build, cocok untuk GitHub Pages.
Seluruh isi (teks, pengalaman, sertifikat, foto, diagram) dibaca dari `content.json`.

## 1. Deploy ke GitHub Pages
1. Buat repository GitHub baru, unggah SEMUA isi folder ini ke branch `main`.
2. Settings > Pages > Source: Deploy from a branch > `main` / `(root)`.
3. Settings > Pages > Custom domain: isi domain Anda (file `CNAME` harus sama persis dengan domain yang dibeli), lalu centang Enforce HTTPS setelah DNS aktif.
4. Di pengelola DNS domain `.my.id`: record A untuk `@` ke 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; record CNAME untuk `www` ke `<username-github>.github.io`. Cek alamat IP terbaru di dokumentasi GitHub Pages.

## 2. Memakai website editor (`/admin/`)
Buka `https://<domain-anda>/admin/`.
1. Buat token: GitHub > Settings > Developer settings > Fine-grained tokens > pilih hanya repository portofolio ini > Repository permissions > **Contents: Read and write**.
2. Di editor klik **Pengaturan GitHub**, isi username, nama repository, branch (`main`), dan token.
3. Edit teks, pengalaman, pendidikan, sertifikat, galeri, CV, kontak, dan angka diagram. Gunakan panah untuk mengubah urutan item, dan tab **Struktur halaman** untuk menyusun ulang atau menyembunyikan bagian.
4. Foto yang diunggah otomatis diperkecil lalu disimpan ke `assets/uploads/`.
5. Klik **Simpan ke GitHub**. Perubahan tayang sekitar 1 menit kemudian.

Catatan keamanan: halaman `/admin/` bisa dibuka siapa saja, tetapi tidak bisa mengubah apa pun tanpa token Anda. Token hanya tersimpan di browser Anda. Jangan bagikan token, dan cabut di GitHub bila perangkat hilang.

## Struktur
- `index.html`: halaman portofolio
- `content.json`: semua data yang tampil
- `admin/index.html`: editor
- `assets/`: `cv`, `sertifikat` (pratinjau), `dokumen` (file asli), `img`, `logo`, `vendor`, `uploads`
