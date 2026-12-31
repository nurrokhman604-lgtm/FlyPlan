# FlyPlan — Perencana Jalur Terbang Fotogrametri

**FlyPlan** adalah aplikasi web *single-file* (`index.html`) berbasis HTML, CSS/Tailwind, dan JavaScript untuk merencanakan jalur terbang (*flight path planning*) misi fotogrametri dan pemetaan drone secara interaktif di atas peta satelit.

---

## ✨ Ringkasan Update Terbaru (Tahap 1–6)

1. **Tombol GPS Lokasi Saya (*Locate Me*)**
   * Tombol **GPS** di bar atas peta untuk mengarahkan peta langsung ke koordinat posisi Anda berdiri (`zoom 17`) lengkap dengan penanda biru dan akurasi meter.
2. **Backup & Restore Semua Proyek (`.json`)**
   * Tombol **Backup** mengunduh seluruh daftar proyek dari `localStorage` ke file `FlyPlan_Backup_Projects.json`.
   * Tombol **Restore** memuat ulang file backup tersebut agar mudah dipindahkan antara laptop dan ponsel.
3. **Peringatan Otomatis Jalur Menabrak NFZ (*Collision Check*)**
   * Otomatis mendeteksi jika ada segmen jalur terbang yang melintasi radius lingkaran merah **No-Fly Zone (NFZ)**.
   * Memunculkan peringatan merah **`⚠ NFZ!`** secara *real-time* di HUD atas peta dan panel NFZ di sidebar.
4. **Estimasi Kebutuhan Penyimpanan SD Card (MB / GB)**
   * Menghitung perkiraan total ukuran file JPG berdasarkan jumlah foto dan resolusi megapiksel drone yang dipilih (`Est. SD Card (JPG)`).
5. **Pilihan Warna Jalur Terbang (Kontras Tinggi)**
   * Opsi cepat mengganti warna garis jalur di panel **Parameter Penerbangan**: **Biru Cyan *(default)***, **Kuning Neon**, **Hijau Terang**, dan **Oranye Kontras** (tersimpan di `localStorage`).
6. **Custom Preset Drone**
   * Form **+ Tambah Custom Preset Drone** di kartu **Kamera Drone** (*Nama, Sensor W/H mm, Focal Length mm, Resolusi W/H px*) yang langsung tersimpan di `localStorage` dan ikut dipakai dalam kalkulasi GSD, *footprint*, interval foto, dan estimasi SD Card.

---

## 🚀 Fitur Utama Lengkap

### 1. Antarmuka & Pengalaman Pengguna (UI/UX)
* **Desain *Liquid Glass*:** Efek *glassmorphism* modern dengan *backdrop blur*, transparansi halus, dan bayangan berlapis.
* **4 Pilihan Tema (tersimpan di `localStorage`):** `Ocean` *(default)*, `Aurora`, `Sunset`, dan `Midnight`.
* **Peta Dasar Multi-Layer:** Google Satellite *(default)*, Google Hybrid, Google Roadmap, dan OpenStreetMap.
* **HUD Ringkasan Misi *Floating*:** Menampilkan **Luas Area**, **Jarak Terbang**, **Estimasi Waktu**, **Jumlah Foto**, dan **Kebutuhan Baterai** secara *real-time*.
* **Pencarian Lokasi Cepat:** Mendukung pencarian nama tempat/desa (via *Nominatim*) maupun koordinat `lat, lng`.
* **Responsif & PWA (*Progressive Web App*):** Mendukung *Web App Manifest* dinamis dan tombol **Install Aplikasi FlyPlan** (*standalone mode*).

### 2. 5 Tipe Misi Fotogrametri
1. **2D Grid (Mapping):** Jalur pemetaan paralel (*lawnmower*) dengan pengaturan *Front/Side Overlap* dan *Heading*.
2. **Oblique (3D Cross-Grid):** Jalur silang $90^\circ$ dengan sudut gimbal miring ($-45^\circ$).
3. **Corridor (Multi-Pass):** Poligon *buffer* koridor dan jalur terbang paralel bolak-balik sesuai lebar koridor & *Side Overlap*.
4. **Orbit 3D:** Jalur melingkar mengelilingi satu titik *Point of Interest* (POI).
5. **Panorama $360^\circ$:** Titik pemotretan panorama dengan pengaturan jumlah foto per putaran & *layer* gimbal.

### 3. Kalkulasi Kamera & Fotogrametri
* **Preset Drone Bawaan + Custom:** DJI Mini 5 Pro, DJI Mavic Mini, DJI Mini 4 Pro, DJI Air 3, DJI Mavic 3E, serta **Custom Preset Drone** (kalkulasi otomatis **GSD cm/px** & **Estimasi SD Card**).
* **Footprint Kamera Terotasi:** Poligon cakupan foto yang ikut berputar mengikuti *Heading*.
* **Timer / Interval Foto:** Mode **Otomatis** dan **Manual** beserta estimasi *overlap* aktual.

### 4. Keselamatan Lapangan & Utilitas
* **Home Point (Takeoff / Landing) & RTH:** Otomatis menghitung jarak pergi–pulang ke total jarak, waktu, dan baterai.
* **Multi-Baterai Auto-Split:** Pembagian jalur otomatis dengan **warna berbeda di peta** serta tombol ekspor **KMZ & CSV per sesi**.
* **Elevasi Tanah (DEM), Grafik Profil & Terrain Following:** Integrasi *Open-Elevation API*, grafik *cross-section* SVG, dan opsi **Terrain Following otomatis saat Ekspor**.
* **Peringatan Angin / Weather Check:** Data *real-time* dari **Open-Meteo API** (kecepatan angin, *gust*, arah angin, suhu, & status keamanan terbang).
* **No-Fly Zone (NFZ) Manual + Collision Check:** Menandai zona lingkaran merah hindaran dengan pengaturan radius dan peringatan tabrakan otomatis di HUD.
* **Alat Ukur Jarak (*Ruler Tool*):** Mengukur jarak di peta tanpa mengganggu misi aktif (mendukung *Undo* `Ctrl+Z` & klik kanan hapus titik).
* **Overlay Referensi (KML / GeoJSON):** Menampilkan batas lahan/desa sebagai garis referensi tanpa mengganti misi aktif.
* **Edit Titik Interaktif:** *Drag & drop* vertex, **Midpoint (`+`)** untuk sisip titik baru, **Undo (`Ctrl+Z`)**, klik kanan hapus titik, dan **`Escape`** untuk membatalkan mode aktif.

### 5. Simulator, Laporan & Ekspor / DJI RC
* **Simulator Terbang Live (60 FPS):** Animasi halus `requestAnimationFrame` lengkap dengan telemetri posisi & rotasi *bearing*.
* **Proyek Tersimpan + Backup/Restore:** Simpan, muat ulang, hapus, **Backup (`.json`)**, dan **Restore** rencana misi.
* **Impor & Ekspor Multi-Format:**
  * Impor: `.kml`, `.geojson`, `.json`
  * Ekspor: **KMZ (DJI Fly / WPML)**, **CSV (Litchi)**, **KML (Dronelink)**, dan **GeoJSON**
* **Laporan Misi (PDF / Print Briefing):** Lembar ringkasan misi siap cetak atau simpan sebagai PDF.
* **Kirim ke DJI RC (USB):** Integrasi *File System Access API* (`showDirectoryPicker`) untuk mengganti file `.kmz` di folder `Android/data/dji.go.v5/files/waypoint`.

---

## 🛠️ Tech Stack

| Komponen | Teknologi |
| :--- | :--- |
| **UI & Styling** | HTML5, CSS3 Variables, Tailwind CSS (CDN), Lucide Icons |
| **Peta & Geospasial** | Leaflet.js `1.9.4`, Google Tile Layers, OpenStreetMap |
| **Ekspor & Kompresi** | JSZip `3.10.1` |
| **API Gratis** | Nominatim, Open-Elevation, Open-Meteo |
| **Penyimpanan & File** | `localStorage`, File System Access API (`showDirectoryPicker`) |
| **Instalasi** | PWA Web App Manifest Dinamis |

---

## 📖 Cara Menggunakan
1. Buka file `index.html` langsung di browser modern (Chrome/Edge direkomendasikan untuk fitur **Kirim ke DJI RC** dan **Install PWA**).
2. Pilih tipe misi di sidebar kiri, lalu klik peta (atau tekan **Contoh**) untuk membentuk area/jalur.
3. Sesuaikan preset drone (atau tambah **Custom Preset Drone**), ketinggian (AGL), kecepatan, warna jalur, dan *overlap*.
4. Cek **Elevasi Tanah (DEM)**, **Cuaca & Angin**, **NFZ**, dan uji jalur dengan **Simulator Terbang**.
5. Unduh misi dalam format **KMZ / CSV / KML / GeoJSON**, cetak **Laporan Misi (PDF)**, atau kirim langsung ke **DJI RC (USB)**.
