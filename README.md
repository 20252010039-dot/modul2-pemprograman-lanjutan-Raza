# Modul 2 - Manipulasi String dengan Python

Project ini berisi contoh dan latihan praktikum untuk belajar **string** di Python. String adalah data berupa teks, seperti nama, kalimat, atau alamat.

Materi disusun untuk pemula. Cobalah menjalankan contoh, mengubah nilai teksnya, lalu perhatikan perbedaan hasilnya.

## Materi yang dipelajari

- Membuat dan menggabungkan string
- Mengulang string dan menghitung panjangnya
- Mengambil karakter atau potongan teks (*slicing*)
- Memeriksa isi, awalan, dan akhiran string
- Menghitung kemunculan karakter atau kata
- Mengubah huruf besar dan kecil
- Mengganti dan menghapus spasi di sekitar teks
- Memecah string menjadi daftar kata dan menggabungkannya kembali
- Memformat teks dengan `%`, `.format()`, dan *f-string*
- Menggunakan karakter khusus seperti baris baru (`\n`) dan tab (`\t`)
- Meminta masukan dari pengguna dan membuat contoh pendaftaran sederhana

## Daftar file

### Program latihan

| File | Isi singkat |
| --- | --- |
| `Latihan1.py` | Mengubah teks menjadi huruf kecil, huruf besar, dan kebalikan kapitalisasi |
| `Latihan2.py` | Menggabungkan dua string |
| `Latihan3.py` | Meminta nama dan alamat, lalu menampilkan baris baru dan tab |
| `Latihan4.py` | Memeriksa huruf awal dan keberadaan kata dalam teks |
| `Latihan5.py` | Menghitung kemunculan karakter dalam kalimat |
| `Latihan6.py` | Contoh sederhana membuat dan menampilkan string |
| `ManipulasiString.py` | Mengganti kata pada kalimat yang dimasukkan pengguna |
| `RegisterApps.py` | Contoh pendaftaran sederhana yang menggabungkan beberapa operasi string |

### Contoh topik string

File-file berikut berisi contoh satu topik tertentu:

- `String.py` — pengantar string dan rangkuman berbagai operasi
- `StringCombine.py` — menggabungkan string
- `StringPerkalian.py` — mengulang string
- `StringSlicing.py` — mengambil bagian dari string
- `StringLEN.py` — menghitung panjang string
- `StringIn.py` — mencari teks dengan operator `in`
- `StringStartswith.py` dan `StringEndswith.py` — memeriksa awalan dan akhiran
- `StringCount.py` dan `StringFind.py` — menghitung kemunculan dan mencari posisi teks
- `StringUpperCase.py`, `StringLowerCase.py`, dan `StringReverseCase.py` — mengubah kapitalisasi
- `StringReplace.py` dan `StringStrip.py` — mengganti teks dan menghapus spasi di tepi
- `StringSplitJoin.py` — memecah dan menggabungkan teks
- `StringEscape.py` — karakter khusus seperti baris baru dan tab
- `StringFormatSpecifiers.py`, `StringFormat.py`, dan `StringF-Strings.py` — beberapa cara memformat teks

## Persiapan

1. Pasang Python 3 di komputer.
2. Buka terminal pada folder project ini.
3. Pastikan Python dapat dijalankan dengan mengetik `python --version`. Pada sebagian komputer Windows, gunakan `py --version` jika perintah `python` tidak tersedia.

Program dalam project ini menggunakan fitur dasar Python dan tidak memerlukan paket tambahan.

## Menjalankan program

Setiap file dapat dijalankan secara terpisah. Contohnya:

```powershell
python .\Latihan1.py
```

Pada Windows, jika perintah `python` tidak dikenali, coba:

```powershell
py .\Latihan1.py
```

Program yang meminta input akan menunggu Anda mengetik jawaban di terminal, kemudian tekan **Enter**. Untuk menjalankan contoh lain, ganti nama file pada perintah, misalnya `python .\StringSlicing.py`.

## Catatan untuk belajar

- Posisi karakter dalam string dimulai dari angka `0`, bukan `1`.
- Pada `teks[awal:akhir]`, posisi `akhir` tidak ikut diambil.
- `input()` menghasilkan string. Jika program meminta angka untuk perhitungan, nilainya perlu dikonversi, misalnya dengan `int(input(...))`.
- Kebanyakan operasi seperti `.upper()` dan `.replace()` menghasilkan string baru; nilai string asal tidak berubah kecuali hasilnya disimpan kembali.
- `RegisterApps.py` hanya contoh latihan. Program tersebut tidak menyimpan data akun atau password ke penyimpanan.
- `StringStartswith.py` dan pemeriksaan di `Latihan4.py` dapat menjadi bahan eksperimen: hasil pemeriksaan string umumnya memperhatikan huruf besar/kecil, dan input kosong perlu ditangani sebelum mengambil karakter pertama.
