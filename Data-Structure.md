Ini adalah contoh dokumen dari setiap collection yang digunakan dalam aplikasi SIMRS.dev ini:

# Patients
```
{
  _id: '2d2qu5r7e0qp52kdcjfbp',
  updated: 1590416308426
  identitas: {
    no_mr: 123456
    no_antrian: 'A1',
    alias: 1, 
    nama_lengkap: 'Riky Perdana',
    ktp: 1471071611890001,
    bpjs: 123456789987651,
    tanggal_lahir: 627152400000,
    tempat_lahir: 'Pekanbaru',
    kelamin: 1,
    agama: 1,
    nikah: 1,
    pendidikan: 1,
    darah: 1,
    pekerjaan: 1,
    tempat_tinggal: 'Jln. Tamansari No. 1A',
    kontak: 8117696000,
    keluarga: {
      ayah: 'Benjamin Syuaib',
      ibu: 'Titik Puspa',
      pasangan: 'Pevita Pearce'
    },
    petugas: '0njzol9ih4ms42t9tvq4w',
    tanggal_input: 1597229732739
  },
  rawatJalan: [
    {
      idrawat: '9x8s3j6p8y898vibnm3c6q',
      tanggal: 1597229732742,
      no_antrian: 'P1',
      cara_bayar: 1,
      no_sep: 1,
      klinik: 1,
      rujukan: 2,
      sumber_rujukan: 'RSUD Arifin Achmad',
      penanggungjawab: 'Sendiri',
      soapPerawat: {
        anamnesa: 'batuk kering tidak berdahak',
        fisik: {
          tekanan_darah: {
            systolic: 120,
            diastolic: 80
          },
          nadi: 90,
          suhu: 36.5,
          pernapasan: 0,
          tinggi: 170,
          berat: 68,
          lila: 0
        },
        tracer: 'R/12',
        perawat: 'dy7mh8wlnkbnbfro8kl40n'
      },
      soapDokter: {
        anamnesa: 'tenggorokan pasien gatal',
        diagnosa: [
          {
            text: 'infeksi tenggorokan',
            code: 'F11'
          },
        ],
        tindakan: [
          {
            idtindakan: 'mldv8bva5rsfln38tour3i',
            jadwal: 0,
            code: ''
          }
        ],
        bhp: [
          {
            idbarang: '',
            jumlah: 0
          }
        ],
        obat: [
          {
            idbarang: '',
            jumlah: 0,
            puyer: '',
            aturan: {
              kali: 0,
              dosis: ''
            }
          }
        ],
        planning: '',
        rujuk: 1,
        keluar: 1,
        tracer: '',
        spm: 0,
        dokter: '',
        tanggal: 0
      },
      pembatalan: [
        'obat'
      ]
    }
  ],
  emergency: [],
  rawatInap: []
}
```