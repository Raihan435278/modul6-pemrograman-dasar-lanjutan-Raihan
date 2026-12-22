# Modul 6 - Paradigma Pemrograman dan OOP

Folder ini berisi contoh sederhana untuk belajar tiga cara menyusun program Python:

1. **Prosedural**: program menjalankan langkah-langkah secara berurutan.
2. **Fungsional**: program menggunakan fungsi untuk menerima data dan menghasilkan nilai.
3. **OOP (Object-Oriented Programming)**: program mengelompokkan data dan tindakan ke dalam objek.

Di modul ini, kita membandingkan ketiga cara tersebut untuk menghitung luas segitiga. Ada juga contoh kecil program manajemen karyawan menggunakan OOP.

## Persiapan

- Pasang Python 3 di komputer.
- Buka folder ini di VS Code, atau buka PowerShell lalu pindah ke folder ini.
- Tidak perlu memasang paket tambahan. Semua contoh menggunakan fitur bawaan Python.

Untuk memeriksa apakah Python sudah tersedia, jalankan:

```powershell
python --version
```

## Cara menjalankan program

Jalankan satu file pada satu waktu. Contohnya:

```powershell
python Prosedural.py
```

Ganti nama file pada perintah tersebut untuk mencoba contoh lainnya. Jika perintah `python` tidak dikenali di Windows, coba:

```powershell
py Prosedural.py
```

## Isi folder

| File | Materi |
| --- | --- |
| `Prosedural.py` | Menghitung luas segitiga dengan langkah-langkah langsung. Program meminta alas dan tinggi dua kali. |
| `Fungsional.py` | Memisahkan pekerjaan ke dalam fungsi. Fungsi `hitung_luas` menerima alas dan tinggi, lalu mengembalikan hasil dengan `return`. |
| `OOP.py` | Membuat kelas `Segitiga`. Setiap objek menyimpan alas dan tinggi, serta memiliki cara untuk menghitung luasnya. |
| `ProgramManajemenKaryawan.py` | Contoh kelas `Karyawan` dengan nama, jabatan, gaji, dan bonus tahunan. Program meminta data dua karyawan dan menghitung total gaji berdasarkan jawaban performa. |

## Konsep penting

### Menghitung luas segitiga

Rumus yang digunakan semua contoh adalah:

```text
luas = 0.5 x alas x tinggi
```

Misalnya, jika alas `5` dan tinggi `10`, luasnya adalah `25`.

### Fungsi dan `return`

Fungsi adalah kumpulan instruksi yang diberi nama agar dapat dipakai kembali. Pada `Fungsional.py`, `hitung_luas(alas, tinggi)` menerima dua nilai. Kata `return` mengirim hasil perhitungan kembali supaya bisa ditampilkan atau digunakan lagi.

### Kelas dan objek

Kelas dapat dianggap sebagai cetak biru. Di `OOP.py`, `Segitiga` adalah kelas, sedangkan `segitiga1` dan `segitiga2` adalah objek yang dibuat dari kelas tersebut. Setiap objek bisa memiliki nilai alas dan tinggi yang berbeda.

### Atribut kelas dan atribut objek

Di `ProgramManajemenKaryawan.py`:

- `bonus_tahunan` adalah atribut kelas, yaitu nilai bonus yang digunakan bersama oleh karyawan.
- `nama`, `jabatan`, dan `gaji` adalah atribut objek. Nilainya dapat berbeda untuk setiap karyawan.
- `total_gaji()` adalah metode, yaitu fungsi yang menjadi bagian dari kelas `Karyawan`.

## Urutan belajar

1. Jalankan `Prosedural.py` dan masukkan angka untuk alas serta tinggi.
2. Buka `Fungsional.py`. Perhatikan perbedaan nilai yang diberikan langsung ke fungsi dan nilai yang diminta dari pengguna.
3. Buka `OOP.py`. Amati bagaimana dua objek `Segitiga` dapat menyimpan data yang berbeda.
4. Coba `ProgramManajemenKaryawan.py`. Masukkan nama, jabatan, gaji berupa angka bulat, lalu jawab `yes` atau `no` untuk performa.

Setelah memahami contoh, cobalah mengganti angka atau menambahkan objek baru untuk melihat perubahan hasilnya.
