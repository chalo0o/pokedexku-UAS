# Pokédexku

Aplikasi Pokédex berbasis Flutter yang mengambil data secara dinamis dari **PokéAPI**, dikembangkan sebagai kelanjutan tugas UTS menjadi aplikasi UAS dengan fitur pohon evolusi, tantangan kuis interaktif, penyimpanan skor lokal, dan notifikasi.

## Deskripsi
Pokédexku menyajikan daftar Pokémon lengkap beserta gambar official artwork, tipe, kemampuan, ukuran, dan statistik dasar secara dinamis melalui permintaan HTTP ke PokéAPI. Pada pengembangan UAS, aplikasi diperluas menjadi empat tab utama dengan menambahkan penelusuran rantai evolusi dan kuis tebak evolusi interaktif.

## Fitur Utama
- **Beranda**: kotak pencarian, pintasan 18 tipe Pokémon, "Pilihan Hari Ini" (8 Pokémon acak), Pokémon Populer, fakta Pokémon, serta fitur tarik untuk memuat ulang (*pull to refresh*).
- **Daftar Pokédex**: grid Pokémon dengan paginasi 20 data per halaman dan pemuatan otomatis saat layar digulir.
- **Filter Tipe & Pencarian**: menyaring Pokémon berdasarkan tipe atau mencari berdasarkan nama dan nomor Pokédex.
- **Detail Pokémon**: gambar official artwork, nomor Pokédex, deskripsi species, tipe, tinggi, berat, pengalaman dasar, kemampuan, dan bar statistik dasar.
- **Penanganan Kondisi Data**: tampilan *loading*, *success*, dan *error* lengkap dengan tombol "Coba Lagi".

## Fitur dan Halaman Baru (UAS)
1. **Halaman Evolusi (`EvolutionPage`)**
   - Tab ketiga pada navigasi utama yang terintegrasi dengan halaman lainnya.
   - Menerima input nama atau nomor Pokémon untuk mengambil data dari endpoint `/pokemon-species/{id}` dan `/evolution-chain/{id}`.
   - Menampilkan rantai evolusi beserta artwork, nomor Pokédex, nama, tipe, genus, dan deskripsi (*flavor text*), termasuk Pokémon tanpa evolusi maupun evolusi bercabang (seperti Eevee).
2. **Halaman Tantangan / Kuis (`QuizPage`)**
   - Tab keempat yang menyajikan soal kuis *"Siapa evolusi berikutnya dari ...?"* dengan empat pilihan unik dari PokéAPI.
   - **Feedback Interaktif**: warna opsi jawaban (hijau untuk jawaban benar, merah untuk jawaban salah yang dipilih), animasi sprite jawaban (*fade + scale*), meter streak 5 titik, dan lanjut otomatis dalam 2 detik (atau lebih cepat melalui tombol "Soal berikutnya").
3. **Penyimpanan Lokal (`GameStorage`)**
   - Menyimpan skor sesi, skor terbaik, streak, streak terbaik, dan preferensi notifikasi secara persisten menggunakan `shared_preferences`.
4. **Notifikasi Lokal (`NotificationService`)**
   - Pengingat harian terjadwal pukul 19.00 waktu perangkat menggunakan `zonedSchedule` serta notifikasi hasil jawaban kuis (dengan `SnackBar` sebagai *fallback* bila izin ditolak).

## Teknologi dan Package
- **Flutter & Dart** (SDK `^3.13.2`)
- `http` (`^1.2.0`): permintaan HTTP GET ke PokéAPI
- `google_fonts` (`^6.2.1`): font Poppins
- `url_launcher` (`^6.3.0`): membuka tautan atribusi PokéAPI
- `shared_preferences` (`^2.5.3`): penyimpanan skor, streak, dan preferensi notifikasi secara lokal
- `flutter_local_notifications` (`^19.0.0`): notifikasi lokal hasil kuis dan pengingat harian pukul 19.00
- `timezone` (`^0.10.0`): dukungan zona waktu lokal untuk penjadwalan notifikasi

## Sumber Data
- API: https://pokeapi.co/api/v2/ ([PokéAPI](https://pokeapi.co))
- Gambar: repositori sprites PokéAPI di GitHub
- Pokémon dan nama karakternya adalah merek dagang Nintendo. Aplikasi ini dibuat untuk keperluan pembelajaran.

## Struktur Folder
```text
lib/
├── main.dart                      # Titik masuk, inisialisasi storage & notifikasi, 4 tab BottomNavigationBar
├── models/                        # PokemonSummary, PokemonPage, PokemonDetail, EvolutionNode, EvolutionChainInfo
├── services/                      # PokemonApiService, EvolutionApiService, QuizEngine, GameStorage, NotificationService
├── pages/                         # home_page, list_page, detail_page, evolution_page, quiz_page
├── widgets/                       # pokemon_card, pokemon_image, type_badge, evolution_node_card, loading_view, error_view, dll.
└── utils/                         # constants, formatters, launcher
```

## Langkah Menjalankan Aplikasi
1. Pastikan Flutter SDK sudah terpasang dan jalankan `flutter doctor`.
2. Clone repositori ini:
   ```bash
   git clone https://github.com/chalo0o/pokedexku.git
   cd pokedexku
   ```
3. Unduh dependensi:
   ```bash
   flutter pub get
   ```
4. Jalankan aplikasi pada emulator atau perangkat Android dengan koneksi internet:
   ```bash
   flutter run
   ```
5. (Opsional) Jalankan analisis dan pengujian otomatis:
   ```bash
   flutter analyze
   flutter test
   ```
