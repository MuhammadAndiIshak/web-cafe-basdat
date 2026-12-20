# KoTemu - Web GIS Pemetaan Sebaran Kafe di Kota Palu (Citra Satelit)

**KoTemu** (Kopi & Temu Kota Palu) adalah sistem informasi geografis berbasis web interaktif untuk memetakan persebaran kafe dan kedai kopi di seluruh wilayah Kota Palu menggunakan **Peta Citra Satelit Resolusi Tinggi**. Proyek ini dikembangkan dengan menerapkan pendekatan **SDLC (Software Development Life Cycle) Model Waterfall**, memenuhi **3 Unsur Spasial Utama GIS (Point, Line, Polygon Batas Kota)**, dan terintegrasi dengan **Firebase Cloud Firestore** sebagai basis data terpusat.

📂 **Direktori Proyek:** `D:\Tugas dan Projeck kiyull\TUBES RPL dan GIS\RPL`

---

## Identitas Kelompok 3
* **Muhammad Andi Ishak** – F5512530105
* **Muhammad Zakiyullah** – F5512530107
* **Hylmi Afrah** – F5512520092
* **Bayu Jaladara** – F5512520097

## Link Website (Live Deployment)
https://muhammadandiishak.github.io/web-cafe-basdat/

**Dosen Pengampu:** Dr. Deny Wiria Nugraha, S.T., M.Eng.  
**Program Studi:** Teknik Informatika, Universitas Tadulako

---

## 🛰️ Fitur Peta Citra Satelit Kota Palu

- **Peta Dasar Utama:** Menggunakan **Citra Satelit Resolusi Tinggi** (Esri World Imagery + Hybrid Labels dan Google Satellite) yang memperlihatkan kondisi riil permukaan bumi, garis pantai Teluk Palu, kawasan pemukiman, dan topografi perbukitan Kota Palu secara nyata.
- **Batas Wilayah Resmi Kota Palu:** Poligon batas luar resmi Pemerintah Kota Palu (1.267 titik koordinat presisi) dengan garis kontras emas (*amber glow*) yang tidak menutupi kejelasan foto satelit di bawahnya.
- **Batas Kecamatan Dihapus:** Sesuai permintaan, poligon pembatas kecamatan telah dihapus agar tampilan visual citra satelit Kota Palu dan 30 titik kafe terlihat lebih bersih, luas, dan fokus.
- **30 Titik Kafe Lapangan:** Marker interaktif dengan foto asli hasil survei dari Bab 3 laporan.
- **Jaringan Jalan Utama & Navigasi (Line):** Menampilkan arteri jalan penghubung utama Kota Palu serta kalkulasi rute berkendara nyata menggunakan OSRM API.

---

## 🏗️ Penerapan Siklus SDLC Model Waterfall

Sesuai metodologi yang dirancang pada laporan:
1. **Analisis Kebutuhan (Requirements Analysis):** Mendata 30 titik rencana tabel koordinat kafe di Kota Palu (Bab 3 Laporan) beserta atribut non-spasial dan foto observasi.
2. **Perancangan Sistem & Basis Data (System & Database Design):** Merancang arsitektur Web GIS berbasis citra satelit dan struktur basis data **Firebase Cloud Firestore**.
3. **Implementasi (Implementation):** Membangun antarmuka menggunakan HTML5, CSS3 Coffee Theme, engine peta **Leaflet.js** dengan tile satelit resolusi tinggi, dan integrasi Firebase SDK.
4. **Pengujian (Testing & Verification):** Memvalidasi ketepatan 30 koordinat kafe di atas citra satelit Kota Palu serta menguji fitur filter dan rute jalan.
5. **Penerapan & Pemeliharaan (Deployment):** Aplikasi telah aktif terdeploy dan dapat diakses publik melalui tautan HTTPS.

---

## 📍 30 Titik Lokasi Kafe (Bab 3 Laporan)

| No | Nama Kafe | Latitude | Longitude | Kawasan / Alamat |
|---|---|---|---|---|
| 1 | BRKH TINOMBALA | -0.884131 | 119.872875 | Jl. Tinombala, Palu Timur |
| 2 | RENJANA | -0.865165 | 119.877363 | Jl. Pemuda / Tantowiyah, Palu Timur |
| 3 | KORIRU JUANDA | -0.897537 | 119.885908 | Jl. Ir. H. Juanda, Palu Selatan |
| 4 | TEXT JUANDA | -0.896805 | 119.877120 | Jl. Ir. H. Juanda, Palu Selatan |
| 5 | SEPERTIGA JUANDA | -0.896876 | 119.878733 | Jl. Ir. H. Juanda, Palu Selatan |
| 6 | SIN TONDO | -0.848909 | 119.891983 | Jl. RE Martadinata, Mantikulore |
| 7 | ITAKI SUPRAPTO | -0.885848 | 119.875478 | Jl. WR Supratman, Palu Barat |
| 8 | SENCO | -0.897264 | 119.880552 | Jl. Setia Budi, Palu Timur |
| 9 | SEPERTIGA IMAM BONJOL | -0.894684 | 119.856160 | Jl. Imam Bonjol, Palu Barat |
| 10 | KENNA | -0.897892 | 119.871042 | Jl. Wolter Monginsidi, Palu Selatan |
| 11 | SEARAH | -0.897482 | 119.869901 | Jl. Wolter Monginsidi, Palu Selatan |
| 12 | CIRCEL | -0.898326 | 119.872230 | Jl. Gatot Subroto, Palu Selatan |
| 13 | CAPTAIN COFFE | -0.896970 | 119.884620 | Jl. Ir. H. Juanda, Palu Selatan |
| 14 | KORIRU GAJAH MADA | -0.898279 | 119.863594 | Jl. Gajah Mada, Palu Barat |
| 15 | KOPI KENANGAN | -0.901903 | 119.858200 | Ground Floor Palu Grand Mall |
| 16 | KOMAR TONDO | -0.838652 | 119.883286 | Jl. Untad 1, Mantikulore |
| 17 | KOMAR ANOA | -0.911456 | 119.878361 | Jl. Anoa II, Palu Selatan |
| 18 | KOMAR GAJAH MADA | -0.897948 | 119.862778 | Jl. Gajah Mada, Palu Barat |
| 19 | ROW COFFE | -0.919854 | 119.864986 | Jl. I Gusti Ngurah Rai, Tatanga |
| 20 | ARUMI | -0.852748 | 119.907346 | Bukit Talise, Mantikulore |
| 21 | STQ SPACE CAFE | -0.871133 | 119.887797 | Hutan Kota Kaombona / STQ |
| 22 | KOMOKOPI? | -0.909082 | 119.875759 | Jl. Veteran / Anoa, Palu Selatan |
| 23 | NGOPIPES | -0.886804 | 119.872607 | Jl. Haji Hayun, Palu Timur |
| 24 | KOTA BARU COFFEE | -0.896961 | 119.874432 | Jl. Moh. Hatta, Palu Timur |
| 25 | KOPIIN | -0.899147 | 119.874345 | Jl. Kartini, Palu Timur |
| 26 | TOMORO COFFEE | -0.893264 | 119.855404 | Jl. Gajah Mada, Palu Barat |
| 27 | KOPI AROBI AHMAD YANI | -0.888489 | 119.872543 | Jl. Ahmad Yani, Palu Timur |
| 28 | RBLV COFFEE | -0.892008 | 119.877354 | Jl. Moh. Hatta, Palu Timur |
| 29 | KOPI AROBI SAMRAT | -0.882410 | 119.871889 | Jl. Sam Ratulangi, Palu Timur |
| 30 | KOPI SEGARRR | -0.871916 | 119.877393 | Jl. Suprapto, Palu Timur |

---

## 🚀 Cara Menjalankan

1. **Jalankan Secara Mandiri di Komputer:**
   - Cukup klik ganda file `index.html` untuk membuka langsung di browser.
   - Atau jalankan `npx serve .` di folder `D:\Tugas dan Projeck kiyull\TUBES RPL dan GIS\RPL`.
2. **Sinkronisasi Firebase:**
   - Buka aplikasi -> Klik badge **"Database: Local / Firebase"** di navbar -> Klik **"Mulai Sinkronisasi ke Firebase"**.
