Folder project aplikasi ini menggunakan struktur yang sederhana, dengan rincian sebagai berikut:
- File [`server.js`](https://github.com/rikyperdana/simrs/blob/master/server.js), yang mengandung instruksi bagi server
- Folder `development` yang mengandung seluruh kode javascript sisi client
- Folder `production` yang mengandung hasil bundle seluruh javascript sisi client
- File `.env` yang mengandung kredensial khusus yang hanya dapat diakses oleh sisi server
- File `package.json` yang mengandung daftar dependensi yang dibutuhkan oleh sisi server

Folder `development` terdiri dari beberapa file sebagai berikut:
- [`app.js`](https://github.com/rikyperdana/simrs/blob/master/development/app.js),
seluruh kode yang berkaitan dengan halaman login, dashboard, dan fungsi sinkronisasi client ke server
- [`autoForm.js`](https://github.com/rikyperdana/simrs/blob/master/development/autoForm.js),
home-made library untuk membantu membuat form
- [`cashier.js`](https://github.com/rikyperdana/simrs/blob/master/development/cashier.js),
seluruh kode yang berkaitan dengan pembayaran di kasir (rawat jalan, igd, rawat inap)
- [`doms.js`](https://github.com/rikyperdana/simrs/blob/master/development/doms.js),
kumpulan fungsi pembuat vDom yang dapat digunakan lintas file
- [`functions.js`](https://github.com/rikyperdana/simrs/blob/master/development/functions.js),
kumpulan variabel dan fungsi yang rutin digunakan pada seluruh file yang lain
- `gizi.js`, masih alpha
- [`icd.js`](https://github.com/rikyperdana/simrs/blob/master/development/icd.js),
halaman yang berfungsi untuk petugas rekam medis melakukan kodifikasi pada diagnosa dan tindakan dokter
- [`igd.js`](https://github.com/rikyperdana/simrs/blob/master/development/igd.js),
seluruh kode yang berkaitan dengan menu IGD
- `index.html`, adalah file html tunggal untuk menginisiasi virtual dom
- [`inpatient.js`](https://github.com/rikyperdana/simrs/blob/master/development/inpatient.js),
seluruh kode yang berkaitan dengan menu rawat inap, admisi, dan susunan bed
- [`laboratory.js`](https://github.com/rikyperdana/simrs/blob/master/development/laboratory.js),
seluruh kode yang berkaitn dengan menu laboratorium
- `laundry.js`, masih alpha
- [`management.js`](https://github.com/rikyperdana/simrs/blob/master/development/management.js),
seluruh kode yang berkaitan dengan menu dan sub-menu manajemen (user, referensi, import)
- [`outpatient.js`](https://github.com/rikyperdana/simrs/blob/master/development/outpatient.js),
seluruh kode yang berkaitan dengan menu rawat jalan (seluruh poliklinik)
- [`patient.js`](https://github.com/rikyperdana/simrs/blob/master/development/patient.js),
untuk halaman rekam medis seorang pasien, berikut dengan form SOAP perawat dan dokter
- [`pdf.js`](https://github.com/rikyperdana/simrs/blob/master/development/pdf.js),
seluruh kode yang berkaitan dengan keluaran pdf (laporan, kartu pasien, consent, soap, billing, dll)
- [`pharmacy.js`](https://github.com/rikyperdana/simrs/blob/master/development/pharmacy.js),
seluruh kode yang berkaitan dengan apotik
- [`profile.js`](https://github.com/rikyperdana/simrs/blob/master/development/profile.js),
untuk halaman profil masing-masing user yang login
- [`queue.js`](https://github.com/rikyperdana/simrs/blob/master/development/queue.js),
untuk halaman antrian pendaftaran pasien dan antrian masing-masing poliklinik
- [`radiology.js`](https://github.com/rikyperdana/simrs/blob/master/development/radiology.js),
seluruh kode yang berkaitan dengan menu radiologi
- [`registration.js`](https://github.com/rikyperdana/simrs/blob/master/development/registration.js),
seluruh kode yang berkaitan dengan menu pendaftaran
- [`reports.js`](https://github.com/rikyperdana/simrs/blob/master/development/reports.js),
kumpulan fungsi report generator untuk seluruh menu
- [`schemas.js`](https://github.com/rikyperdana/simrs/blob/master/development/schemas.js),
kumpulan schema yang digunakan untuk membuat berbagai form
- [`selects.js`](https://github.com/rikyperdana/simrs/blob/master/development/selects.js),
kumpulan daftar pilihan dropdown untuk berbagai form
- [`storage.js`](https://github.com/rikyperdana/simrs/blob/master/development/storage.js),
seluruh kode yang berkaitan dengan manajemen stok barang dan pengamprahan
- [`surgery.js`](https://github.com/rikyperdana/simrs/blob/master/development/surgery.js),
kode untuk halaman jadwal antrian operasi pendukung rawat inap
- [`transfer.js`](https://github.com/rikyperdana/simrs/blob/master/development/transfer.js),
kode untuk halaman amprah/mutasi barang
