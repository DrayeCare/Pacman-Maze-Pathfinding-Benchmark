# Pac-Man Maze Pathfinding Benchmark: BFS vs A*

Proyek tugas besar mata kuliah **Pengantar Kecerdasan Artifisial**. Aplikasi ini merupakan simulasi pathfinding berbasis grid: pemain mengendalikan Pac-Man, sedangkan satu atau dua Ghost mencari rute menuju posisi Pac-Man menggunakan **Breadth-First Search (BFS)** atau **A* Search**.

Selain gameplay, aplikasi menyediakan mode duel BFS + A*, editor posisi awal dan biaya petak, visualisasi proses pencarian, perekaman input pemain, playback untuk membandingkan algoritma pada rekaman yang sama, serta ekspor hasil ke CSV.

## Gambaran proyek

- **Platform:** PC/Desktop
- **Bahasa:** Python
- **Library utama:** pygame-ce
- **Grid:** 21 × 21
- **Gerakan:** empat arah (atas, bawah, kiri, kanan), tanpa diagonal
- **Algoritma Ghost:** BFS dan A*
- **Jumlah maze:** tiga file JSON di folder `mazes/`
- **Tick rate simulasi:** 10 FPS
- **Jeda awal permainan:** 2 detik
- **Jeda gerak dasar Pac-Man dan Ghost:** 0,20 detik per petak

## Alur aplikasi

1. Aplikasi dibuka melalui menu utama.
2. Pengguna memilih **MANUAL**, **RECORD**, atau **PLAYBACK**.
3. Untuk MANUAL dan RECORD, pengguna memilih maze, algoritma, dan kondisi Pac-Man.
4. Sebelum gameplay, editor spawn ditampilkan untuk mengatur posisi Pac-Man, Ghost, Exit, dan biaya petak.
5. Setelah permainan atau playback selesai, hasil ditampilkan melalui halaman hasil yang sesuai dengan mode yang dijalankan.

## Fitur aplikasi

### Gameplay dan kondisi permainan

- Pac-Man dikendalikan pemain menggunakan WASD atau tombol panah. Pemetaan tombol dapat diubah melalui menu **SETTING**.
- Ghost bergerak otomatis mengejar posisi Pac-Man menggunakan algoritma yang dipilih.
- Kondisi permainan terdiri dari **Pac-Man Diam** dan **Pac-Man Bergerak**.
- Pada kondisi diam, Pac-Man tidak menerima pergerakan dari pemain sehingga target Ghost tetap pada posisi Pac-Man saat permainan dimulai.
- Pada kondisi bergerak, setiap kali Pac-Man berpindah petak, jalur Ghost dihitung ulang menuju posisi Pac-Man terbaru.
- Pac-Man menang ketika mencapai Exit. Pac-Man kalah ketika posisi salah satu Ghost sama dengan posisi Pac-Man.
- Terdapat jeda awal sebelum karakter mulai bergerak.
- Mode **BFS + A*** menjalankan dua Ghost dalam satu permainan. Keduanya dapat menggunakan titik spawn yang sama atau titik spawn terpisah.

### Maze

Ketiga maze menggunakan grid 21 × 21. Nilai `1` pada matriks grid menandakan dinding; nilai selain `1` dapat dilewati.

| Berkas | Nama maze |
|---|---|
| `maze1.json` | Maze 1: Sedikit Belokan |
| `maze2.json` | Maze 2: Banyak Belokan |
| `maze3.json` | Maze 3: Memiliki Jalan Buntu |

Setiap file JSON menyimpan nama maze, grid, koordinat `pacman_start`, koordinat `ghost_start`, dan Exit. Koordinat menggunakan format `[baris, kolom]` dengan indeks dimulai dari 0.

**Perbedaan koordinat JSON dan spawn gameplay:**
- Preview maze dan benchmark statis menggunakan koordinat yang tersimpan di JSON.
- Gameplay utama menentukan posisi melalui sistem spawn. Mode **AUTO** memilih posisi secara deterministik berdasarkan jarak jalur pada grid dan karakteristik persimpangan; mode **RANDOM** mencoba memilih posisi acak yang valid; mode **MANUAL** menggunakan koordinat yang diatur melalui editor.
- Karena itu, posisi awal pada gameplay tidak harus sama dengan koordinat `pacman_start` dan `ghost_start` di file maze.

### Editor spawn dan biaya petak

Editor ditampilkan sebelum gameplay. Pengguna dapat:
- Mengatur posisi Pac-Man, Ghost, dan Exit pada petak yang dapat dilewati.
- Memilih spawn otomatis atau acak, lalu mengubah posisi secara manual.
- Pada mode duel, memilih posisi Ghost BFS dan A* yang sama (**GABUNG**) atau terpisah (**PISAH**).
- Memberi biaya khusus pada petak (*cell cost*).

Biaya default setiap petak adalah 1. Biaya khusus dapat diatur pada nilai lebih tinggi. Nilai biaya memengaruhi jeda gerak karakter ketika memasuki petak tersebut.

Pengaturan spawn dan biaya disimpan secara lokal di `settings.json`. File tersebut dibuat atau diperbarui oleh aplikasi dan tidak wajib tersedia di repository.

**Perilaku biaya dalam pencarian:**
- **BFS** tetap memakai queue FIFO dan mencari jalur dengan jumlah langkah minimum. Parameter biaya tidak mengubah urutan eksplorasi BFS. Jika diminta, total biaya jalur BFS dihitung setelah jalur ditemukan.
- **A*** memasukkan biaya masuk ke petak tetangga ke dalam biaya aktual `g(n)`, kemudian menambahkan heuristik Manhattan.
- Biaya petak juga menjadi pengali jeda gerak Pac-Man dan Ghost.

Dengan demikian, ketika biaya khusus digunakan, BFS dan A* tidak sedang mengoptimalkan tujuan yang sama: BFS meminimalkan jumlah langkah, sedangkan A* meminimalkan total biaya petak. Untuk perbandingan jalur terpendek berdasarkan jumlah langkah, gunakan biaya seragam (semua petak bernilai 1).

### Visualisasi

Selama gameplay, aplikasi menampilkan:
- Maze dan karakter Pac-Man, Ghost, serta Exit.
- **Visited nodes**, yaitu simpul yang diekspansi pada pencarian terakhir.
- **Path**, yaitu jalur hasil pencarian yang sedang digunakan Ghost.
- Label dan warna algoritma pada mode duel.
- HUD berisi algoritma, kondisi permainan, jumlah simpul dieksplorasi, waktu pencarian, dan panjang jalur.
- Nilai biaya khusus pada petak yang diberi bobot.

Visited nodes dan path adalah dua informasi berbeda: visited menunjukkan area yang dieksplorasi algoritma, sedangkan path menunjukkan rute yang dipilih untuk menuju target.

## Algoritma pathfinding

### Breadth-First Search (BFS)

BFS menggunakan struktur data **queue (FIFO)**. Simpul dieksplorasi berdasarkan urutan kedalaman. Pada graf/grid dengan biaya langkah seragam, BFS menemukan jalur dengan jumlah langkah minimum.

Kompleksitas umum BFS pada graf:
- Waktu: `O(V + E)`
- Ruang: `O(V)`

Implementasi: `algoritma/bfs.py`.

### A* Search

A* menggunakan **priority queue (min-heap)** dan fungsi evaluasi:

```text
f(n) = g(n) + h(n)
```

- `g(n)`: biaya aktual dari titik awal menuju simpul `n`.
- `h(n)`: estimasi biaya dari simpul `n` menuju target.
- Heuristik: Manhattan Distance.

```text
h(n) = |baris_sekarang - baris_tujuan|
     + |kolom_sekarang - kolom_tujuan|
```

Manhattan Distance sesuai dengan gerakan empat arah tanpa diagonal. Pada implementasi ini, biaya minimum setiap langkah adalah 1 sehingga heuristik Manhattan tidak melebih-lebihkan biaya minimum menuju target.

Implementasi: `algoritma/astar.py`.

### Pencarian ulang jalur

Pada kondisi Pac-Man bergerak, setiap perpindahan Pac-Man memicu pencarian ulang untuk setiap Ghost. Titik awal pencarian adalah posisi Ghost saat itu dan targetnya adalah posisi Pac-Man terbaru. Pada kondisi Pac-Man diam, target tidak berubah karena Pac-Man tidak bergerak.

## Mode permainan dan eksperimen

### 1. Manual Mode

Menjalankan permainan biasa. Pemain mengendalikan Pac-Man secara langsung, sementara Ghost menggunakan BFS, A*, atau keduanya dalam mode duel. Hasil permainan dapat dilihat pada halaman INFO, termasuk statistik dan visualisasi jejak.

### 2. Record Mode

Record Mode merekam perintah input pemain. Perekaman dimulai otomatis saat permainan berjalan dan dapat dihentikan melalui tombol **STOP** atau tombol **ESC**. Dalam mode ini, kondisi permainan dipaksa menjadi **Pac-Man Bergerak**, karena sistem perekaman menangkap input arah pemain.

Rekaman menyimpan:
- Metadata rekaman dan versi schema.
- Tick rate simulasi.
- Event input `PRESS` dan `RELEASE`, termasuk arah, tick, dan urutan event.
- Kondisi awal, termasuk data maze, posisi Pac-Man, posisi Ghost, Exit, konfigurasi permainan, biaya petak, dan pengaturan spawn.

Rekaman menyimpan **perintah input**, bukan daftar koordinat perpindahan Pac-Man. Saat playback, event input dikirim melalui jalur input permainan yang sama sehingga pergerakan tetap diproses oleh sistem gerak dan collision game.

Setelah perekaman dihentikan, halaman ringkasan menyediakan fungsi **GANTI NAMA** untuk mengubah nama rekaman.

### 3. Playback Mode

Playback Mode menggunakan file rekaman yang sudah tersimpan. Pengguna memilih rekaman dan algoritma pertama yang akan dijalankan. Setelah playback pertama selesai, aplikasi menjalankan algoritma lainnya menggunakan rekaman yang sama.

Urutannya:
1. Pilih rekaman.
2. Pilih BFS atau A* sebagai algoritma pertama.
3. Aplikasi membangun ulang kondisi awal dari data rekaman.
4. Input rekaman diputar melalui sistem input dan update permainan.
5. Setelah satu algoritma selesai, algoritma lainnya dijalankan dari kondisi awal rekaman yang sama.
6. Hasil pasangan ditampilkan dan dapat diekspor ke CSV.

Playback mengabaikan input arah dari keyboard fisik agar tidak mencampuri input rekaman. Jika event terlambat diterapkan dibanding tick yang dijadwalkan, informasi tersebut dihitung sebagai desinkronisasi (*desync*).

Status playback:
- `ended`: permainan berakhir karena kondisi menang atau kalah.
- `completed`: seluruh input rekaman dan periode lanjutan playback selesai tanpa permainan berakhir lebih awal.
- `stopped`: playback dihentikan secara manual.

Hasil berstatus `stopped` tidak dimasukkan ke ekspor CSV sebagai hasil uji valid.

### Recording Manager

Menu **RECORDINGS** menampilkan daftar rekaman, metadata, dan status validitas file. Pengguna dapat menghapus satu rekaman atau menghapus semua rekaman yang valid. Penghapusan memerlukan konfirmasi. File yang rusak atau bukan rekaman valid dilewati, dan file yang sedang digunakan playback tidak dapat dihapus.

## Hasil dan ekspor data

Aplikasi memiliki beberapa jalur hasil yang berbeda.

### Hasil Manual / Duel

Setelah gameplay manual atau duel selesai, halaman INFO menampilkan kartu hasil yang berisi maze, kondisi, algoritma, status permainan, statistik pencarian, dan visualisasi jejak. Visualisasi jejak dapat diperbesar. Fitur ekspor pada halaman ini menyimpan data hasil ke CSV dan gambar jejak ke PNG.

### Hasil Playback

Setelah satu rekaman dijalankan dengan BFS dan A*, halaman hasil pasangan menampilkan hasil masing-masing algoritma. Tombol **EXPORT CSV** mengekspor seluruh hasil playback yang terkumpul dalam sesi ke satu file baru di folder `hasil_pengujian/`.

Nama file menggunakan timestamp, misalnya `hasil_pengujian_YYYYMMDD_HHMMSS.csv`. Format CSV menggunakan:
- Pemisah kolom titik koma (`;`).
- Desimal koma (`,`).
- Baris `sep=;` agar Excel dapat mengenali pemisah kolom.

Kolom hasil playback meliputi nomor uji, maze, urutan uji pada maze, nama rekaman, algoritma, status, pemenang, jumlah input diterapkan, tick, waktu pencarian, simpul dieksplorasi, panjang jalur, jumlah desync, dan posisi awal Pac-Man serta Ghost.

Satu rekaman yang diuji dengan kedua algoritma menghasilkan dua baris hasil. Nomor uji mengelompokkan pasangan BFS dan A* dari rekaman yang sama.

### Definisi metrik pencarian

Statistik Ghost dihitung dari pemanggilan pencarian jalur selama sesi:

| Metrik | Definisi implementasi |
|---|---|
| Search time (ms) | Rata-rata durasi satu pemanggilan pencarian, dikonversi ke milidetik |
| Nodes explored | Rata-rata jumlah simpul yang diekspansi per pemanggilan pencarian, ditampilkan sebagai bilangan bulat |
| Path length | Jumlah langkah pada jalur terakhir yang dihitung |

**Catatan interpretasi:** `search_time_ms` dan `nodes_explored` bukan total akumulasi sepanjang permainan. Keduanya merupakan rata-rata dari pemanggilan pencarian ulang. `path_length` menunjukkan jalur terakhir, bukan rata-rata panjang semua jalur. Durasi pencarian diukur menggunakan `time.perf_counter()`.

Karena Ghost menghitung ulang jalur ketika target berubah, jumlah pemanggilan pencarian dapat berbeda selama permainan. Metrik rata-rata tersebut perlu dibaca bersama konteks jumlah pencarian dan kondisi permainan.

## Benchmark statis melalui skrip

Skrip `pengujian/experiment.py` menjalankan satu pencarian BFS dan satu pencarian A* pada setiap maze. Titik awal diambil dari `ghost_start` dan tujuan diambil dari `pacman_start` pada file JSON. Skrip tidak menjalankan gameplay dan tidak merekam input pemain.

Jalankan dari root repository:

```bash
python -m pengujian.experiment
```

Skrip menghasilkan `results.csv` di direktori kerja dengan kolom algoritma, maze, panjang jalur, simpul dieksplorasi, dan waktu dalam detik. Ini merupakan benchmark pencarian statis, terpisah dari eksperimen Record–Playback. Setiap pasangan algoritma pada setiap maze hanya dijalankan satu kali per eksekusi skrip; hasil tersebut bukan rata-rata dari pengulangan.

## Struktur proyek

```text
.
├── algoritma/
│   ├── astar.py          # Implementasi A*
│   ├── bfs.py            # Implementasi BFS
│   ├── biaya.py          # Fungsi biaya petak
│   └── hasil.py          # Format keluaran algoritma
├── assets/
│   ├── audio/            # BGM
│   └── sprites/          # Sprite Pac-Man dan Ghost
├── core/
│   ├── audio.py          # Pengelolaan audio
│   ├── config.py         # Konfigurasi aplikasi, maze, dan simulasi
│   ├── game.py           # State, spawn, gerak, collision, dan gameplay
│   └── recorder.py       # Recording, playback, validasi, dan sesi eksperimen
├── mazes/
│   ├── maze1.json
│   ├── maze2.json
│   └── maze3.json
├── pengujian/
│   ├── experiment.py     # Benchmark statis BFS dan A*
│   └── ekspor.py         # Ekspor hasil Playback ke CSV
├── tampilan/             # Menu, editor, HUD, hasil, dan visualisasi
├── tests/                # Pengujian otomatis
├── main.py               # Entry point aplikasi
└── requirements.txt
```

## Instalasi dan menjalankan aplikasi

Disarankan menggunakan Python 3.10 atau lebih baru.

Buat virtual environment:

```bash
python -m venv .venv
```

Aktifkan virtual environment:

**Windows (PowerShell)**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux**

```bash
source .venv/bin/activate
```

Pasang dependensi dan jalankan aplikasi:

```bash
python -m pip install -r requirements.txt
python main.py
```

Dependensi utama adalah `pygame-ce>=2.5.8`. Modul pygame-ce tetap diimpor menggunakan nama `pygame`.

## Menjalankan pengujian otomatis

Pengujian otomatis berada di folder `tests/`. Cakupan yang terlihat pada test saat ini meliputi:
- Perekaman event input, urutan tick, dan validasi rekaman.
- Penyimpanan serta pemuatan rekaman.
- Playback melalui jalur input permainan.
- Penggunaan rekaman yang sama untuk BFS dan A*.
- Pengelolaan, penghapusan, dan penggantian nama rekaman.
- Beberapa regresi input, collision, render, dan alur mode.

Jalankan seluruh test dengan:

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

Test tersebut tidak dimaksudkan sebagai pengujian formal komparatif optimalitas BFS dan A* pada semua kemungkinan maze.

## File data lokal

- `settings.json`: pengaturan kontrol, spawn, dan biaya petak.
- `input_recordings/`: file JSON hasil Record Mode.
- `hasil_pengujian/`: hasil CSV Playback dan gambar hasil.
- `results.csv`: keluaran benchmark statis dari `pengujian/experiment.py`.

File data lokal dibuat saat diperlukan dan tidak wajib tersedia di repository untuk menjalankan aplikasi.

## Informasi akademik

- **Mata kuliah:** Pengantar Kecerdasan Artifisial
- **Program studi:** Informatika
- **Institusi:** Institut Teknologi Kalimantan
- **Kelompok:** 5-B

### Anggota kelompok

| NIM | Nama |
|---:|---|
| 11251064 | Anivah Mu'athiyah |
| 11251078 | Remarsya Fredericha |
| 11251086 | Andi Firaz Nadhir Baihaqi |
| 11251092 | Daniel Phillip Limbhoro |
| 11251094 | Huwaiza Ahmad Azfa |

---

Proyek akademik untuk mempelajari dan membandingkan pencarian jalur BFS dan A* pada simulasi permainan Pac-Man.
