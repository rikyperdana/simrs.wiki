# Petunjuk Teknis Pengoperasian SIMRS.dev

# Pengantar
Dokumen petunjuk teknis ini adalah materi tekstual yang dapat memandu programmer/admin rumah sakit untuk melakukan instalasi, pengoperasian, serta perawatan dari sistem ini. Seluruh materi yang terdapat dalam dokumen ini setara dengan yang terdapat pada konten video yang tersedia pada halaman YouTube yang dapat diakses dari halaman GitHub aplikasi ini.

Pengorganisasian materi dokumen ini mengacu pada ragam modul yang terdapat pada sistem ini, antara lain Manajemen, Gudang Farmasi (Storage), Pendaftaran, Rawat Jalan, Kasir, Apotik, ICD10/9CM, IGD (Instalasi Gawat Darurat), Rawat Inap, Laboratorium, Radiologi, hingga Maintenance sistem. Petunjuk akan disertai dengan gambar yang akan menunjukkan pada halaman apa sebuah fitur dapat diakses, dan bagaimana urutan pengerjaannya. Keterangan lanjutan akan diberikan untuk melengkapi pengetahuan admin tentang fungsi dan fitur dari sebuah menu.

Selamat mencoba.

# Instalasi
Sistem ini dibangun dengan menggunakan spesifikasi sebagai berikut:

|Teknologi|Keterangan|
|--|--|
|Bahasa|Javascript ES6|
|Server|Node 12.18.1|
|Paradigma|Functional|
|Backend|Express 4.16.4|
|Database|MongoDB 3.5.9 / RedisDB 3.0.2|
|Frontend|Mithril JS 2.0.4|
|CSS|Bulma 0.7.5|

Pertimbangan awal dalam mengembangkan aplikasi ini dengan menggunakan bahasa JavaScript adalah karena beberapa faktor sebagai berikut:
- Bahasa JavaScript (selanjutnya disingkat JS) adalah bahasa scripting/pemrograman yang relatif mudah dipelajari bagi kebanyakan programmer pemula di Indonesia
- JS bersifat multi-paradigm yang mengizinkan programmernya untuk memilih salah satu atau menggunakan beberapa sekaligus paradigma seperti imperative, prosedural, object oriented, hingga fungsional. Dalam pengembangan sistem ini, developer memilih untuk menggunakan paradigma fungsional secara murni karena kesederhanaannya dalam menyelesaikan masalah dan membuat keseluruhan source code menjadi lebih singkat.
- JS tersedia pada seluruh browser yang digunakan oleh user seperti Chrome, Firefox, Edge, Opera, hingga Internet Explorer. Interoperabilitas bahasa lintas platform ini mengizinkan aplikasi untuk dikembangkan dan digunakan secara inklusif.
- JS mengizinkan developer untuk mengalihkan seluruh logika bisnis pada sisi browser sementara sisi server hanya menangani input/output data ke database. Dengan ini dapat dipastikan bahwa setiap interaksi user dengan sistem secara penuh akan dikerjakan oleh JS sisi browser dan secara drastis mengurangi beban pemrosesan server.
- Melalui NodeJS engine, JS dapat digunakan pada sisi server sebaik performanya pada sisi browser. Ditambah dengan lingkungan NodeJS yang unik dimana tersedia repositori global seperti NPM (Node Package Manager) yang mempermudah programmer JS untuk dapat mencari dan menggunakan librari-librari yang dibutuhkan untuk pengembangan software sisi server.

Pertimbangan developer dalam memilih MongoDB sebagai pilihan sistem basis data untuk Manajemen Informasi Rumah sakit dipaparkan sebagai berkut:
- Berdasarkan penelitian yang ditaja oleh developer tentang topologi informasi rekam medis, ditemukan bahwa pada kondisi alamiahnya informasi rekam medis tersusun secara hierarkis dimulai dari informasi umum pasien hingga informasi rinci seperti obat dan sebagainya.
- MongoDB mengizinkan developer untuk menyusun relasi entitas yang tidak tergantung pada tabel, melainkan dalam wujud struktur data hierarkis, yang nanti akan dijelaskan lebih lanjut pada bab Sumber Kode.
- Dengan struktur data yang hierarkis, seluruh informasi yang berkaitan dengan rekam medis elektronik dan sumber daya rumah sakit dapat disusun dalam 2 collections saja. Hal ini berbeda dengan SIMRS pada umumnya yang dapat melibatkan ratusan tabel untuk kebutuhan penyimpanan datanya.
- MongoDB sebagaimana database profesional lainnya, sudah Enterprise ready. Sehingga keamanan, konsistensi, dan syarat penting lainnya dipastikan sudah terpenuhi.
- MongoDB memiliki sistem query yang sama sekali berbeda dengan database SQL (Structured Query Language), sehingga tidak memungkinkan bagi hacker untuk menyisipkan SQL injection yang dapat membahayakan sistem.
- Sebagai alternatif dari MongoDB, maka sistem ini juga mengizinkan penggunaan RedisDB sebagai basis data. Walaupun sama-sama tergolong keluarga No-SQL, RedisDB memiliki arsitektur yang sama sekali berbeda dengan MongoDB. Walau demikian, developer berhasil menciptakan konektor database yang dapat digunakan oleh programmer/admin untuk memilih salah satu atau keduanya sekaligus. Silahkan ikuti panduan khusus RedisDB untuk pemahaman lebih lanjut.

Pertimbangan dalam memilih untuk mengembangan SIMRS dengan menggunakan paradigma Fungsional, sebagai berikut:
- Meskipun paradigma fungsional adalah konsep yang sama tuanya dengan paradigma lain namun kalah popularitas dengan object oriented bagi masyarakat programmer di Indonesia. Hal ini menjadikan paradigma fungsional konsep yang unik untuk digunakan mengembangkan sistem skala Enterprise.
- Paradigma fungsional memandang masalah dengan cara yang berbeda dengan object oriented programming (selanjutnya disingkat OOP). Jika OOP memandang permasalahan dan entitas sebagai object yang herediter, maka paradigma fungsional memandang keduanya sebagai fungsi/persamaan matematis. Konsekuensinya dalam pengembangan sistem enterprise adalah programmer harus memberikan solusi atas permasalahan logis dalam bentuk persamaan, sebuah/beberapa fungsi yang menerima input, mengolahnya, hingga menjadi keluaran yang diharapkan. Setiap fungsi dapat berjalan independen atau dependen terhadap fungsi lainnya, dan dnegan catatan bahwa setiap fungsi tidak boleh memutasi data apapun diluar dari fungsi itu sendiri.
- Sebagai konsekuensi dari berparadigma fungsional, maka sistem ini dalam pengembangannya tidak menggunakan sintaks iterasi seperti 'for loop' maupun 'while do'. Untuk kondisional, tidak menggunakan 'if elseif else' maupun 'switch'. Dan banyak lagi contoh praktik pemrograman konvensional lainnya yang tidak digunakan dalam mengembangkan sistem ini.
- Konsekuensi kedua dari berparadigma fungsional, bila dihitung seluruh baris yang terdapat pada seluruh file dalam folder sumber kode ini jumlahnya bahkan belum mencapai 3000 (tiga ribu baris). Sumber kode menjadi sederhana dan ringkas karena setiap fungsi dapat dimanfaatkan oleh fungsi lainnya yang membutuhkan, dan secara drastis mengurangi redundansi pengkodean.

## Persiapan Pra-install
1. Paham tentang [MongoDB](https://docs.mongodb.com/) dan [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) atau [RedisDB](https://redis.io/)
2. Paham tentang paradigma
[Functional](https://eloquentjavascript.net/1st_edition/chapter6.html)
[Javascript ES6](http://es6-features.org/#DefaultParameterValues),
[MithrilJS](https://mithril.js.org/), [Lodash](https://lodash.com/docs/4.17.15),
[Bulma](https://bulma.io/), dan
[DexieJS](https://dexie.org/)
3. Paham tentang ragam prosedur operasional Rumah Sakit Umum
4. Bila ingin menggunakan Glitch: Buat akun [Glitch](https://glitch.com/) dan [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
5. Bila ingin instalasi lokal (PC/Laptop): Install [Node JS](https://nodejs.org/en/download/) dan [Mongo DB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/) atau [RedisDB](https://redis.io/)

## Cara Install

### Bagian App (jika dari Glitch)
1. Clone project ini dari halaman [Glitch](https://glitch.com/~simrs), rename nama project bila diperlukan

### Bagian App (jika dari NodeJS)
1. `git clone https://github.com/rikyperdana/simrs`
2. `npm install`
3. `node server.js`

### Bagian MongoDB
1. Login MongoDB Atlas, create Free cluster, klik create cluster
2. Pada halaman MongoDB Atlas, bagian Cluster, klik Connect
3. Klik Connect your Application
4. Pilih MongoDB version 2.2.12 or later
5. Klik Copy pada Connection String Only
6. Pada halaman MongoDB Atlas Cluster, create database "simrs" (atau nama lainnya).
7. Masih pada halaman Cluster, tambahkan dibawah db tersebut 5 collection `goods, patients, references, users, queue`
8. Buat file pada folder project bernama `.env` (jika belum ada). Isikan dengan:
```
MONGO="isikan dengan connection string, dan ganti <username> dan <password>"
dbname="nama databasenya"
```
Bila tidak ingin menggunakan Atlas, silahkan ganti nilai variabel `MONGO="alamat lokal"`
dengan alamat server database local Anda. Bila ingin menggunakan RedisDB sebagai alternatif MongoDB,
silahkan ikuti panduan khusus pada halaman [SIMRS.dev dengan RedisDB](https://github.com/rikyperdana/simrs/wiki/RedisDB)

### Bagian Manajemen
1. Login dengan username 'admin' password 'admin'
2. Segera buat akun admin baru dan non-aktifkan akun admin bawaan
3. Unduh dan ganti isi [Daftar tarif tindakan](https://docs.google.com/spreadsheets/d/1jtkgvq5SgWsljqtk0ZxkPW4fV-eZlAy5EjkzU41flSQ/edit?usp=sharing), simpan sebagai .csv dan unggah melalui tombol Import
4. Selamat mengikuti video tutorial pada playlist youtube berikut ini [Playlist Tutorial Pemakaian SIMRS.dev Open Source](https://www.youtube.com/playlist?list=PL4oE8OvUySlyxLt2G6zROOCvrjeeXxNMR)

## Cara Menjalankan
### Development
1. `nodemon server.js`
### Production
1. Pada .env berikan `production=true` (jika belum ada)
2. `npm run bundle` (setiap kali pindah ke mode production)
3. `node server.js`

# Tutorial Modul

## Manajemen

### Pengguna
<img align="left" src="https://user-images.githubusercontent.com/11875540/94102143-a0b64400-fe5b-11ea-8e94-486d6b01badb.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh admin untuk mendaftarkan users yang akan nantinya akan menggunakan sistem. Klik tambah akun dan isikan informasi seperti nama lengkap, username, dan peranannya. Berikutnya sistem akan mengenali user berdasarkan username yang digunakan untuk login dan memberikan hak akses sesuai dengan peranan yang ditetapkan oleh admin.

___
### Referensi
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101410-f7bb1980-fe59-11ea-9cf2-4aef66270d2b.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh admin untuk mendaftarkan tarif tindakan, laboratorium, dan radiologi ke dalam sistem dengan menggunakan file .csv seperti pada file [contoh](https://drive.google.com/open?id=1jtkgvq5SgWsljqtk0ZxkPW4fV-eZlAy5EjkzU41flSQ). Silahkan hapus seluruh baris kecuali header pertama dan ganti isinya sesuai dengan tarif pada faskes Anda. Setelah import berhasil, silahkan refresh browser.

___
### Database
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101392-effb7500-fe59-11ea-971a-16b6b4e09de2.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh admin manajemen untuk melakukan backup secara berkala sesuai kebutuhan dan restore database untuk mengembalikan database ke kondisi tertentu. Juga tersedia menu Import data untuk pasien, barang, referensi, dan user.
___
## Pendaftaran
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101381-e96cfd80-fe59-11ea-9823-bcbdd4eacbc0.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh user Pendaftaran untuk melakukan pembaharuan identitas pasien, registrasi pasien baru dan mendaftarkan pasien ke poliklinik tertentu, ataupun ke layanan IGD. Tersedia tombol untuk mencetak kartu pasien dan general consent. Kepada Admin Pendaftaran dibukakan akses untuk menghapus item riwayat layanan poliklinik dan IGD (untuk skenario pasien membatalkan layanan rawatnya).

___
## Emergency Unit
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101361-de19d200-fe59-11ea-8c84-07aeaf2cb143.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh seluruh tenaga medis (perawat/dokter) untuk mengisikan informasi SOAP baik khusus perawat maupun khusus dokter. Kepada level Admin disediakan menu untuk mencetak laporan kunjungan IGD.

___
## Rawat Jalan
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101348-d823f100-fe59-11ea-9940-740a1213f361.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh seluruh tenaga medis (perawat/dokter) untuk melayani pasien yang didaftarkan pada masing-masing poliklinik yang merupakan kelompok/bidang dari tenaga medis tersebut. Tersedia daftar antrian poliklinik, halaman rekam medis, daftar riwayat layanan, form SOAP perawat & dokter, dan tombol cetak pdf SOAP. Kepada level Admin disediakan menu untuk mencetak laporan kunjungan poliklinik tersebut.

___
## Rawat Inap
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101265-bfb3d680-fe59-11ea-8971-0117dd154e81.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh seluruh tenaga medis (perawat/dokter) untuk melayani pasien yang butuh diadmisi ke rawat inap dan yang telah ditempatkan pada bed. Pada rincian rawat inap, tersedia baris observasi yang bisa ditambah dan diisi dengan SOAP perawat/dokter, berikut dengan tombol untuk memulangkan pasien.
Pemetaan ketersediaan bed rawat inap dapat diubah pada file `public/inpatient.js` dalam variabel `beds`. Dengan struktur:
`{kelas: {tarif, kamar: {nama_kamar: jumlah_bed}}}`

___
## Kasir
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101247-b9bdf580-fe59-11ea-9a33-b0d25ef5f317.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh user Kasir untuk menerima daftar tagihan yang muncul dari poliklinik, IGD, dan Rawat Inap. Pada rincian biaya user Kasir juga dapat menambahkan biaya lainnya yang tidak tercakup didalam sistem secara otomatis. Kepada Admin disediakan menu untuk mencetak laporan penerimaan kas yang bersumber dari seluruh layanan yang disediakan.

___
## Storage
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101231-af036080-fe59-11ea-9702-ee58633fb04f.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh user gudang, apoteker, dan tenaga medis dengan level akses yang berbeda-beda. Seorang user gudang dapat memperbaharui data barang, menambahkan jenis barang baru, menambah beberapa batch atas barang tersebut, melakukan retur stok, melakukan stok opname atau jenis barang tertentu, dan merespon request amprah dari apotik dan instalasi lainnya. User apotik dan tenaga medis instalasi dapat mengakses menu ini untuk meninjau ketersediaan stok, menambah request amprah atas batch tertentu, dan melihat riwayatnya.

___
### Amprah
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101202-a3179e80-fe59-11ea-8e62-22c72ebea4ed.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan bersama oleh petugas farmasi, apotik, dan seluruh instalasi medis lainnya untuk melakukan permintaan/penyerahan atau mutasi barang. Peminta dapat memilih barang dan batch yang diinginkan, mengetikkan jumlah yang diminta, yang akan direspon oleh gudang farmasi untuk penyerahannya.

___
## Apotik
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101172-93985580-fe59-11ea-88d1-e8893acef157.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh user apotik untuk mengeksekusi instruksi penyerahan obat dari resep dokter ke pasien dengan cara yang terotomatisasi oleh sistem. User apotik dapat memantau stok dan me-request mutasi barang dari gudang farmasi ke apotik melalui menu Storage dan Amprah. Apoteker juga dapat melakukan penjualan bebas atas pilihan obat yang tersedia melalui menu penjualan obat.

___
## Radiologi
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101129-782d4a80-fe59-11ea-95b6-c7facfc0d924.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh petugas radiologi untuk menerima permintaan uji radiologi bagi pasien tertentu. Proses respon terdiri dari 2 tahap, dimana yang pertama adalah untuk menyatakan bahwa pasien sudah diproses oleh instalasi radiologi, dan tahap kedua dimana proses uji selesai dan hasil diagnosa radiologist diisikan pada form untuk dicetakkan dan dilampirkan otomatis secara digital ke SOAP dokter yang meminta tersebut.

___
## Laboratorium
<img align="left" src="https://user-images.githubusercontent.com/11875540/94101146-83807600-fe59-11ea-890c-14cb6b9c4a37.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh petugas radiologi untuk menerima permintaan uji labor bagi pasien tertentu. Proses respon terdiri dari 2 tahapan, dimana yang pertama adalah untuk menyatakan bahwa pasien sudah diproses oleh instalasi laboratorium, dan tahap kedua dimana proses uji selesai dan hasil diagnosa laborist diisikan pada form untuk dicetakkan dan dilampirkan secara otomatis ke SOAP dokter yang meminta tersebut.

___
## ICD 10 & 9-CM
<img align="left" src="https://user-images.githubusercontent.com/11875540/94105244-11149380-fe63-11ea-80ac-d6b440f6469c.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh petugas kodifikasi/casemix untuk melakukan kodifikasi atas diagnosa maupun tindakan yang telah diisikan oleh dokter pada SOAP digital. Hasil SOAP yang sudah diisikan oleh petugas dapat dicetak oleh admin pendaftaran yang dapat membuka halaman rekam medis pasien tertentu.

___
## Gizi
<img align="left" src="https://user-images.githubusercontent.com/11875540/94105032-9d728680-fe62-11ea-8c44-faf4ce7309c0.png" alt="drawing" width="200"/> Adalah menu yang dapat digunakan oleh instalasi gizi untuk menerima informasi kebutuhan nutrisi pasien yang sedang dirawat di instalasi rawat inap rumah sakit. Pada menu ini petugas instalasi gizi tidak perlu menginputkan informasi apapun, karena sistem akan secara otomatis menunjukkan pasien mana yang sedang menginap dan pada bed mana.

___