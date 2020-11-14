Sejak Nov 2020, aplikasi ini sudah diperbaharui untuk mendukung RedisDB sebagai alternatif bagi MongoDB.

## Pra-Instalasi:
1. Paham tentang konsep dan cara kerja RedisDB
2. Install RedisDB pada OS [Linux](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-18-04) atau [Windows](https://github.com/dmajkic/redis/downloads)
4. Buka terminal atau command prompt dan perintahkan `redis-cli`
5. Masukkan contoh data baru dengan perintah `rpush contoh satu`
6. Pastikan data sudah masuk dengan perintah `lrange contoh 0 -1`

## Menjalankan SIMRS.dev dengan RedisDB:
1. Buka terminal / commandprompt pada folder project dan perintahkan `node redisServer.js`

## Komentar tentang SIMRS.dev + RedisDB:
RedisDB adalah jenis database yang relatif baru dan sama sekali berbeda dengan SQL bahkan MongoDB, walau demikian ia tetap termasuk dalam golongan No-SQL. RedisDB menjadikan RAM sebagai penyimpanan utama database sehingga lebih cepat karena lebih dekat dengan prosesor, dan untuk persistensi data RedisDB melakukan backup setiap 2 detik ke harddisk. Dalam kasus SIMRS.dev ini developer telah menguji bahwa RedisDB dapat berjalan dengan baik untuk mendukung operasionalisasi data pasien, barang, dan lainnya.