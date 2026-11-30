**Indonesia** | [English](README.en.md)

# Meteran Digital

Meteran digital portabel berbasis **ESP32** yang mengukur jarak secara real-time menggunakan sensor ultrasonik **HC-SR04**, menampilkan hasilnya di layar **OLED**, dan dilengkapi **laser pointer** sebagai penunjuk visual. Daya berasal dari baterai **Li-Po 3,7V** sehingga alat mudah dibawa ke lapangan.

Proyek akhir mata kuliah Embedded System (CCE62307), Kelas Teknik Komputer (B), Fakultas Ilmu Komputer, Universitas Brawijaya, 2025 (Kelompok 8).

**Video:** [Presentasi proyek](https://youtu.be/o_23ie8ZhjI) | [Demonstrasi proyek](https://youtu.be/0pUGtbf6jKE)

## Authors

| Profil | Nama | NIM | Kontribusi |
| :---: | :---: | :---: | :--- |
| <a href="https://github.com/FechL"><img src="https://github.com/FechL.png" width="60" style="border-radius: 50%;" alt="FechL" /></a> | Fawwas Aliy | 235150300111009 | Koordinator, perancang sistem, programmer, perancang dokumen, perancang PPT, perancang skematik |
| <a href="https://github.com/rafli5131"><img src="https://github.com/rafli5131.png" width="60" style="border-radius: 50%;" alt="rafli5131" /></a> | Rafliansyah Rizqi Pratama Bukhori | 235150300111024 | Perangkai komponen elektrikal, pengadaan barang, programmer, perancang sistem, perancang diagram blok |
|  | Evika Fatika Sari | 235150307111018 | Perancang dokumen, perancang PPT |
| <a href="https://github.com/TheLittleNEET"><img src="https://github.com/TheLittleNEET.png" width="60" style="border-radius: 50%;" alt="TheLittleNEET" /></a> | Irham Dzaki Alfaruq | 235150307111025 | Perancang dokumen |

## Latar Belakang

Dalam sistem pengukuran modern, mikrokontroler sebagai inti embedded system memungkinkan akuisisi data sensor secara real-time, pemrosesan data lokal, dan komunikasi data digital ke perangkat lain. Hal ini penting pada meteran digital yang dituntut memiliki akurasi tinggi, respons cepat, dan mudah diintegrasikan ke sistem monitoring terpusat.

Meteran konvensional masih banyak yang memakai pembacaan manual, yang rentan salah interpretasi dan tidak efisien untuk pencatatan berkala. Karena itu dibutuhkan sistem yang mengotomatisasi pembacaan dan pencatatan data, serta terbuka untuk pengembangan seperti tampilan digital, penyimpanan data, dan pengiriman data ke server melalui komunikasi serial atau nirkabel.

## Tujuan

Merancang dan membangun meteran digital berbasis embedded system yang mengukur jarak objek secara real-time dengan sensor ultrasonik dan menampilkan hasilnya langsung di layar. Secara lebih spesifik:

- Mengimplementasikan sensor ultrasonik HC-SR04 untuk pengukuran jarak dengan akurasi yang dapat diterima.
- Mengolah data pengukuran pada ESP32 dan mengonversinya ke satuan cm.
- Menampilkan hasil pengukuran secara digital melalui layar OLED (I2C).
- Menambahkan laser pointer sebagai penunjuk titik objek yang diukur, dikontrol secara manual.
- Menggunakan baterai sebagai sumber daya utama dengan konversi tegangan yang stabil dan dapat dimonitor.
- Menyusun seluruh komponen secara modular dan rapi di atas PCB lubang agar sistem portabel dan tahan lama.

## Fitur

- Pengukuran jarak real-time dalam satuan cm (1 angka desimal).
- Tampilan jarak dan persentase baterai di OLED SSD1306.
- Pemantauan tegangan baterai melalui ADC 12-bit ESP32.
- Penanganan sensor di luar jangkauan (menampilkan "Out of range").
- Multitasking dengan FreeRTOS: pengukuran jarak, pemantauan baterai, dan tampilan berjalan sebagai task terpisah.
- Watchdog sederhana (WDT) berbasis perangkat lunak.
- Laser pointer sebagai penunjuk visual, diaktifkan manual lewat switch.
- Baterai Li-Po dapat diisi ulang melalui port microUSB pada modul charger & booster.
- Casing hasil desain 3D dan komponen dirakit di PCB lubang.

## Komponen

| Komponen | Fungsi | Hubungan dengan komponen lain |
| --- | --- | --- |
| DOIT ESP32 DevKit V1 | Mikrokontroler utama, pusat logika sistem | Mengirim sinyal ke Trig, membaca Echo, menghitung jarak, mengirim data ke OLED (I2C), membaca voltage sensor |
| Sensor ultrasonik HC-SR04 | Mengukur jarak objek dengan gelombang ultrasonik | Trig menerima sinyal dari ESP32, Echo mengirim waktu pantulan ke ESP32 |
| OLED SSD1306 (I2C) | Menampilkan jarak dan persentase baterai | Menerima data dari ESP32 lewat SDA & SCL |
| Laser pointer | Penunjuk visual ke objek yang diukur | Dinyalakan lewat switch laser |
| Toggle switch | Saklar daya utama dan kontrol laser | Menyambungkan daya ke ESP32 dan terhubung ke pin digital sebagai input |
| Baterai Li-Po 3,7V | Sumber daya utama | Terhubung ke input modul charger & booster |
| Modul charger & booster | Mengisi baterai dan menaikkan tegangan 3,7V ke 5V | Output 5V ke ESP32, HC-SR04, OLED, dan laser; dapat diisi dari adaptor 5V |
| Voltage sensor | Mengukur tegangan baterai untuk menghitung persentase sisa | Terhubung ke pin analog ESP32 |
| PCB lubang | Tempat merangkai dan menyolder komponen | Semua komponen dipasang dan dihubungkan di atasnya |

## Diagram Blok

```mermaid
flowchart LR
    BAT[Baterai 3,7V] --> CHG[Modul Charger & Booster 5V]
    CHG --> SW1[Switch]
    SW1 --> MCU[ESP32]
    BAT --> VS[Voltage Sensor]
    VS <--> MCU
    MCU <--> US[HC-SR04]
    MCU --> OLED[OLED]
    MCU --> SW2[Switch Laser]
    SW2 --> LASER[Laser Pointer]
```

Modul charger & booster menaikkan tegangan baterai ke 5V yang stabil dan juga mengisi baterai saat terhubung ke adaptor 5V. Voltage sensor mengukur tegangan baterai sebelum di-boost agar kapasitas sebenarnya dapat diketahui.

## Diagram Alur Sistem

Berikut alur sistem menurut diagram state di laporan:

```mermaid
flowchart TD
    OFF[Sistem mati] -->|Switch ON dan baterai ada| INIT[Inisialisasi: Serial, OLED, WDT]
    INIT --> S1[State 1: kirim TRIG, baca ECHO, hitung jarak]
    S1 <--> S2[State 2: baca tegangan, hitung persentase baterai]
    S2 <--> S3[State 3: update OLED, reset WDT timer]
    WDT[WDT timeout] -->|Reset sistem| INIT
    S1 -->|Switch OFF| OFF
```

Laser pointer dan pengisian baterai berjalan terpisah dari alur utama: laser menyala atau mati sesuai switch laser, dan baterai berstatus *charging* atau *tidak charging* tergantung charger dicolok atau dilepas.

## Skematik Rangkaian dan Desain 3D

Skematik dibuat di Fritzing. Karena Fritzing tidak menyediakan ESP32, **Arduino Nano dipakai sebagai pengganti** di gambar skematik. Desain 3D dibuat sebagai casing perangkat, termasuk lubang untuk sensor HC-SR04, layar OLED, dan switch.

### Skema Pin

| Perangkat | Pin di `code.ino` | Pin di skematik laporan |
| --- | --- | --- |
| HC-SR04 Trig | GPIO26 | GPIO5 |
| HC-SR04 Echo | GPIO33 | GPIO18 |
| Voltage sensor (analog) | GPIO34 | GPIO36 |
| OLED SDA | GPIO21 (default I2C) | GPIO21 |
| OLED SCL | GPIO22 (default I2C) | GPIO22 |
| Laser pointer | tidak dipakai di kode | GPIO23 |
| Push button | tidak dipakai di kode | GPIO19 |
| LED indikator | tidak dipakai di kode | GPIO4 |
| Charger (UART) | tidak dipakai di kode | TX GPIO17, RX GPIO16 |

> Alamat I2C OLED yang digunakan adalah `0x3C`. Pin Trig, Echo, dan voltage sensor pada kode berbeda dari tabel skematik laporan. Pastikan rangkaian fisik sesuai dengan versi kode yang di-upload.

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

Faktor × 2 mengasumsikan voltage sensor berupa pembagi tegangan 1:2. Persentase dibatasi pada 0–100%.

**Watchdog (WDT)**

Jika jarak tidak berubah lebih dari 0,1 cm selama **20 detik**, layar menampilkan "Sistem Tidak Responsif / Mematikan..." dan program berhenti (`while (1)`). Untuk menyalakan kembali, reset atau matikan lalu nyalakan alat.

> Perhatikan: karena watchdog hanya melihat perubahan jarak, mengukur objek yang diam lebih dari 20 detik juga akan memicu penghentian sistem. Batas ini (`WDT_TIMEOUT`) dapat diubah di kode.

## Instalasi

1. Pasang **Arduino IDE** dan tambahkan dukungan board ESP32.
2. Install library melalui Library Manager:
   - `Adafruit GFX Library`
   - `Adafruit SSD1306`
3. Rangkai komponen sesuai skema pin.
4. Buka `code.ino`, pilih board **DOIT ESP32 DEVKIT V1** dan port yang sesuai, lalu klik **Upload**.
5. Serial monitor menggunakan baud rate **115200**.

## Cara Pemakaian

1. **Isi baterai sampai penuh.** Hubungkan port microUSB pada modul charger & booster ke adaptor 5V. Indikator biasanya merah atau oranye saat mengisi dan hijau saat penuh.
2. **Nyalakan sistem** dengan menggeser toggle switch utama ke posisi ON.
3. **Arahkan HC-SR04 ke target.** Hadapkan sensor langsung ke permukaan yang cukup reflektif. Jarak optimal pengukuran 2 cm sampai 400 cm. Hasil tampil real-time di layar, misalnya `Jarak: 125.3 cm`.
4. **Aktifkan laser pointer** (opsional) lewat switch laser untuk menandai titik objek yang diukur.
5. **Matikan sistem** dengan menggeser toggle switch utama ke OFF. Ini memutus daya dari modul charger & booster ke seluruh komponen.
6. Simpan perangkat di tempat yang aman, sejuk, dan kering.

## Hasil Proyek

- Video presentasi: https://youtu.be/o_23ie8ZhjI
- Video demonstrasi: https://youtu.be/0pUGtbf6jKE

## Struktur Repositori

```
.
├── code.ino                          # Program utama ESP32 (FreeRTOS)
├── EMBED_Kelompok_8_Meteran_Digital.pdf  # Laporan proyek akhir
├── README.md                         # Dokumentasi (Indonesia)
└── README.en.md                      # Dokumentasi (English)
```

## Pengembangan Lanjutan

- **Alat ukur portabel untuk tukang atau arsitek:** praktis dibawa dan menampilkan hasil digital untuk pekerjaan lapangan.
- **Alat bantu navigasi untuk difabel:** sensor ultrasonik mendeteksi rintangan di depan, lalu memberi umpan balik lewat suara atau getaran, misalnya untuk tunanetra.
- **AI sederhana untuk deteksi pola gerak:** data jarak dapat dipakai untuk mengenali pola gerak objek dengan AI ringan seperti TinyML.

## Catatan

- Sensor ultrasonik dipengaruhi suhu, permukaan objek, dan sudut pantulan, sehingga akurasi perlu diuji dan dikalibrasi.
- Persentase baterai berasal dari pemetaan linear 3,30–4,20 V dan hanya berupa perkiraan.
- **Laser pointer:** laporan menyebut laser dikendalikan ESP32 berdasarkan status switch, tetapi `code.ino` tidak memuat logika untuk laser. Jika ingin laser dikendalikan ESP32, kodenya perlu ditambahkan (laporan memakai GPIO23).
- **Ukuran OLED:** laporan menyebut OLED 0,91 inch, sedangkan kode dikonfigurasi untuk 128x64 (`SCREEN_HEIGHT 64`). Modul 0,91 inch umumnya beresolusi 128x32, jadi sesuaikan `SCREEN_HEIGHT` dengan modul yang dipakai.
- **Perbedaan diagram dan kode:** diagram state menyebut penambahan panjang casing (B) pada perhitungan jarak dan *reset sistem* saat WDT timeout. Kode saat ini tidak menambahkan offset B, dan saat WDT timeout program berhenti, bukan reset.

## Referensi

- R. Santos, *ESP32 with HC-SR04 Ultrasonic Sensor with Arduino IDE*, Random Nerd Tutorials. https://randomnerdtutorials.com/esp32-hc-sr04-ultrasonic-arduino
- R. Santos, *ESP32 OLED Display with SSD1306 0.96 inch*, Random Nerd Tutorials. https://randomnerdtutorials.com/esp32-ssd1306-oled-display-arduino-ide
- Electronics Stack Exchange, *ESP32 WROOM32E module measuring its supply voltage*. https://electronics.stackexchange.com/questions/641188
- LVGL Forum, *ESP32 OLED SSD1306 LVGL Monochrome Embedded UI Design*. https://forum.lvgl.io/t/esp32-oled-ssd1306-lvgl-monochrome-embedded-ui-design/14879
- Z. Oluwole, *Build a Real-Time Web-based Distance Monitoring System with Rust on ESP32*, Medium, 2024.
