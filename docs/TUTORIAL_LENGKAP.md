# Tutorial Lengkap SKAKMAT (dengan tangkapan layar)

Satu dokumen dari nol sampai paham: cara memakai aplikasi langkah demi langkah dengan screenshot, lalu cara
TOPSIS dan Borda menghitung keputusan dengan angka nyata dari ronde yang sama yang tampil di screenshot.

Dokumen terkait: [PANDUAN_PENGGUNA.md](PANDUAN_PENGGUNA.md) (menyalakan server), [ALGORITMA.md](ALGORITMA.md)
(ringkasan rumus), [PENJELASAN_KODE.md](PENJELASAN_KODE.md) (kode).

---

## Bagian A. Memakai aplikasi

### A1. Header dan menu

![Header dengan menu terbuka](gambar/v2/08_menu_navbar.jpg)

Kiri atas: logo raja catur, **SKAKMAT**, dan kepanjangannya (Sistem Kolaborasi Analis untuk Keputusan Melangkah
Antar Tim). Logo dan nama bisa ditekan untuk kembali ke halaman utama: lobi bila kamu tidak sedang bertanding, atau
halaman pertandinganmu bila kamu masih anggota sebuah pertandingan.

Kanan atas: identitas akun (inisial, nama, gaya main, penanda Ketua) dan tombol **Menu**. Isi menu menyesuaikan halaman:

| Di halaman | Isi Menu |
|---|---|
| Lobi | Keluar dari akun |
| Pertandingan | Segarkan, Permainan baru, Keluar dari pertandingan, Keluar dari akun |

Menu tertutup saat kamu menekan di luar menu atau tombol Esc.

### A2. Masuk atau daftar

![Halaman masuk](gambar/v2/01_masuk.jpg)

Isi nama pengguna dan kata sandi. Akun demo: `anggota1`, `anggota2`, `anggota3`, kata sandi `test123`.

![Form daftar akun baru](gambar/v2/02_daftar.jpg)

**Daftar akun baru**: nama pengguna 3 sampai 20 karakter (huruf kecil, angka, garis bawah), nama tampilan, kata sandi
minimal 6 karakter. Setelah mendaftar kamu langsung masuk.

### A3. Lobi

![Lobi](gambar/v2/03_lobi.jpg)

Tiga kartu:

| Kartu | Fungsi |
|---|---|
| Buat pertandingan | Nama, **Visibilitas** (Publik: tampil di lobi, Privat: hanya lewat kode), gaya mainmu. Pembuat menjadi **Ketua**. |
| Gabung dengan kode | Kode 5 karakter dan gaya main. Satu-satunya cara masuk pertandingan privat. |
| Pertandingan publik | Daftar pertandingan yang berlangsung: kode, Ketua, anggota, jumlah pemain, gaya yang masih kosong, tombol Gabung. Diperbarui tiap 4 detik. |

![Pertandingan publik di lobi](gambar/v2/04_lobi_daftar_publik.jpg)

Maksimal 3 pemain per pertandingan, satu pemain hanya di satu pertandingan, tiap pemain gaya berbeda.

### A4. Halaman pertandingan

![Halaman pertandingan di posisi awal](gambar/v2/05_pertandingan_awal.jpg)

Papan di kiri, panel status di kanan. Setiap permainan baru dimulai dari **posisi awal catur biasa**. Panel memuat:

- **Kepala**: nama pertandingan, label Publik/Privat, kode, jumlah pemain.
- **Usulan Anda**: langkah yang kamu usulkan dan statusnya (belum ada, terkirim, terkunci).
- **Anggota tim**: bar progres (misalnya 2/3 usulan) dan status Terkirim/Menunggu tiap anggota.
- **Riwayat langkah**: tabel Giliran, Putih, Hitam; baris terbaru ditandai.
- **Tombol Ketua**: Jalankan konsensus dan Kembali ke giliran sebelumnya.

### A5. Mengusulkan langkah

![Memilih pion e2](gambar/v2/06_pilih_bidak.jpg)

1. Tekan bidak putih; petak tujuan yang sah ditandai titik.
2. Tekan petak tujuan (atau seret bidak). Usulan terkirim.
3. Usulan masih bisa diganti sampai penilaian selesai; usulan anggota lain disembunyikan sampai semua mengusulkan.
4. Keyboard: Tab ke bidak, Enter, Tab ke petak tujuan, Enter, Esc untuk batal.

Gambar berikutnya memakai ronde contoh di pembukaan Giuoco Piano (sama dengan Bagian B), dengan usulan
A2 Seimbang **d3**, A3 Bertahan **O-O**, A1 Menyerang (Ketua) **d4**.

![Dua dari tiga anggota sudah mengusulkan](gambar/v2/11_menunggu_usulan.jpg)

### A6. Penilaian individual

![Inisial pengusul di papan](gambar/v2/12_semua_terkirim_penanda.jpg)

Begitu usulan terakhir masuk, usulan dikunci dan penilaian dibuat otomatis. Inisial pengusul (A1/A2/A3) muncul di
petak tujuan setiap usulan.

![Kartu penilaian individual](gambar/v2/13_penilaian_c1_c5.jpg)

Kartu **Penilaian individual**: matriks C1 sampai C5 dari mesin (C5 berwarna khusus karena cost) dan satu tabel TOPSIS
per anggota (D+, D−, V, peringkat) dengan bobot gaya masing-masing.

### A7. Konsensus oleh Ketua

![Tombol konsensus](gambar/v2/15_tombol_konsensus.jpg)

Tombol **Jalankan konsensus (voting Borda)** ada di bawah Riwayat langkah, hanya di akun Ketua.

![Anggota menunggu Ketua](gambar/v2/14_anggota_menunggu_ketua.jpg)

Anggota lain melihat "Penilaian selesai. Menunggu Ketua menjalankan konsensus." Server menolak konsensus dari anggota
biasa dengan HTTP 403.

### A8. Hasil penilaian

![Hasil penilaian bagian atas](gambar/v2/17a_hasil_atas.jpg)

Bagian atas: langkah terpilih dan balasan lawan, kalimat siapa memilih apa, usulan anggota, matriks kriteria,
TOPSIS per anggota.

![Voting Borda](gambar/v2/17b_borda.jpg)

Bagian bawah: tabel Borda (d4 4,3194, d3 3,7491, O-O 1,0693), aturan seri, grafik batang sumbangan poin tiap anggota
dengan rincian hitungan (bobot peringkat × V). **Putar ulang** memutar ulang animasinya.

### A9. Ronde berikutnya

![Ronde 2](gambar/v2/16_ronde2_riwayat_kembali.jpg)

Langkah pemenang dimainkan dengan animasi bidak bergeser, Stockfish membalas, dan ronde berikutnya terbuka. Riwayat
bertambah satu baris. Semua anggota melihat papan yang sama:

![Anggota lain melihat hasil](gambar/v2/18_anggota_melihat_hasil.jpg)

### A10. Kembali ke giliran sebelumnya

![Tombol kembali](gambar/v2/19_tombol_kembali.jpg)

Mulai giliran kedua, Ketua punya tombol **Kembali ke giliran sebelumnya**. Setelah konfirmasi, giliran berjalan dibuang
dan giliran sebelumnya dibuka lagi tanpa konsensus, penilaian, dan usulan.

![Setelah kembali](gambar/v2/20_setelah_kembali.jpg)

### A11. Keluar dan bergabung lagi

Pilih **Keluar dari pertandingan** di Menu untuk kembali ke lobi; pertandingan tetap berjalan untuk yang lain. Bila
Ketua keluar, anggota yang bergabung paling awal menjadi Ketua. Bila semua keluar, logout, atau diam 2 menit,
pertandingan **berakhir otomatis**.

### A12. Tampilan di ponsel

| Lobi | Pertandingan |
|---|---|
| ![Lobi di ponsel](gambar/v2/09_hp_lobi.jpg) | ![Pertandingan di ponsel](gambar/v2/10_hp_pertandingan.jpg) |

Tata letak menyesuaikan layar mulai lebar 320 piksel tanpa geser ke samping; kepanjangan nama disembunyikan agar
header tetap satu baris.

---

## Bagian B. Cara menghitung: TOPSIS dan Borda dengan angka nyata

Contoh di bawah adalah ronde 1 pada screenshot (posisi Giuoco Piano). Tiga anggota mengusulkan:
**Anggota 2 (Seimbang): d3**, **Anggota 3 (Bertahan): O-O**, **Anggota 1 (Menyerang): d4**.

### B1. Matriks keputusan (diukur mesin)

| Alternatif | C1 Keamanan raja | C2 Keamanan material | C3 Pusat papan | C4 Peluang serangan | C5 Risiko balik (cost) |
|---|---|---|---|---|---|
| d3 | 3,00 | 3,00 | 3,00 | 3,51 | 1,50 |
| O-O | 4,17 | 2,08 | 2,51 | 3,25 | 2,43 |
| d4 | 3,64 | 2,08 | 3,92 | 3,91 | 1,98 |

Angka ini sama dengan tabel di gambar A5. Cara tiap kriteria diukur ada di [ALGORITMA.md](ALGORITMA.md) bagian 3.

### B2. Bobot tiap gaya main

| Gaya | C1 | C2 | C3 | C4 | C5 |
|---|---|---|---|---|---|
| Menyerang | 20 | 15 | 20 | 30 | 15 |
| Seimbang | 25 | 20 | 20 | 20 | 15 |
| Bertahan | 30 | 30 | 15 | 10 | 15 |

Jumlah bobot tiap gaya 100, sehingga bobot pecahan `w = bobot / 100`. Bobot inilah satu-satunya hal yang
membuat peringkat tiap anggota berbeda.

### B3. TOPSIS langkah demi langkah (contoh gaya Seimbang)

**Langkah 1: normalisasi vektor.** Tiap kolom dibagi akar jumlah kuadrat kolomnya:
`r = x / √(Σ x²)`.

Contoh C1: `√(3,00² + 4,17² + 3,64²) = √(9,00 + 17,39 + 13,25) = √39,64 = 6,296`.
Jadi r(d3) = 3,00/6,296 = **0,4765**, r(O-O) = **0,6623**, r(d4) = **0,5782**.

**Langkah 2: kalikan bobot.** `y = w × r`. Contoh C1 gaya Seimbang (w = 0,25):
y(d3) = 0,1191, y(O-O) = 0,1656, y(d4) = 0,1446.

**Langkah 3: solusi ideal positif (A+) dan negatif (A−).** Untuk kriteria *benefit* A+ = nilai terbesar kolom,
A− = terkecil. Untuk *cost* (C5) dibalik: A+ = terkecil, A− = terbesar.

| | C1 | C2 | C3 | C4 | C5 |
|---|---|---|---|---|---|
| A+ | 0,1656 | 0,1428 | 0,1416 | 0,1266 | 0,0647 |
| A− | 0,1191 | 0,0990 | 0,0907 | 0,1052 | 0,1049 |

**Langkah 4: jarak ke ideal.** `D+ = √Σ (y − A+)²`, `D− = √Σ (y − A−)²`.

| Alternatif | D+ | D− |
|---|---|---|
| d3 | 0,0586 | 0,0626 |
| O-O | 0,0811 | 0,0465 |
| d4 | 0,0528 | 0,0638 |

**Langkah 5: skor preferensi.** `V = D− / (D+ + D−)`. Makin dekat ke ideal, makin besar.

- d3: 0,0626 / (0,0586 + 0,0626) = **0,5165**
- O-O: 0,0465 / (0,0811 + 0,0465) = **0,3642**
- d4: 0,0638 / (0,0528 + 0,0638) = **0,5471**

**Langkah 6: peringkat.** d4 (1), d3 (2), O-O (3). Selisih digit terakhir dengan layar muncul karena aplikasi
memakai nilai C tanpa pembulatan.

### B4. Hasil TOPSIS ketiga anggota

Langkah B3 diulang untuk tiap gaya (hanya bobotnya yang berbeda):

| Alternatif | V Menyerang | Peringkat | V Seimbang | Peringkat | V Bertahan | Peringkat |
|---|---|---|---|---|---|---|
| d3 | 0,5134 | 2 | 0,5179 | 2 | 0,5621 | **1** |
| O-O | 0,3172 | 3 | 0,3624 | 3 | 0,3896 | 3 |
| d4 | 0,6108 | **1** | 0,5473 | **1** | 0,4226 | 2 |

Gaya Bertahan memilih d3 karena bobot keamanan raja dan materi (C1, C2) besar; gaya Menyerang memilih d4
karena bobot peluang serangan (C4) besar. Inilah **penilaian individual** (screenshot A5 dan A7).

### B5. Voting Borda

Peringkat 1, 2, 3 diberi bobot Borda 3, 2, 1 (`n − peringkat + 1`). Poin = jumlah (bobot Borda × V) dari ketiga
anggota. Nilai Borda = poin / total poin.

| Alternatif | Perhitungan poin | Poin | Nilai | Peringkat |
|---|---|---|---|---|
| d4 | 3×0,6108 + 3×0,5473 + 2×0,4226 | 4,3194 | 0,4727 | **1** |
| d3 | 2×0,5134 + 2×0,5179 + 3×0,5621 | 3,7491 | 0,4103 | 2 |
| O-O | 1×0,3172 + 1×0,3624 + 1×0,3896 | 1,0693 | 0,1170 | 3 |

Total poin = 9,1378. **d4 menang** walau satu anggota memilih d3, karena dua anggota memberinya peringkat 1
dengan V yang tinggi. Angka ini cocok dengan screenshot A7 (4,3194 / 3,7491 / 1,0693). Setelah itu d4
dimainkan dan Stockfish membalas.

### B6. Bila nilai Borda sama (seri)

Berturut-turut: (1) usulan yang didukung lebih banyak anggota, (2) jumlah peringkat TOPSIS lebih kecil,
(3) usulan yang masuk lebih dulu. Jadi hasilnya selalu pasti, tidak acak.

### B7. Kenapa dua metode, bukan satu

- **TOPSIS saja** hanya memberi satu sudut pandang (satu set bobot).
- Karena tiap anggota punya gaya berbeda, ada **tiga peringkat** yang bisa tidak sepakat.
- **Borda** menggabungkannya memakai *kekuatan* preferensi (nilai V), bukan sekadar menghitung suara.
- Pada 4997 matriks acak, pemenang Borda berbeda dari pemenang TOPSIS satu gaya pada 49 kasus (`test_gdss.py`):
  penggabungan memang bisa mengubah keputusan.

### B8. Giliran lawan

Lawan tidak memakai TOPSIS. Stockfish kedalaman 10 memilih balasan seperti catur biasa. Bila Stockfish tidak
terpasang, dipakai aturan cadangan: ambil skakmat bila ada, kalau tidak tangkapan paling menguntungkan, kalau
tidak langkah pertama menurut urutan UCI.

---

## Bagian C. Bukti bahwa hitungannya benar

| Bukti | Hasil |
|---|---|
| `test_gdss.py` | TOPSIS dicocokkan dengan NumPy pada 200 matriks acak, tiga profil gaya |
| `test_e2e.py` (113) | Borda dari server dihitung ulang di luar server, selisih di bawah 1e-12; semua aturan lobi dan Ketua |
| `test_mesin.py` (48) | C1 sampai C5 deterministik dan arahnya benar (rokade lebih aman, d4 menguasai pusat) |
| Uji browser | seluruh alur pada Bagian A dijalankan dan difoto |

```powershell
.venv\Scripts\python test_gdss.py
.venv\Scripts\python test_mesin.py
.venv\Scripts\python test_e2e.py
```
