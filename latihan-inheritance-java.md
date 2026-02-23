# 5 Latihan Inheritance pada Java

## 1) Dasar Pewarisan Kelas
Buat kelas `Hewan` dengan atribut `nama` dan method `bersuara()`. Lalu buat kelas turunan `Kucing` yang mewarisi `Hewan`.

**Tugas:**
- Isi konstruktor pada `Hewan` untuk menerima `nama`.
- Override method `bersuara()` di `Kucing` agar menampilkan `Meong`.
- Di `main`, buat objek `Kucing` dan panggil `bersuara()`.

---

## 2) Menggunakan `super` pada Konstruktor
Buat kelas induk `Kendaraan` dengan atribut `merk` dan `tahun`.
Buat kelas turunan `Mobil` dengan atribut tambahan `jumlahPintu`.

**Tugas:**
- Gunakan `super(merk, tahun)` di konstruktor `Mobil`.
- Buat method `info()` di `Kendaraan` dan override di `Mobil`.
- Panggil `super.info()` di method override sebelum menampilkan data `jumlahPintu`.

---

## 3) Method Overriding dan Polymorphism
Buat kelas induk `Pegawai` dengan method `hitungGaji()`.
Buat dua kelas turunan: `PegawaiTetap` dan `PegawaiKontrak` dengan rumus gaji berbeda.

**Tugas:**
- Override `hitungGaji()` di masing-masing turunan.
- Simpan objek turunan dalam array bertipe `Pegawai[]`.
- Loop array tersebut dan panggil `hitungGaji()` untuk melihat efek polymorphism.

---

## 4) Inheritance Bertingkat (Multilevel)
Buat rantai kelas: `Orang` -> `Mahasiswa` -> `MahasiswaAktif`.

**Tugas:**
- `Orang` memiliki atribut `nama`.
- `Mahasiswa` menambahkan atribut `nim`.
- `MahasiswaAktif` menambahkan atribut `semester`.
- Buat method `tampilkanData()` di level paling bawah untuk menampilkan semua atribut dari ketiga level.

---

## 5) Kombinasi `protected`, `final`, dan Override
Buat kelas induk `Akun` dengan atribut `protected String username`.
Buat method `login()` dan method `final tampilkanRole()`.
Buat kelas turunan `Admin` dan `Member`.

**Tugas:**
- Override `login()` di `Admin` dan `Member` dengan output berbeda.
- Coba override `tampilkanRole()` lalu amati error dari Java, jelaskan kenapa terjadi.
- Jelaskan kapan sebaiknya atribut/method dibuat `protected`.

---

## Bonus Tantangan
Gabungkan latihan 2 dan 3: buat sistem manajemen kendaraan (induk + turunan) yang menghitung biaya servis berbeda berdasarkan jenis kendaraan.
