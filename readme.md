# Pac-Man Maze Pathfinding Benchmark: BFS vs A*

Proyek tugas besar mata kuliah **Pengantar Kecerdasan Artifisial**. Aplikasi ini merupakan simulasi pathfinding berbasis grid: pemain mengendalikan Pac-Man, sedangkan Ghost mencari rute menuju posisi Pac-Man menggunakan **Breadth-First Search (BFS)** atau **A* Search**. Aplikasi juga menyediakan mode duel, perekaman input, playback, visualisasi proses pencarian, dan ekspor hasil pengujian.

## Gambaran proyek

- **Platform:** PC/Desktop
- **Bahasa:** Python
- **Library:** pygame-ce
- **Ukuran grid bawaan:** 21 × 21
- **Gerakan:** empat arah (atas, bawah, kiri, kanan), tanpa diagonal
- **Algoritma Ghost:** BFS dan A*
- **Peta:** tiga maze JSON di folder `mazes/`

## Fitur aplikasi

### Gameplay

- Pac-Man dikendalikan pemain menggunakan WASD atau tombol panah.
- Ghost bergerak otomatis mengejar posisi Pac-Man.
- Kondisi permainan dapat dipilih sebagai **Pac-Man Diam** atau **Pac-Man Bergerak**.
- Kondisi menang terjadi ketika Pac-Man mencapai Exit. Kondisi kalah terjadi ketika Ghost menempati petak Pac-Man.
- Ada jeda awal sebelum karakter mulai bergerak.
- Mode **BFS + A*** menjalankan dua Ghost dalam satu maze. Posisi awal kedua Ghost dapat digabung atau dipisah.

### Pilihan maze

Peta dibaca dari berkas JSON dan masing-masing menggunakan matriks grid: nilai `1` adalah dinding, sedangkan nilai selain `1` dapat dilewati.

| Berkas | Nama pada konfigurasi | Karakteristik sesuai nama peta |
|---|---|---|
| `maze1.json` | Maze 1: Sedikit Belokan | Labirin dengan relatif sedikit belokan |
| `maze2.json` | Maze 2: Banyak Belokan | Labirin dengan banyak belokan |
| `maze3.json` | Maze 3: Memiliki Jalan Buntu | Labirin yang memiliki lorong buntu |

Setiap berkas maze menyimpan grid, posisi awal Pac-Man, posisi awal Ghost, dan Exit. Posisi dalam grid menggunakan format `[baris, kolom]` dengan indeks dimulai dari 0.

### Editor posisi awal dan biaya petak

Sebelum gameplay, editor memungkinkan pengguna mengatur posisi Pac-Man, Ghost, dan Exit pada petak yang dapat dilewati. Posisi dapat diatur secara otomatis, acak, atau manual melalui editor. Pada mode duel, Ghost BFS dan A* dapat menggunakan satu posisi bersama atau dua posisi terpisah.

Editor juga menyediakan fitur biaya petak (*cell cost*). Petak tanpa nilai khusus memiliki biaya 1; petak yang diberi nilai biaya lebih tinggi memerlukan waktu gerak lebih lama. Pengaturan posisi dan biaya disimpan di `settings.json`.

**Perilaku biaya pada algoritma perlu dibedakan:**
- **BFS** tetap menggunakan pencarian tanpa bobot untuk menemukan jalur dengan jumlah langkah paling sedikit. Argumen biaya tidak mengubah urutan pencarian BFS.
- **A*** memasukkan biaya petak tujuan ke dalam biaya aktual `g(n)`, lalu menambahkan heuristik Manhattan.
- Biaya petak juga memengaruhi jeda gerak Pac-Man dan Ghost.

Karena BFS dan A* memperlakukan biaya petak secara berbeda, eksperimen yang bertujuan membandingkan keduanya berdasarkan jalur terpendek dalam jumlah langkah sebaiknya menggunakan biaya seragam (semua petak bernilai 1). Jika biaya khusus digunakan, interpretasi hasil harus memperhitungkan perbedaan objektif pencarian tersebut.

### Visualisasi pencarian

Selama permainan, aplikasi menampilkan:
- **Area eksplorasi (*visited nodes*):** petak yang diekspansi oleh algoritma pada pencarian terakhir.
- **Jalur solusi (*path*):** rute hasil pencarian yang digunakan Ghost untuk bergerak.
- **Identitas algoritma:** label dan warna berbeda untuk Ghost BFS dan A* pada mode duel.
- **HUD:** statistik pencarian Ghost.

### Mode manual, record, dan playback

Mode dipilih dari menu sebelum permainan dibuat.

1. **Manual** menjalankan gameplay biasa tanpa merekam input.
2. **Record** merekam perintah arah pemain. Perekaman dimulai otomatis saat sesi berjalan dan dapat dihentikan melalui tombol STOP atau ESC. Rekaman disimpan sebagai file JSON di folder `input_recordings/`.
3. **Playback** memuat rekaman yang sudah tersimpan. Pengguna memilih algoritma pertama yang dijalankan; setelah playback pertama selesai, aplikasi menjalankan algoritma lainnya menggunakan rekaman dan kondisi awal yang sama.

Rekaman menyimpan metadata, versi skema, tick rate, daftar event input `PRESS`/`RELEASE`, serta kondisi awal eksperimen. Kondisi awal mencakup data maze, posisi karakter, Exit, pengaturan spawn, biaya petak, konfigurasi gerak, dan informasi pendukung playback. Playback mengirim ulang perintah input melalui jalur input permainan, bukan memindahkan Pac-Man secara langsung ke koordinat hasil rekaman.

Fitur **Recording Manager** dapat menampilkan, mengganti nama, menghapus satu, atau menghapus seluruh rekaman yang valid. File yang sedang digunakan playback tidak dapat dihapus melalui manager.

### Hasil playback dan ekspor CSV

Setelah pasangan playback dijalankan, layar hasil menampilkan perbandingan BFS dan A*, termasuk status, jumlah input yang diterapkan, tick, statistik pencarian, dan informasi desinkronisasi. Hasil dapat dilihat sebagai angka atau visualisasi jejak permainan.

Tombol **EXPORT CSV** mengekspor hasil playback ke file baru di folder `hasil_pengujian/`. Nama file menggunakan timestamp. File menggunakan pemisah kolom titik koma dan format desimal koma agar lebih mudah dibuka di Excel dengan pengaturan regional Indonesia. Hasil playback yang dihentikan manual (status `stopped`) tidak dimasukkan sebagai hasil uji valid.

Kolom ekspor meliputi nomor uji, maze, urutan uji pada maze, nama rekaman, algoritma, status, pemenang, jumlah input, tick, waktu pencarian, simpul yang dieksplorasi, panjang jalur, jumlah desinkronisasi, dan posisi awal.

## Algoritma pathfinding

### Breadth-First Search (BFS)

BFS menggunakan struktur data **queue (FIFO)**. Simpul dieksplorasi berdasarkan urutan kedalaman, sehingga pada grid dengan biaya langkah seragam BFS menemukan jalur dengan jumlah langkah minimum.

Kompleksitas umum BFS pada graf adalah:

- Waktu: `O(V + E)`
- Ruang: `O(V)`

Implementasi berada di `algoritma/bfs.py`.

### A* Search

A* menggunakan **priority queue (min-heap)** dan fungsi evaluasi:

```text
f(n) = g(n) + h(n)
```

- `g(n)` adalah biaya aktual dari titik awal menuju simpul `n`.
- `h(n)` adalah estimasi biaya dari simpul `n` menuju target.
- Heuristik yang digunakan adalah Manhattan Distance:

```text
h(n) = |baris_sekarang - baris_tujuan|
     + |kolom_sekarang - kolom_tujuan|
```

Heuristik Manhattan sesuai dengan gerakan empat arah tanpa diagonal. Implementasi berada di `algoritma/astar.py`.

### Perencanaan jalur dinamis

Pada kondisi Pac-Man bergerak, setiap kali Pac-Man berpindah petak, aplikasi menghitung ulang jalur Ghost dari posisi Ghost saat itu menuju posisi Pac-Man terbaru. Dengan demikian, target pencarian dapat berubah selama permainan. Pada kondisi Pac-Man diam, target tetap berada pada posisi awalnya.

## Definisi metrik

Statistik Ghost dihitung dari pemanggilan pencarian jalur yang dilakukan selama sesi:

| Metrik | Makna pada implementasi |
|---|---|
| Search time (ms) | Rata-rata durasi satu pemanggilan pencarian, dikonversi ke milidetik |
| Nodes explored | Rata-rata jumlah simpul yang diekspansi dalam satu pemanggilan pencarian |
| Path length | Jumlah langkah pada jalur pencarian terakhir |

**Catatan:** nilai `search_time_ms` dan `nodes_explored` pada HUD/hasil playback bukan total akumulasi sepanjang permainan. Keduanya merupakan rata-rata per pencarian ulang. `path_length` merupakan panjang jalur terakhir yang dihitung. Pengukuran waktu menggunakan `time.perf_counter()` pada fungsi algoritma.

## Dua jalur pengujian yang tersedia

### 1. Pengujian playback melalui aplikasi

Alur yang direkomendasikan untuk membandingkan perilaku Ghost pada input pemain yang sama:

1. Pilih **Record Mode** dan mainkan Pac-Man.
2. Hentikan rekaman untuk menyimpan input dan kondisi awal.
3. Buka **Playback Mode**, pilih rekaman, lalu pilih BFS atau A* sebagai algoritma pertama.
4. Aplikasi menjalankan algoritma yang dipilih, kemudian menjalankan algoritma lainnya dengan rekaman yang sama.
5. Tinjau hasil pasangan dan ekspor CSV.

Setiap playback membangun ulang kondisi awal dari data rekaman. Perbandingan berpasangan ini dimaksudkan agar kedua algoritma menerima urutan input pemain yang sama.

### 2. Benchmark statis melalui skrip

Skrip `pengujian/experiment.py` menjalankan BFS dan A* pada tiga maze menggunakan koordinat `ghost_start` sebagai titik awal dan `pacman_start` sebagai tujuan. Skrip menulis satu hasil per algoritma per maze ke `results.csv` di direktori kerja.

Jalankan dengan:

```bash
python -m pengujian.experiment
```

Skrip ini merupakan benchmark pencarian statis terpisah dari sistem Record/Playback. Skrip melakukan satu pemanggilan BFS dan satu pemanggilan A* untuk setiap maze, sehingga hasil satu kali jalan tidak boleh dianggap sebagai rata-rata dari banyak pengulangan.

## Struktur proyek

```text
.
├── algoritma/
│   ├── astar.py          # Implementasi A*
│   ├── bfs.py            # Implementasi BFS
│   ├── biaya.py          # Pembacaan biaya petak
│   └── hasil.py          # Format keluaran algoritma
├── assets/
│   ├── audio/            # Audio/BGM opsional
│   └── sprites/          # Sprite karakter
├── core/
│   ├── audio.py          # Pengelolaan audio
│   ├── config.py         # Konfigurasi aplikasi dan maze
│   ├── game.py           # State dan mekanika permainan
│   └── recorder.py       # Recording, playback, dan sesi eksperimen
├── mazes/
│   ├── maze1.json
│   ├── maze2.json
│   └── maze3.json
├── pengujian/
│   ├── experiment.py     # Benchmark statis
│   └── ekspor.py         # Ekspor hasil playback ke CSV
├── tampilan/             # Menu, HUD, editor, playback, dan visualisasi
├── tests/                # Pengujian otomatis
├── main.py               # Entry point aplikasi
└── requirements.txt
```

## Instalasi dan menjalankan aplikasi

Disarankan menggunakan Python 3.10 atau lebih baru.

```bash
python -m venv .venv
```

Aktifkan virtual environment:

**Windows**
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

Aplikasi menggunakan pygame-ce. Modulnya tetap diimpor melalui nama `pygame`.

## Menjalankan pengujian otomatis

Pengujian otomatis berada di folder `tests/` dan menggunakan SDL dummy driver agar pengujian tidak memerlukan jendela permainan normal.

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

## File data lokal

- `settings.json` menyimpan pengaturan kontrol, spawn, dan biaya petak.
- `input_recordings/` menyimpan rekaman input pemain.
- `hasil_pengujian/` menyimpan CSV hasil playback.
- `results.csv` adalah keluaran benchmark statis.

Sebagian file data tersebut merupakan hasil penggunaan aplikasi dan tidak harus tersedia di repository agar aplikasi dapat dijalankan. Folder atau file akan dibuat saat diperlukan.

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

Proyek akademik untuk membandingkan algoritma pencarian jalur BFS dan A* pada simulasi permainan Pac-Man.
