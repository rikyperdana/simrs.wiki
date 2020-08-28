Sistem ini memiliki fitur untuk mengizinkan admin manajemen mengimport data master ke dalam DB. Berikut ini adalah file contoh untuk masing-masing tabel master yang diizinkan untuk diunggah ke tombol 'Import':

- [Referensi](https://docs.google.com/spreadsheets/d/1jtkgvq5SgWsljqtk0ZxkPW4fV-eZlAy5EjkzU41flSQ/edit?usp=sharing).
Ini adalah file import data master yang pertama kali dan yang paling utama untuk diunggah sebelum menggunakan sistem
- [Pasien](https://docs.google.com/spreadsheets/d/1ePdF_rg5pZoBnjjdfI9tJIJustg6XTKsCZLIS0mCM7g/edit?usp=sharing).
Mohon ikuti aturan pengisian data sesuai dengan yg terdapat pada file [`selects.js`](https://github.com/rikyperdana/simrs/blob/master/development/selects.js). Format pengisian tanggal harus YYYY-MM-DD. Untuk nilai yang tidak tersedia maka biarkan kosong, jangan diganti simbol '-'/strip. Pada kolom nomor MR harus murni angka, bukan '001234'.
- [Barang](https://docs.google.com/spreadsheets/d/1LhlOx0rms6AZ6Iy7DdHplNoiG-eTks_CIPMjnR0aKPs/edit?usp=sharing). **Peringatan** setiap baris mewakili 1 batch, bukan barang. Tidak semua kolom wajib diisi. Untuk kolom yang khusus diisi angka, harus mengikuti referensi seperti pada file [`selects.js`](https://github.com/rikyperdana/simrs/blob/master/development/selects.js). Untuk beberapa batch berbeda yang jenis obatnya sama, maka **pastikan** isian kolom 'nama_barang' juga disamakan.

### Peringatan
1. Mengunggah file import data master tidak sesuai aturan akan merusak database sendiri dan akan mengganggu logika program kedepannya.
2. Bila dibutuhkan, silahkan minta bantuan developer untuk meninjau kelayakan data untuk diimport.
3. Import data adalah tanggungjawab dari admin manajemen yang menggunakan sistem. Kesalahan import data berpotensi mengosongkan kembali seluruh isi database untuk perbaikan.
4. Hanya unggah file .csv yg sudah yakin benar pemformatan datanya.
5. Pada file contoh import diatas sudah disediakan kolom komentar yang menandakan sebuah kolom wajib atau opsional.
6. Baca kembali keseluruhan teks diatas, kesalahan isian data import **pasti** berakibat fatal