# Petualangan IPS — SMP DARUL ULUM SUMBER KUNING

Website kuis IPS responsif untuk kelas 6–9. Pengelola: Guru IPS.

## Isi proyek
- `index.html` — halaman website.
- `style.css` — desain modern responsif.
- `questions.js` — bank soal 100 butir per kelas (400 total).
- `app.js` — logika permainan, skor, peringkat lokal, dan ekspor CSV.

## Menjalankan di komputer
1. Ekstrak ZIP.
2. Buka `index.html` menggunakan Chrome, Edge, atau Firefox.
3. Untuk pengujian lokal, seluruh fitur utama berjalan tanpa server. Google Fonts hanya digunakan jika internet tersedia.

## Publikasi gratis dengan GitHub Pages
1. Buat akun di https://github.com bila belum punya.
2. Buat repository baru, misalnya `petualangan-ips`.
3. Unggah keempat file proyek (`index.html`, `style.css`, `questions.js`, `app.js`) ke root repository.
4. Buka Settings → Pages.
5. Pada Build and deployment pilih Deploy from a branch, branch `main`, folder `/ (root)`, lalu Save.
6. Tunggu proses selesai. GitHub akan memberi alamat seperti `https://NAMA-AKUN.github.io/petualangan-ips/`.
7. Bagikan tautan itu kepada siswa.

## Catatan penting tentang penyimpanan dan peringkat
Versi ini menyimpan nama pemain, skor, dan peringkat menggunakan `localStorage` browser. Data hanya ada pada browser/perangkat yang dipakai; bukan database bersama. Peringkat seluruh siswa dari HP masing-masing memerlukan backend/database online dan autentikasi. Dashboard Guru dan ekspor CSV juga membaca data lokal pada perangkat yang sama.

## Mengubah soal
Edit `questions.js`. Format setiap soal:
`{"topic":"Geografi","q":"Pertanyaan?","o":["Pilihan A","Pilihan B","Pilihan C","Pilihan D"],"a":0,"e":"Penjelasan jawaban."}`
Nilai `a` adalah indeks jawaban benar: 0 untuk pilihan pertama, 1 kedua, 2 ketiga, 3 keempat.

## Catatan kurikulum
Bank soal ini merupakan draf latihan umum. Guru perlu memeriksa kesesuaian materi dengan ATP/KOSP, buku ajar, dan cakupan semester 1 yang benar-benar diajarkan di sekolah sebelum digunakan sebagai penilaian resmi.
