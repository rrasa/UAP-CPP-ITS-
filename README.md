# Latihan UAP C++ ITS — Analisis Penjualan Gudang

Latihan C++ untuk membaca data penjualan gudang dari CSV dan merangkumnya di terminal. Program ini melatih penggunaan `struct`, fungsi, perulangan, percabangan, dan pembacaan file dengan `ifstream`.

## Cara menjalankan

Gunakan **GCC (g++)**. Kode memakai array yang ukurannya ditentukan saat program berjalan, sehingga perintah di bawah menggunakan mode GNU C++.

~~~bash
git clone https://github.com/rrasa/UAP-CPP-ITS-.git
cd UAP-CPP-ITS-
g++ -std=gnu++17 UAP_GPT.cpp -o uap
./uap
~~~

Di Windows PowerShell, gunakan `g++ -std=gnu++17 UAP_GPT.cpp -o uap.exe` lalu jalankan `./uap.exe`. Jalankan program dari folder repo supaya `dataset.csv` bisa dibuka melalui path relatif.

## Apa yang dikerjakan program?

| Bagian | Keluaran di terminal |
| --- | --- |
| Data penjualan gudang | Jumlah baris dan lima baris pertama dari CSV |
| Statistik global | Rata-rata harga, iklan, penjualan, dan stok, serta nilai minimum dan maksimum penjualan |
| Statistik per gudang | Jumlah baris dan rata-rata menurut kode gudang A, B, C, dan D |
| Kategori stok | Jumlah baris dengan stok rendah (<230), sedang (230–259), dan tinggi (≥260) |
| Distribusi normal penjualan | Rata-rata, simpangan baku, dan nilai fungsi kepadatan normal pada rata-rata serta satu simpangan baku di kedua sisinya |

## File utama

- [UAP_CPP.cpp](UAP_CPP.cpp) berisi struktur data, fungsi statistik, pembacaan CSV, dan pencetakan hasil.
- [dataset.csv](dataset.csv) berisi kode gudang, tahun, harga, iklan, penjualan, dan stok.

## Catatan latihan

Pakai dataset bawaan untuk mengikuti contoh. Program melewati satu baris header dan langsung mencoba menampilkan lima baris data. Sebagai latihan debugging, bandingkan rata-rata gudang A dengan B, C, dan D. Perhatikan kapan penghitung setiap gudang bertambah dan indeks array mana yang pertama kali diisi.
