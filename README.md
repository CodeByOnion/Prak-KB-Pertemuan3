# README - Penjelasan Program `Layanan.py`

## Gambaran Singkat

File `Layanan.py` berisi program **logika fuzzy** untuk menilai tingkat kepuasan pelayanan. Program ini mencoba meniru cara manusia mengambil keputusan yang tidak selalu hitam-putih. Jadi, penilaian tidak langsung dibagi menjadi "baik" atau "buruk", tetapi diberi tingkat seperti **Tidak Puas**, **Cukup Puas**, **Puas**, sampai **Sangat Puas**.

Singkatnya, program ini menjawab pertanyaan:

**"Kalau informasi, persyaratan, petugas, dan sarana-prasarana dinilai seperti ini, maka hasil kepuasan pelayanannya ada di level mana?"**

## Library yang Digunakan

Program memakai beberapa library Python berikut:

- `numpy` untuk membuat rentang angka.
- `skfuzzy` untuk membangun sistem fuzzy.
- `skfuzzy.control` untuk mendefinisikan input, output, aturan, dan proses inferensi.

Kalau library tersebut belum ada, bisa dipasang dengan:

```bash
pip install numpy scikit-fuzzy
```

## Komponen Utama dalam Program

Program ini punya **4 variabel input** dan **1 variabel output**.

### Input

- `Informasi`
  Nilai ini mewakili seberapa jelas informasi yang diterima pengguna layanan.
- `persyaratan`
  Menunjukkan seberapa jelas atau mudah persyaratan layanan dipahami.
- `petugas`
  Menggambarkan kemampuan atau kualitas petugas saat melayani.
- `sarpras`
  Menilai ketersediaan sarana dan prasarana yang mendukung pelayanan.

Semua input menggunakan rentang nilai **0 sampai 100**.

### Output

- `pelayanan`
  Output ini adalah hasil akhir penilaian kepuasan pelayanan secara keseluruhan.

Rentang output dibuat dari **0 sampai 400** agar hasil akhirnya punya ruang penilaian yang lebih luas.

## Cara Kerja Program

### 1. Mendefinisikan variabel fuzzy

Di awal program, setiap input dan output didefinisikan sebagai variabel fuzzy.

- Empat input dibuat dengan `ctrl.Antecedent`
- Satu output dibuat dengan `ctrl.Consequent`

Artinya, program menyiapkan "wadah" untuk nilai masukan dan hasil akhir.

### 2. Membuat fungsi keanggotaan

Setelah variabel dibuat, program menentukan kategori untuk masing-masing nilai.

Untuk input, kategori yang dipakai adalah:

- `Tidak Puas`
- `Cukup Puas`
- `Puas`

Untuk output `pelayanan`, kategorinya lebih lengkap:

- `Tidak Puas`
- `Kurang Puas`
- `cukup Puas`
- `Puas`
- `Sangat Puas`

Fungsi keanggotaan yang dipakai adalah:

- `trapmf` atau fungsi trapesium
- `trimf` atau fungsi segitiga

Bagian ini penting karena di sinilah program menentukan kapan sebuah nilai dianggap masih "cukup", mulai "puas", atau sudah "sangat puas".

### 3. Menyusun aturan fuzzy

Program memiliki **81 aturan fuzzy**. Jumlah ini muncul karena ada:

- 3 kategori untuk `Informasi`
- 3 kategori untuk `persyaratan`
- 3 kategori untuk `petugas`
- 3 kategori untuk `sarpras`

Jadi total kombinasi aturannya adalah:

```text
3 x 3 x 3 x 3 = 81
```

Setiap aturan dibuat dengan `ctrl.Rule(...)`.

Contohnya, kalau semua aspek dinilai **Puas**, maka hasil akhirnya akan mengarah ke **Sangat Puas**. Sebaliknya, kalau banyak aspek masih rendah, hasilnya akan turun ke kategori **Kurang Puas** atau **cukup Puas**.

Dengan kata lain, aturan-aturan ini adalah "logika berpikir" dari sistem.

### 4. Membentuk sistem kontrol fuzzy

Semua rule yang sudah dibuat kemudian dikumpulkan ke dalam:

```python
ctrl.ControlSystem([...])
```

Lalu sistem tersebut dijalankan menggunakan:

```python
ctrl.ControlSystemSimulation(...)
```

Di tahap ini, program sudah siap menerima nilai input dan menghitung hasil akhirnya.

### 5. Memasukkan data contoh

Pada kode yang sekarang, nilai input yang dipakai adalah:

- `Informasi = 80`
- `persyaratan = 70`
- `petugas = 85`
- `sarpras = 90`

Nilai-nilai ini hanya contoh, jadi bisa diganti sesuai kebutuhan.

### 6. Melakukan proses inferensi fuzzy

Program menjalankan:

```python
pelayanan_simulation.compute()
```

Bagian ini adalah inti perhitungannya. Sistem akan membaca semua input, mencocokkannya dengan fungsi keanggotaan, menjalankan aturan fuzzy, lalu menghasilkan nilai akhir.

### 7. Menampilkan hasil

Hasil akhir diambil dari:

```python
pelayanan_simulation.output['pelayanan']
```

Kemudian program mencetak hasilnya ke terminal agar mudah dilihat.

## Hasil dari Nilai Contoh

Saat program dijalankan dengan nilai bawaan pada file, hasil yang muncul adalah:

```text
--- HASIL PERHITUNGAN LOGIKA FUZZY ---
Kejelasan Informasi     : 80
Kejelasan Persyaratan   : 70
Kemampuan Petugas       : 85
Ketersediaan Sarpras    : 90
--------------------------------------
Kepuasan Pelayanan yang Direkomendasikan: 339.56
```

Angka **339.56** menunjukkan bahwa tingkat kepuasan pelayanan berada di area **Puas menuju Sangat Puas**.

## Inti Logika Program

Kalau dijelaskan dengan bahasa yang lebih santai, alur program ini seperti ini:

1. Program menerima nilai dari empat aspek pelayanan.
2. Setiap nilai tidak langsung dianggap mutlak, tetapi dilihat kedekatannya dengan kategori tertentu.
3. Sistem lalu mencocokkan kombinasi kondisi tersebut ke rule yang sudah dibuat.
4. Dari semua rule itu, sistem menghitung satu nilai akhir sebagai rekomendasi kepuasan pelayanan.

Jadi program ini tidak sekadar menghitung angka biasa, tetapi mencoba membuat keputusan yang lebih fleksibel, mirip seperti pertimbangan manusia.

## Cara Menjalankan Program

Gunakan perintah berikut di terminal:

```bash
python Layanan.py
```

## Catatan Tambahan

- Visualisasi grafik sudah disiapkan di bagian bawah kode, tetapi masih dikomentari.
- Jika ingin menampilkan grafik fuzzy, pengguna perlu menambahkan `matplotlib` lalu membuka komentar pada bagian visualisasi.
- Nama kategori output `cukup Puas` pada kode masih memakai huruf kecil di awal. Program tetap berjalan, tetapi kalau ingin lebih rapi bisa diseragamkan menjadi `Cukup Puas`.

## Kesimpulan

Program `Layanan.py` adalah implementasi sederhana dari **sistem pendukung keputusan berbasis logika fuzzy** untuk menilai kualitas pelayanan. Empat aspek utama dijadikan input, lalu sistem mengolahnya dengan fungsi keanggotaan dan 81 aturan fuzzy untuk menghasilkan satu rekomendasi tingkat kepuasan pelayanan.

Dokumentasi ini dibuat agar isi kodenya lebih mudah dipahami, terutama buat pembaca yang baru belajar logika fuzzy.
