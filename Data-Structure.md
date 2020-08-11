Ini adalah contoh dokumen dari setiap collection yang digunakan dalam aplikasi SIMRS.dev ini:

# Patients
```
{
  _id: '',
  updated: 0
  identitas: {
    no_mr: 123456
    no_antrian: 'A1',
    alias: 1, 
    nama_lengkap: '',
    ktp: 0,
    bpjs: 0,
    tanggal_lahir: 0,
    tempat_lahir: 0,
    kelamin: 1,
    agama: 1,
    nikah: 1,
    pendidikan: 1,
    darah: 1,
    pekerjaan: 1,
    tempat_tinggal: '',
    kontak: 0,
    keluarga: {
      ayah: '',
      ibu: '',
      pasangan: ''
    },
    petugas: '',
    tanggal_input: 0
  },
  rawatJalan: [
    {
      idrawat: '',
      tanggal: 0,
      no_antrian: 0,
      cara_bayar: 1,
      no_sep: 1,
      klinik: 1,
      rujukan: '',
      sumber_rujukan: '',
      penanggungjawab: '',
      soapPerawat: {
        anamnesa: '',
        fisik: {
          tekanan_darah: {
            systolic: 0,
            diastolic: 0
          },
          nadi: 0,
          suhu: 0,
          pernapasan: 0,
          tinggi: 0,
          berat: 0,
          lila: 0
        },
        tracer: '',
        perawat: ''
      },
      soapDokter: {
        anamnesa: '',
        diagnosa: [
          {
            text: '',
            code: ''
          },
        ],
        tindakan: [
          {
            idtindakan: '',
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