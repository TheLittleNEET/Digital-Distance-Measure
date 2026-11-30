**Indonesia** | [English](README.en.md)

# Meteran Digital

Meteran digital portabel berbasis **ESP32** yang mengukur jarak secara real-time menggunakan sensor ultrasonik **HC-SR04**, menampilkan hasilnya di layar **OLED**, dan dilengkapi **laser pointer** sebagai penunjuk visual. Daya berasal dari baterai **Li-Po 3,7V** sehingga alat mudah dibawa ke lapangan.

Proyek akhir mata kuliah Embedded System, Kelas Teknik Komputer (B), Fakultas Ilmu Komputer, Universitas Brawijaya, 2025 (Kelompok 8).

## Authors

| Profil | Nama | NIM |
| :---: | :---: | :---: |
| <a href="https://github.com/FechL"><img src="https://github.com/FechL.png" width="60" style="border-radius: 50%;" alt="FechL" /></a> | Fawwas Aliy | 235150300111009 |
| <a href="https://github.com/rafli5131"><img src="https://github.com/rafli5131.png" width="60" style="border-radius: 50%;" alt="rafli5131" /></a> | Rafliansyah Rizqi Pratama Bukhori | 235150300111024 |
|  | Evika Fatika Sari | 235150307111018 |
| <a href="https://github.com/TheLittleNEET"><img src="https://github.com/TheLittleNEET.png" width="60" style="border-radius: 50%;" alt="TheLittleNEET" /></a> | Irham Dzaki Alfaruq | 235150307111025 |

## Latar Belakang

Meteran konvensional yang masih manual cenderung kurang akurat dan tidak praktis. Mikrokontroler memungkinkan pengukuran real-time, pemrosesan data, dan komunikasi digital yang efisien, sehingga dibutuhkan meteran digital yang otomatis, akurat, dan mudah diintegrasikan dengan sistem monitoring.

## Tujuan

- Mengukur jarak dengan sensor ultrasonik HC-SR04 dengan akurasi yang dapat diterima.
- Mengolah dan mengonversi data pada mikrokontroler ke satuan cm.
- Menampilkan hasil pengukuran secara digital melalui layar OLED.
- Menambahkan laser pointer sebagai penunjuk objek, dikontrol secara manual.
- Menggunakan baterai sebagai sumber daya dengan konversi tegangan yang stabil.

## Fitur

- Pengukuran jarak real-time dalam satuan cm (1 angka desimal).
- Tampilan jarak dan persentase baterai di OLED SSD1306 128x64.
- Pemantauan tegangan baterai melalui ADC 12-bit ESP32.
- Penanganan sensor di luar jangkauan (menampilkan "Out of range").
- Multitasking dengan FreeRTOS: pengukuran jarak, pemantauan baterai, dan tampilan berjalan sebagai task terpisah.
- Watchdog sederhana (WDT) berbasis perangkat lunak.
- Laser pointer yang dinyalakan/dimatikan manual lewat switch.
- Baterai Li-Po dapat diisi ulang melalui modul charger & booster.

## Komponen

| Komponen | Fungsi |
| --- | --- |
| ESP32 | Mikrokontroler utama |
| Sensor ultrasonik HC-SR04 | Mengukur jarak |
| OLED SSD1306 128x64 (I2C) | Menampilkan jarak dan baterai |
| Laser pointer | Penunjuk objek yang diukur |
| Baterai Li-Po 3,7V | Sumber daya |
| Modul charger & booster | Mengisi baterai dan menaikkan tegangan 3,7V ke 5V |
| Voltage sensor | Membaca tegangan baterai |
| Toggle switch | Menyalakan sistem dan mengontrol laser |
| PCB lubang | Tempat merangkai dan menyolder komponen |

## Diagram Blok

```mermaid
flowchart LR
    BAT[Baterai 3,7V] <--> CHG[Modul Charger & Booster 5V]
    CHG --> SW1[Switch]
    SW1 --> MCU[ESP32]
    BAT --> VS[Voltage Sensor]
    VS <--> MCU
    MCU <--> US[HC-SR04]
    MCU --> OLED[OLED]
    CHG --> SW2[Switch Laser]
    SW2 --> LASER[Laser Pointer]
```

## Skema Pin (sesuai `code.ino`)

| Perangkat | Pin ESP32 |
| --- | --- |
| HC-SR04 Trig | GPIO26 |
| HC-SR04 Echo | GPIO33 |
| Voltage sensor (analog) | GPIO34 |
| OLED SDA | GPIO21 (default I2C) |
| OLED SCL | GPIO22 (default I2C) |

> Alamat I2C OLED yang digunakan adalah `0x3C`. Konfigurasi pin di atas mengikuti kode program. Tabel pin pada slide presentasi (mis. Trig GPIO5, Echo GPIO18, voltage sensor GPIO36) berbeda dari kode, sehingga pastikan rangkaian fisik sesuai dengan versi yang di-upload.

## Cara Kerja

Program berjalan di atas FreeRTOS dengan tiga task:

| Task | Core | Periode | Fungsi |
| --- | --- | --- | --- |
| `ultrasonicTask` | 1 | 500 ms | Mengirim pulsa trigger 10 µs, membaca echo (`pulseIn`, timeout 30 ms), lalu menghitung jarak. |
| `batteryTask` | 1 | 1000 ms | Membaca tegangan baterai dan mengonversinya ke persen. |
| `displayAndWDTTask` | 0 | 500 ms | Memperbarui OLED dan menjalankan watchdog. |

**Perhitungan jarak**

```
jarak (cm) = durasi echo (µs) × 0,0343 / 2
```

Jika tidak ada pantulan dalam 30 ms, jarak diset `-1` dan layar menampilkan "Out of range".

**Perhitungan baterai**

```
tegangan = (nilai ADC / 4095) × 3,3 × 2
persen   = map(tegangan, 3,30 V → 4,20 V, 0 → 100 %)
```

Faktor × 2 mengasumsikan voltage sensor membagi tegangan baterai menjadi setengahnya. Persentase dibatasi pada 0–100%.

**Watchdog (WDT)**

Jika jarak tidak berubah lebih dari 0,1 cm selama **20 detik**, layar menampilkan "Sistem Tidak Responsif / Mematikan..." dan program berhenti (`while (1)`). Untuk menyalakan kembali, reset atau matikan lalu nyalakan alat.

> Perhatikan: karena watchdog hanya melihat perubahan jarak, mengukur objek yang diam lebih dari 20 detik juga akan memicu penghentian sistem. Batas ini (`WDT_TIMEOUT`) dapat diubah di kode.

## Instalasi

1. Pasang **Arduino IDE** dan tambahkan dukungan board ESP32.
2. Install library melalui Library Manager:
   - `Adafruit GFX Library`
   - `Adafruit SSD1306`
3. Rangkai komponen sesuai skema pin.
4. Buka `code.ino`, pilih board ESP32 dan port yang sesuai, lalu klik **Upload**.
5. Serial monitor menggunakan baud rate **115200**.

## Cara Pemakaian

1. Pastikan baterai tersedia dan terisi.
2. Geser switch untuk menyalakan sistem.
3. Arahkan HC-SR04 ke target yang diukur.
4. Nyalakan laser pointer untuk membantu membidik dengan akurat.
5. Matikan alat jika sudah selesai.
6. Isi ulang baterai jika habis.

## Struktur Repositori

```
.
├── code.ino      # Program utama ESP32 (FreeRTOS)
├── README.md     # Dokumentasi (Indonesia)
└── README.en.md  # Dokumentasi (English)
```

## Pengembangan Lanjutan

- Alat bantu ukur jarak portabel dan praktis untuk tukang bangunan atau arsitek.
- Pengukur jarak otomatis untuk difabel, misalnya sebagai alat bantu navigasi.
- Penggunaan AI sederhana, misalnya untuk mengenali pola gerak objek dari data jarak.

## Catatan

- Sensor ultrasonik dipengaruhi suhu, permukaan objek, dan sudut pantulan, sehingga akurasi perlu diuji dan dikalibrasi.
- Persentase baterai berasal dari pemetaan linear 3,30–4,20 V dan hanya berupa perkiraan.
