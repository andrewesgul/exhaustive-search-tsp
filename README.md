# Exhaustive Search — Travelling Salesperson Problem

Aplikasi web interaktif untuk memvisualisasikan algoritma **Exhaustive Search (Brute Force)** pada **Travelling Salesperson Problem (TSP)** menggunakan OpenStreetMap.

## Fitur
- Peta interaktif dari OpenStreetMap menggunakan Leaflet.
- Tambah lokasi dengan klik peta atau pencarian nama tempat (Nominatim).
- Titik pertama (A) menjadi titik awal dan akhir.
- Exhaustive Search menguji seluruh permutasi urutan kunjungan.
- Matriks jarak jalan dihitung dengan OSRM Table API.
- Animasi kandidat, best route sementara, progress, log, pause, step, reset, dan pengaturan kecepatan.
- Jika OSRM tidak tersedia, aplikasi memberi notifikasi dan menggunakan jarak garis lurus Haversine sebagai fallback.

## Menjalankan
Tidak memerlukan proses build atau instalasi.

1. Buka repository di GitHub.
2. Masuk ke **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch **main**, folder **/(root)**, lalu klik **Save**.
5. Tunggu proses deployment, lalu buka URL GitHub Pages yang ditampilkan GitHub.

Alternatif lokal: buka `index.html` melalui browser. Untuk menghindari batasan browser pada beberapa konfigurasi, jalankan server lokal, misalnya:
```bash
python3 -m http.server 8000
```
Lalu buka http://localhost:8000.

## Cara menggunakan
1. Gunakan contoh lokasi yang sudah tersedia, atau hapus dan tambahkan lokasi sendiri.
2. Tambahkan minimal 3 titik dan maksimal 9 titik.
3. Klik **Mulai Exhaustive Search**.
4. Amati urutan rute yang diuji, jarak kandidat, dan best route sementara.
5. Gunakan Pause, Step, dan Reset untuk mengendalikan simulasi.

## Cara kerja algoritma
Dengan titik A ditetapkan sebagai titik awal/akhir, algoritma membangkitkan semua permutasi titik selain A.

Untuk n titik, jumlah rute yang diperiksa:
`(n - 1)!`

Contoh: 5 titik menghasilkan `4! = 24` kemungkinan rute. Setiap kandidat dihitung sebagai perjalanan pulang-pergi, misalnya `A → C → B → D → E → A`.

Kompleksitas waktu faktorial `O((n-1)!)`, sehingga jumlah lokasi dibatasi untuk menjaga animasi tetap praktis.

## Teknologi & layanan
- [OpenStreetMap](https://www.openstreetmap.org/) — peta dasar.
- [Leaflet](https://leafletjs.com/) — peta interaktif.
- [Nominatim](https://nominatim.org/) — pencarian lokasi.
- [OSRM](https://project-osrm.org/) — matriks jarak dan geometri rute jalan.

**Catatan layanan publik:** endpoint demo OSRM dan Nominatim memiliki kebijakan penggunaan dan batas kapasitas. Aplikasi ini ditujukan untuk pembelajaran/demonstrasi, bukan penggunaan produksi atau permintaan berskala besar. Jika OSRM gagal, aplikasi menampilkan peringatan bahwa perhitungan beralih ke Haversine (jarak garis lurus). Peta © OpenStreetMap contributors.

## GitHub Pages
URL yang diharapkan: https://andrewesgul.github.io/exhaustive-search-tsp/
