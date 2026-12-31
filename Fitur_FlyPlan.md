# Ringkasan Keseluruhan Fitur: AeroPlan ID

**AeroPlan ID** adalah aplikasi web *single-file* (HTML, CSS/Tailwind, JavaScript) untuk merencanakan jalur terbang (*flight path planning*) misi fotogrametri dan pemetaan drone secara interaktif di atas peta satelit.

---

## 1. Antarmuka & Pengalaman Pengguna (UI/UX)
* **Konsep Desain *Liquid Glass*:** Efek *glassmorphism* modern dengan *backdrop blur*, kilau tepi halus, serta bayangan berlapis.
* **4 Pilihan Tema (Tersimpan Otomatis di `localStorage`):**
  1. **Ocean** *(default)* — biru samudra & krem hangat.
  2. **Aurora** — hijau zamrud & sian modern.
  3. **Sunset** — ungu senja & oranye koral.
  4. **Midnight** — obsidian gelap & abu-abu perak.
* **Peta Dasar Multi-Layer:** Mendukung **Google Satellite** *(default)*, **Google Hybrid**, **Google Roadmap**, dan **OpenStreetMap**.
* **HUD Ringkasan Misi *Floating*:** Bilah ringkas di bagian atas peta yang menampilkan **Luas Area**, **Jarak Terbang**, **Estimasi Waktu**, **Jumlah Foto**, dan **Kebutuhan Baterai** secara *real-time* (tetap terlihat meski sidebar disembunyikan).
* **Pencarian Lokasi Cepat:** Mendukung pencarian nama desa/tempat (via *Nominatim API*) maupun *paste* langsung koordinat `lat, lng`.
* **Kotak Petunjuk (*Map Hint*) Ringkas:** Satu baris di pojok kiri bawah dengan tombol tutup (**×**) agar tidak mengganggu area peta.
* **Responsif & Mobile-Friendly:** Sidebar dapat dibuka/tutup dengan mulus (`invalidateSize()` otomatis).

---

## 2. 5 Tipe Misi Fotogrametri
1. **2D Grid (Mapping):** Jalur pemetaan paralel (*lawnmower*) di dalam poligon AOI dengan pengaturan *Front/Side Overlap* dan *Heading*.
2. **Oblique (3D Cross-Grid):** Jalur silang $90^\circ$ dengan sudut gimbal miring ($-45^\circ$) untuk pemodelan 3D.
3. **Corridor (Multi-Pass):** Menggambar garis tengah jalan, sungai, atau saluran lengkap dengan **poligon pita area *buffer*** dan jalur terbang paralel bolak-balik (*multi-pass*) yang otomatis menyesuaikan **Lebar Area Koridor** dan *Side Overlap*.
4. **Orbit 3D:** Jalur melingkar mengelilingi satu titik *Point of Interest* (POI) dengan pengaturan radius dan jumlah titik foto.
5. **Panorama $360^\circ$:** Titik pemotretan panorama dengan pengaturan jumlah foto per putaran dan jumlah *layer* gimbal.

---

## 3. Kalkulasi Fotogrametri & Visualisasi Kamera
* **Preset Kamera Drone:** Mendukung **DJI Mini 5 Pro**, **DJI Mavic Mini**, **DJI Mini 4 Pro**, **DJI Air 3**, dan **DJI Mavic 3E** dengan perhitungan otomatis **GSD (cm/px)**.
* **Footprint Kamera Terotasi:** Kotak cakupan pemotretan di atas peta menggunakan `L.polygon()` yang ikut berputar persis mengikuti **Sudut Jalur (*Heading*)** untuk akurasi *front/side overlap*.
* **Timer / Interval Pengambilan Foto:**
  * Mode **Otomatis** — dihitung dari *front overlap*, kecepatan, dan tinggi terbang (AGL).
  * Mode **Manual** — tentukan detik interval sendiri beserta informasi *overlap* aktualnya.
* **Seluruh Titik Foto Merata:** Seluruh titik pemotretan dirender merata di sepanjang jalur terbang tanpa pemotongan batas.

---

## 4. Perencanaan Lapangan, Keselamatan & Utilitas
* **Home Point (Takeoff / Landing) & Kalkulasi RTH:** Tombol **Set H** untuk menempatkan marker **H** (dapat digeser di peta). Jarak pergi–pulang (*Takeoff & RTH*) otomatis dihitung ke dalam total jarak, waktu, dan baterai.
* **Multi-Baterai Auto-Split:** Jika misi membutuhkan lebih dari 1 baterai, jalur otomatis dibagi menjadi beberapa sesi dengan **warna berbeda di peta** beserta tombol **Ekspor KMZ & CSV per Sesi**.
* **Analisis Elevasi Tanah (DEM) & Grafik Profil:** Mengambil data ketinggian tanah via *Open-Elevation API*, menampilkan **Min / Maks / Rata-rata / Relief**, serta **grafik *cross-section* SVG** yang membandingkan kontur tanah dengan jalur terbang drone (**+AGL**).
* **Peringatan Angin / Weather Check:** Menarik data cuaca *real-time* dari **Open-Meteo API** (gratis tanpa API key) untuk menampilkan kecepatan angin ($m/s$ & $km/j$), *gust*, arah angin, suhu, serta status keamanan terbang (**Aman Terbang**, **Waspada**, atau **Berbahaya**).
* **Overlay Referensi (Batas Lahan / Desa):** Memuat file `.kml`, `.geojson`, atau `.json` sebagai garis batas referensi tanpa mengganggu misi aktif.
* **Edit Titik Interaktif:**
  * Geser (*drag*) titik *vertex* putih / POI / Home Point secara langsung di peta.
  * **Undo (`Ctrl+Z`)** untuk membatalkan titik terakhir.
  * **Klik kanan pada titik putih** untuk menghapus titik tertentu.

---

## 5. Simulator, Penyimpanan & Ekspor / Integrasi DJI RC
* **Simulator Penerbangan Live (60 FPS):** Animasi halus berbasis `requestAnimationFrame` dengan interpolasi posisi, rotasi hidung drone mengikuti *bearing*, telemetri langsung, serta kontrol **Putar / Jeda / Reset**.
* **Proyek Tersimpan (`localStorage`):** Simpan, muat ulang, dan hapus rencana misi langsung di browser.
* **Impor Misi:** Membaca file `.kml`, `.geojson`, atau `.json` ke peta (mendukung impor ulang file yang sama).
* **Ekspor Misi (Multi-Format):**
  * **KMZ** (DJI Fly / WPML)
  * **CSV** (Litchi)
  * **KML** (Dronelink)
  * **GeoJSON**
* **Kirim ke DJI RC (USB):** Menggunakan *File System Access API* (`showDirectoryPicker`) pada Chrome/Edge desktop untuk membuka folder `Android/data/dji.go.v5/files/waypoint` dan mengganti (*replace*) file `.kmz` misi yang dipilih.

---

## 6. Tumpukan Teknologi (*Tech Stack*)
| Komponen | Teknologi / Pustaka |
| :--- | :--- |
| **Struktur & Desain** | HTML5, CSS3 Variables, Tailwind CSS (CDN) |
| **Peta & Geospasial** | Leaflet.js `1.9.4`, Google Tile Layers, OSM |
| **Ikon** | Lucide Icons |
| **Kompresi KMZ** | JSZip `3.10.1` |
| **API Eksternal Gratis** | Nominatim (Geocoding), Open-Elevation (DEM), Open-Meteo (Cuaca/Angin) |
| **Penyimpanan & File** | Web `localStorage`, File System Access API (`showDirectoryPicker`) |