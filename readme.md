# 👾 Pac-Man: AI Pathfinding Benchmark (BFS vs A*)

[![Academic Project](https://img.shields.io/badge/Project-Academic%20Assignment-blue.svg)](#informasi-tim--proyek)
[![Python](https://img.shields.io/badge/Language-Python-3776AB.svg?logo=python&logoColor=white)](#instalasi-dan-menjalankan-aplikasi)
[![Game Library](https://img.shields.io/badge/Library-pygame--ce-00A86B.svg)](#gambaran-proyek)
[![Institution](https://img.shields.io/badge/Institution-ITK%20Informatika-orange.svg)](#informasi-tim--proyek)

Proyek tugas besar mata kuliah **Pengantar Kecerdasan Artifisial**, Institut Teknologi Kalimantan. Aplikasi ini merupakan simulasi *pathfinding* berbasis grid: pemain mengendalikan Pac-Man, sedangkan satu atau dua Ghost mencari rute menuju posisi Pac-Man menggunakan **Breadth-First Search (BFS)** atau **A* Search**.

Selain gameplay, aplikasi menyediakan mode duel BFS + A*, editor posisi awal dan biaya petak, visualisasi proses pencarian, perekaman input pemain, playback untuk membandingkan algoritma pada rekaman yang sama, serta ekspor hasil ke CSV.

---

## 📋 Informasi Tim & Proyek

| Informasi | Detail |
|---|---|
| **Mata Kuliah** | Pengantar Kecerdasan Artifisial |
| **Program Studi** | Informatika |
| **Institusi** | Institut Teknologi Kalimantan |
| **Kelompok** | 5-B |
| **Platform** | PC / Desktop |
| **Bahasa** | Python |
| **Library** | pygame-ce |

### Kelompok 5-B

| NIM | Nama Anggota |
| :---: | :--- |
| `11251064` | Anivah Mu'athiyah |
| `11251078` | Remarsya Fredericha |
| `11251086` | Andi Firaz Nadhir Baihaqi |
| `11251092` | Daniel Phillip Limbhoro |
| `11251094` | Huwaiza Ahmad Azfa |

---

## 📌 Ringkasan Eksekutif

- **Judul Proyek:** Analisis Perbandingan Kinerja Algoritma Breadth-First Search (BFS) dan A* pada AI Pengejar dalam Permainan Pac-Man.
- **Genre:** 2D Grid-Based Arcade / Pathfinding Simulation.
- **Ukuran Grid:** 21 × 21.
- **Algoritma:** BFS (*Uninformed Search*) dan A* (*Informed Search*).
- **Lingkungan:** Tiga maze dengan karakteristik geometri berbeda.
- **Tujuan:** Mengamati perilaku pencarian dan kinerja algoritma Ghost pada target statis maupun dinamis.

### 🔄 Core Loop Permainan

```mermaid
flowchart TD
    A[Menu Utama] --> B{Pilih Mode}
    B --> C[Manual]
    B --> D[Record]
    B --> E[Playback]
    C --> F[Pilih Maze, Algoritma, Kondisi]
    D --> F
    F --> G[Atur Spawn dan Biaya Petak]
    G --> H[Pac-Man dan Ghost Memulai Permainan]
    H --> I[Ghost Menghitung Jalur dengan BFS / A*]
    I --> J{Kondisi Akhir?}
    J -->|Pac-Man mencapai Exit| K[MENANG]
    J -->|Ghost menangkap Pac-Man| L[KALAH]
    E --> M[Pilih Rekaman dan Algoritma]
    M --> N[Playback Input Rekaman]
    N --> O[Jalankan Algoritma Pembanding]
    O --> P[Hasil Perbandingan dan Ekspor CSV]
```

---

## 🎮 Aturan & Mekanisme Permainan

### 1. Karakter & Entitas

- **Pac-Man (Player):**
  - Dikendalikan menggunakan keyboard (tombol panah / WASD).
  - Bergerak empat arah: atas, bawah, kiri, dan kanan.
  - Misi: mencapai titik keluar (*Exit*) sebelum tertangkap Ghost.
- **Ghost (AI Character):**
  - Bergerak otomatis mengejar posisi Pac-Man.
  - Menggunakan BFS atau A* sesuai algoritma yang dipilih.
  - Pada mode duel, dua Ghost menjalankan BFS dan A* dalam satu permainan.

### 2. Aturan Dasar

1. Karakter tidak dapat menembus dinding.
2. Gerakan dilakukan pada grid empat arah, tanpa diagonal.
3. **Menang:** Pac-Man mencapai Exit.
4. **Kalah:** Ghost menempati petak yang sama dengan Pac-Man.
5. Permainan memiliki jeda awal sebelum karakter bergerak.

### 3. Mode Duel BFS + A*

Mode duel menjalankan dua Ghost sekaligus:
- Ghost BFS ditandai warna biru.
- Ghost A* ditandai warna oranye.
- Posisi awal dapat diatur **GABUNG** (titik awal sama) atau **PISAH** (titik awal berbeda).
- Pergerakan dan jalur masing-masing Ghost dihitung menggunakan algoritmanya sendiri.

### 4. Pengaturan Spawn

Sebelum permainan dimulai, pengguna dapat mengatur posisi Pac-Man, Ghost, dan Exit melalui editor spawn. Tersedia tiga pendekatan:

| Mode | Perilaku |
|---|---|
| **AUTO** | Menentukan posisi secara deterministik berdasarkan jarak jalur dan karakteristik persimpangan. |
| **RANDOM** | Mencoba memilih posisi acak yang valid. |
| **MANUAL** | Menggunakan posisi yang dipilih pengguna melalui editor. |

Koordinat maze menggunakan format `[baris, kolom]` dengan indeks dimulai dari 0. Posisi harus berada pada petak yang dapat dilewati.

**Catatan:** Preview maze dan benchmark statis menggunakan koordinat `pacman_start` dan `ghost_start` pada file JSON. Gameplay utama menggunakan sistem spawn, sehingga posisi awal permainan tidak harus sama dengan koordinat bawaan maze.

### 5. Biaya (*Cell Cost*) per Petak

Editor spawn juga menyediakan pengaturan biaya khusus pada petak.

- Biaya default setiap petak adalah **1**.
- Petak tertentu dapat diberi biaya lebih tinggi.
- Biaya memengaruhi jeda gerak ketika karakter memasuki petak tersebut.
- Pengaturan disimpan secara lokal pada `settings.json`.

**Perilaku biaya dalam pencarian:**

| Algoritma | Penggunaan biaya |
|---|---|
| **BFS** | Tetap menggunakan queue FIFO dan mencari jalur dengan jumlah langkah minimum. Biaya tidak mengubah urutan eksplorasi; total biaya jalur dapat dihitung setelah jalur ditemukan. |
| **A*** | Biaya masuk petak tetangga ditambahkan ke biaya aktual `g(n)`, kemudian digabungkan dengan heuristik Manhattan. |

Ketika biaya khusus digunakan, BFS dan A* tidak mengoptimalkan tujuan yang sama: BFS meminimalkan jumlah langkah, sedangkan A* meminimalkan total biaya petak. Untuk perbandingan jalur terpendek berdasarkan jumlah langkah, gunakan biaya seragam.

### 6. Legenda Visual Pencarian

- **Biru (Visited / Explored Nodes):** simpul yang diekspansi algoritma selama pencarian.
- **Kuning (Path):** jalur hasil pencarian yang digunakan Ghost menuju target.
- **Biaya Petak:** angka yang menunjukkan nilai biaya khusus pada petak.

*Visited nodes* dan *path* merupakan informasi berbeda. Area eksplorasi menunjukkan simpul yang diperiksa, sedangkan path menunjukkan rute solusi yang dipilih.

---

## 🗺️ Desain Labirin (Maze Design)

Aplikasi menyediakan tiga maze berukuran 21 × 21 untuk memberikan variasi bentuk lingkungan pengujian.

| Level | Karakteristik Geometri | Tujuan Pengamatan |
|---|---|---|
| **Maze 1: Sedikit Belokan** | Area relatif terbuka dengan hambatan lebih sederhana. | Mengamati pencarian pada jalur yang relatif langsung. |
| **Maze 2: Banyak Belokan** | Koridor lebih padat dan berkelok. | Mengamati eksplorasi pada jalur dengan banyak perubahan arah. |
| **Maze 3: Jalan Buntu** | Memiliki lorong-lorong buntu (*dead ends*). | Mengamati perilaku eksplorasi ketika terdapat cabang yang tidak menuju target. |

File maze berada di folder `mazes/`:
- `maze1.json`
- `maze2.json`
- `maze3.json`

---

## 🤖 Spesifikasi Agen AI & Kerangka PEAS

Agen Ghost dapat dijelaskan menggunakan kerangka **PEAS** (*Performance Measure, Environment, Actuators, Sensors*).

| Komponen | Implementasi |
|---|---|
| **Performance Measure** | Search time, nodes explored, path length, dan hasil permainan. |
| **Environment** | Grid maze, dinding, Exit, Pac-Man, dan Ghost. |
| **Actuators** | Pergerakan Ghost ke empat arah pada grid. |
| **Sensors** | Posisi Ghost, posisi Pac-Man, dan representasi grid maze. |

### Alur Agen AI

```mermaid
flowchart TD
    A[Sensor: Posisi Ghost, Pac-Man, dan Grid] --> B[Algoritma BFS atau A*]
    B --> C[Hasil Pencarian: Visited Nodes dan Path]
    C --> D[Ghost Bergerak Mengikuti Path]
    D --> E{Pac-Man Berpindah?}
    E -->|Ya| B
    E -->|Tidak| F[Melanjutkan Pergerakan]
    F --> E
```

---

## 🧠 Algoritma Pathfinding

### 1. Breadth-First Search (BFS) — Uninformed Search

- **Prinsip:** Mengeksplorasi simpul berdasarkan tingkat kedalaman (*level by level*).
- **Struktur Data:** Queue (FIFO).
- **Karakteristik:** Pada graf dengan biaya langkah seragam, BFS menemukan jalur dengan jumlah langkah minimum.
- **Kompleksitas umum:** Waktu `O(V + E)`, ruang `O(V)`.

Implementasi: `algoritma/bfs.py`.

### 2. A* Search — Informed Search

A* memilih simpul berdasarkan fungsi evaluasi:

```text
f(n) = g(n) + h(n)
```

- `g(n)`: biaya aktual dari titik awal menuju simpul `n`.
- `h(n)`: estimasi biaya dari simpul `n` menuju target.
- **Struktur Data:** Priority Queue / Min-Heap.
- **Heuristik:** Manhattan Distance.

```text
h(n) = |baris_sekarang - baris_tujuan|
     + |kolom_sekarang - kolom_tujuan|
```

Manhattan Distance sesuai dengan pergerakan empat arah tanpa diagonal. Dengan biaya minimum setiap langkah sebesar 1, heuristik ini tidak melebih-lebihkan biaya minimum menuju target.

Implementasi: `algoritma/astar.py`.

### 3. Dynamic Path Planning

Pada kondisi Pac-Man bergerak, Ghost menghitung ulang jalur setiap kali Pac-Man berpindah petak. Titik awal pencarian adalah posisi Ghost saat itu, sedangkan targetnya adalah posisi Pac-Man terbaru.

Pada kondisi Pac-Man diam, target Ghost tidak berubah karena Pac-Man tidak menerima pergerakan pemain.

---

## 🎥 Mode Permainan & Eksperimen

### 1. Manual Mode

Gameplay langsung. Pemain mengendalikan Pac-Man, sementara Ghost menggunakan BFS, A*, atau keduanya pada mode duel. Halaman INFO menampilkan hasil permainan dan visualisasi jejak pencarian.

### 2. Record Mode

Record Mode merekam **perintah input pemain**, bukan daftar koordinat perpindahan.

- Kondisi Pac-Man dipaksa menjadi **Bergerak**.
- Perekaman dimulai otomatis saat permainan berjalan.
- Perekaman dapat dihentikan melalui tombol **STOP** atau **ESC**.
- Event input disimpan sebagai `PRESS` dan `RELEASE`, disertai tick dan urutan event.
- Rekaman menyimpan kondisi awal, data maze, posisi karakter, Exit, biaya petak, konfigurasi permainan, dan metadata.

Saat playback, event input dikirim melalui jalur input permainan yang sama. Pergerakan dan collision tetap diproses oleh sistem game, bukan dengan teleportasi koordinat.

Setelah perekaman dihentikan, halaman ringkasan menyediakan fungsi **GANTI NAMA**.

### 3. Playback Mode

Playback digunakan untuk membandingkan BFS dan A* dengan input pemain yang sama.

1. Pilih file rekaman.
2. Pilih BFS atau A* sebagai algoritma pertama.
3. Aplikasi membangun ulang kondisi awal dari rekaman.
4. Input diputar melalui sistem input dan update permainan.
5. Setelah run pertama selesai, algoritma pembanding dijalankan dari kondisi awal rekaman yang sama.
6. Hasil pasangan ditampilkan dan dapat diekspor ke CSV.

Playback mengabaikan input arah dari keyboard fisik agar tidak mencampuri input rekaman.

**Status Playback:**

| Status | Arti |
|---|---|
| `ended` | Permainan berakhir karena kondisi menang atau kalah. |
| `completed` | Seluruh input rekaman dan periode lanjutan playback selesai tanpa permainan berakhir lebih awal. |
| `stopped` | Playback dihentikan secara manual. |

Hasil berstatus `stopped` tidak dimasukkan ke ekspor CSV sebagai hasil uji valid. Event yang terlambat diterapkan dibanding tick yang dijadwalkan dihitung sebagai desinkronisasi (*desync*).

### 4. Recording Manager

Menu **RECORDINGS** menampilkan daftar rekaman, metadata, dan status validitas file. Pengguna dapat menghapus satu rekaman atau seluruh rekaman valid melalui konfirmasi. File rusak atau bukan rekaman valid dilewati, dan file yang sedang digunakan playback tidak dapat dihapus.

---

## 📊 Hasil & Parameter Pengujian

Aplikasi memiliki beberapa jalur hasil yang perlu dibedakan.

### 1. Hasil Manual / Duel

Halaman INFO menampilkan maze, kondisi, algoritma, status permainan, statistik pencarian, dan visualisasi jejak. Hasil dapat diekspor ke CSV dan gambar jejak ke PNG.

### 2. Hasil Playback

Halaman hasil pasangan menampilkan hasil BFS dan A* dari rekaman yang sama. Tombol **EXPORT CSV** mengekspor hasil playback yang terkumpul dalam sesi ke folder `hasil_pengujian/`.

Nama file menggunakan timestamp, misalnya:

```text
hasil_pengujian_YYYYMMDD_HHMMSS.csv
```

Format ekspor menggunakan:
- Pemisah kolom titik koma (`;`).
- Desimal koma (`,`).
- Baris `sep=;` agar dapat dibaca dengan baik oleh Excel.

Data mencakup nomor uji, maze, urutan uji, nama rekaman, algoritma, status, pemenang, jumlah input diterapkan, tick, waktu pencarian, simpul dieksplorasi, panjang jalur, desync, dan posisi awal karakter.

### 3. Definisi Metrik

| Metrik | Definisi Implementasi |
|---|---|
| **Search Time (ms)** | Rata-rata durasi satu pemanggilan pencarian, dikonversi ke milidetik. |
| **Nodes Explored** | Rata-rata jumlah simpul yang diekspansi per pemanggilan pencarian, ditampilkan sebagai bilangan bulat. |
| **Path Length** | Jumlah langkah pada jalur terakhir yang dihitung. |

> [!IMPORTANT]
> `search_time_ms` dan `nodes_explored` merupakan nilai rata-rata per pemanggilan pencarian ulang, bukan total akumulasi sepanjang permainan. `path_length` menunjukkan jalur terakhir, bukan rata-rata panjang seluruh jalur. Ghost dapat melakukan pencarian ulang ketika Pac-Man berpindah, sehingga jumlah pencarian perlu dipertimbangkan saat membaca hasil.

### 4. Benchmark Statis

Skrip `pengujian/experiment.py` menjalankan satu pencarian BFS dan satu pencarian A* pada setiap maze. Titik awal menggunakan `ghost_start` dan target menggunakan `pacman_start` dari file JSON.

Benchmark ini:
- Tidak menjalankan gameplay.
- Tidak menggunakan input recording.
- Menghasilkan `results.csv` di direktori kerja.
- Mencatat algoritma, maze, panjang jalur, simpul dieksplorasi, dan waktu dalam detik.
- Menjalankan satu pasangan pencarian per maze pada setiap eksekusi skrip.

Jalankan dari root repository:

```bash
python -m pengujian.experiment
```

Benchmark statis berbeda dari eksperimen Record–Playback. Hasilnya tidak boleh dianggap sebagai rata-rata dari pengulangan.

---

## 🧪 Pengujian Otomatis

Pengujian otomatis berada di folder `tests/`. Cakupan test yang tersedia meliputi:
- Perekaman event input, urutan tick, dan validasi rekaman.
- Penyimpanan serta pemuatan rekaman.
- Playback melalui jalur input permainan.
- Penggunaan rekaman yang sama untuk BFS dan A*.
- Pengelolaan, penghapusan, dan penggantian nama rekaman.
- Beberapa regresi input, collision, render, dan alur mode.

Jalankan seluruh test:

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

Test tersebut tidak dimaksudkan sebagai pengujian formal komparatif optimalitas BFS dan A* pada semua kemungkinan maze.

---

## 🧱 Struktur Proyek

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
│   ├── config.py         # Konfigurasi aplikasi
│   ├── game.py           # State, spawn, gerak, collision, gameplay
│   └── recorder.py       # Recording, playback, validasi, sesi eksperimen
├── mazes/
│   ├── maze1.json
│   ├── maze2.json
│   └── maze3.json
├── pengujian/
│   ├── experiment.py     # Benchmark statis BFS dan A*
│   └── ekspor.py         # Ekspor hasil Playback ke CSV
├── tampilan/             # Menu, editor, HUD, hasil, visualisasi
├── tests/                # Pengujian otomatis
├── main.py               # Entry point aplikasi
└── requirements.txt
```

---

## ⚙️ Instalasi & Menjalankan Aplikasi

Disarankan menggunakan Python 3.10 atau lebih baru.

### 1. Clone Repository

```bash
git clone https://github.com/DrayeCare/Pacman-Maze-Pathfinding-Benchmark.git
cd Pacman-Maze-Pathfinding-Benchmark
```

### 2. Buat Virtual Environment

```bash
python -m venv .venv
```

### 3. Aktifkan Virtual Environment

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux:**

```bash
source .venv/bin/activate
```

### 4. Instal Dependensi & Jalankan

```bash
python -m pip install -r requirements.txt
python main.py
```

Dependensi utama adalah `pygame-ce>=2.5.8`. Library pygame-ce tetap diimpor menggunakan nama modul `pygame`.

---

## 📁 File Data Lokal

| File / Folder | Fungsi |
|---|---|
| `settings.json` | Pengaturan kontrol, spawn, dan biaya petak. |
| `input_recordings/` | File JSON hasil Record Mode. |
| `hasil_pengujian/` | Hasil CSV Playback dan gambar hasil. |
| `results.csv` | Keluaran benchmark statis dari `pengujian/experiment.py`. |

File data lokal dibuat saat diperlukan dan tidak wajib tersedia di repository untuk menjalankan aplikasi.

---

## 📄 Lisensi & Informasi Akademik

Proyek akademik untuk mata kuliah **Pengantar Kecerdasan Artifisial (2026)**, Program Studi Informatika, Institut Teknologi Kalimantan.

---

<p align="center">
  <b>Pac-Man Maze Pathfinding Benchmark</b><br>
  <sub>Comparing BFS and A* in a dynamic grid-based pursuit simulation.</sub>
</p>
