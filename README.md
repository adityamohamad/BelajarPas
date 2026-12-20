# BelajarPas

Kuis sederhana berbahasa Indonesia untuk mengenali kecenderungan gaya belajar Visual, Auditori, atau Kinestetik. Aplikasi dibuat sebagai situs statis dengan HTML, CSS, dan JavaScript tanpa dependensi atau proses build.

## Menjalankan secara lokal

Buka `index.html` langsung di browser, atau jalankan server lokal dari folder proyek:

```powershell
python -m http.server 8000
```

Kemudian kunjungi `http://localhost:8000`.

## Mengunggah ke GitHub

Buat repository baru di GitHub, lalu jalankan perintah berikut dari folder proyek. Ganti URL repository dengan URL milikmu:

```powershell
git init
git add .
git commit -m "Initial BelajarPas app"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPOSITORY.git
git push -u origin main
```

## Deploy ke Vercel

1. Masuk ke [Vercel](https://vercel.com/) dan pilih **Add New → Project**.
2. Hubungkan akun GitHub jika diminta.
3. Pilih repository BelajarPas yang sudah diunggah.
4. Biarkan pengaturan build menggunakan deteksi otomatis. Aplikasi ini tidak memerlukan build command atau framework preset.
5. Pilih **Deploy**. Berkas `index.html` berada di root proyek, sehingga Vercel dapat menyajikannya sebagai situs statis.

Setelah repository terhubung, push baru ke branch utama akan memicu deployment production otomatis; branch lain dapat memperoleh preview deployment.

## Catatan privasi

Form nama dan email hanya digunakan di browser untuk menampilkan hasil kuis. Data tidak dikirim ke server atau disimpan oleh aplikasi.
