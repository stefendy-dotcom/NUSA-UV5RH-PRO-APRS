![REV4W / NUSA UE](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4w/rev4w_banner.png)

# REV4W / NUSA UE: satellite tracking with automatic Doppler, TLE upload, GPS on one page

> **Newer / lebih baru: [REV4Y](https://github.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/releases/tag/REV4Y).** The `NUSA_TLE_Upload.html` in this repository is now the REV4Y page, which also works with REV4W; its checksum is in `REV4Y_NOTES.md`. / `NUSA_TLE_Upload.html` di repo ini sekarang halaman REV4Y, yang juga bisa dipakai dengan REV4W; checksum-nya ada di `REV4Y_NOTES.md`.

**[English](#english)** · **[Bahasa Indonesia](#bahasa-indonesia)** · **[Notes of REV4T and REV4R / Keterangan REV4T dan REV4R](#rev4t--nusa-ub-see-which-letter-or-symbol-you-are-picking-also-for-board-v2)**

## English

Your radio can now work out the next satellite passes, show where to point the antenna, and correct the receive and transmit frequency for Doppler. All features of REV4T and REV4R stay.

| Your radio | File | The radio shows |
|---|---|---|
| **Board V1** | `NUSA_UV5RH_BOARDV1_REV4W_GNSS_GU_ONEPAGE_UE_SATELLITE_TEST.dat` | `NUSA UE` |
| **Board V2** | `NUSA_UV5RH_BOARDV2_REV4W_GNSS_GU_ONEPAGE_UE2_SATELLITE_TEST.dat` | `NUSA UE2` |
| Both, on a computer | `NUSA_TLE_Upload.html` | page for loading new TLEs |

### Satellite tracking

![Satellite screens](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4w/rev4w_satellite_en.png)

Open **Menu > Satellite**, pick a pass and press **MENU (Track)**. Position and time come from the GPS of the radio.

| Key | On the tracking screen |
|---|---|
| **PTT** | transmit on the corrected frequency, with the right tone |
| **MENU** | monitor / squelch |
| **UP / DOWN** | fine-tune receive by ±0.5 kHz |
| **`#` or `*`** | next mode (Voice, APRS, SSTV, Arm) |
| **EXIT** | stop; your channel comes back as it was |

Five satellites are built in, with TLEs of 31 December 2026:

| Satellite | RX / TX (MHz) | TX tone | More modes with `#` |
|---|---|---|---|
| **IO-86** | 435.880 / 145.880 | 88.5 | APRS 145.825, receive only |
| **ISS** | 437.800 / 145.990 | 67.0 | APRS 145.825 and SSTV 145.800, receive only |
| **SO-50** | 436.795 / 145.850 | 67.0 | Arm (74.4 Hz): press PTT for 2 s to wake the repeater |
| **PO-101** | 145.900 / 437.500 | 141.3 | |
| **AO-123** | 435.400 / 145.850 | 67.0 | |

### Load new TLEs from your browser

![TLE upload page](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4w/rev4w_tle_upload_en.png)

TLEs get old. Refresh them every 1 to 2 weeks:

1. Download `NUSA_TLE_Upload.html` below and open it in **Chrome or Edge on a computer**.
2. Close the CPS, connect the programming cable, switch the radio on and leave it on the main screen.
3. Click **Get from aprsid.com**, then **Connect**, then **Upload to radio**.

You can add other low-orbit satellites on the same page, 31 in total.

### GPS on one page, and the digipeater "D"

![GPS screen and digipeater mark](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4w/rev4w_gps_digi_en.png)

- **Hold the red key (Back / EXIT)** on the main screen: latitude, longitude, altitude and speed on the left; satellite systems on the right. `7/11` means 7 locked of 11 in view, `Lock` is the total. Before, you had to press Confirm and scroll.
- **Speed works now.** The old screen always showed 0.0.
- Hold the red key again for the radar, as before. Date and time are still in Menu > GNSS > GPS Info.
- **"D" in the top bar** means the digipeater is working: DIGI ON and APRS Ctrl ON.

On the author's radio, with the digipeater on and the GPS still searching:

<img src="https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4w/rev4w_photo_radio.jpg" width="760" alt="The D in the top bar and the new GPS page on the radio (photo)">

> **Status: TEST.** **Seen working on the author's radios:** REV4W runs on **Board V1 and Board V2**; the "D" and the new GPS page were confirmed on Board V1, and the **LCD backlight is normal on Board V2** with the Board V2 file. TLE upload over the cable and the Satellite menu were confirmed on Board V1 with REV4V, the build just before this one. **Not yet confirmed on a radio:** a real satellite contact (reception, Doppler and transmitting were checked in an emulator only) and the GPS page with a fix. Reports are very welcome.

### Good to know

- The radio cannot listen while you transmit, so you will not hear your own signal from the satellite.
- You may hear a small click when the receive frequency is corrected.
- IO-86, PO-101 and the ISS repeater are not always switched on. SO-50 is a good first try.
- Passes that stay below 5° are not listed. A directional antenna helps a lot.
- The author's radio reports GPS and BDS (BeiDou). Other systems appear only if your GPS module has them. If the GPS page shows `--` next to GPS / BDS / GLO while you have a fix, your GPS module does not send these details. `Lock` is still right.
- The files are 24 KB larger than REV4T. They were accepted by the author's Board V1 and Board V2 radios. If your flashing program refuses the file, stay with REV4T and please report it.

### How it was tested

All tests run the machine code of the `.dat` files in an emulator.

- Passes: 294 passes at 12 places compared with Skyfield, at most 1 s difference in rise and set time.
- Doppler: receive within 193 Hz (it retunes every 200 Hz), transmit within 5 Hz of the calculated value, over a whole SO-50 pass.
- TLE upload: the real page in Chrome against a simulated cable, also with cut-off packets, on both files. The connection sequence of the community CHIRP driver for this radio still works too.
- GNSS: 681 data bursts, 330 of them damaged, with no wrong count and no crash.
- Older functions: 368 screens, digipeater, PTT and reception behave as in REV4T; only the GPS page changed.

### Install

1. Keep the firmware you use now ready as a fallback.
2. Flash the file for your board. Do not switch the radio off while flashing.
3. Check that the radio shows `NUSA UE` (Board V1) or `NUSA UE2` (Board V2).

**Which board do I have?** Look at the software version the radio came with: `v1_...` points to Board V1, `v2_...` to Board V2. If the backlight is reversed after flashing, flash the other file.

Flashing is at your own risk, and you are responsible for your licence and local rules, also on the satellite uplinks.

The idea came from the satellite feature of UV-5RM-Kestrel. The code here is our own.

---

## Bahasa Indonesia

Radio Anda sekarang bisa menghitung lintasan satelit berikutnya, menunjukkan arah antena, dan mengoreksi frekuensi terima serta pancar terhadap Doppler. Semua fitur REV4T dan REV4R tetap ada.

| Radio Anda | File | Tampil di radio |
|---|---|---|
| **Board V1** | `NUSA_UV5RH_BOARDV1_REV4W_GNSS_GU_ONEPAGE_UE_SATELLITE_TEST.dat` | `NUSA UE` |
| **Board V2** | `NUSA_UV5RH_BOARDV2_REV4W_GNSS_GU_ONEPAGE_UE2_SATELLITE_TEST.dat` | `NUSA UE2` |
| Keduanya, di komputer | `NUSA_TLE_Upload.html` | halaman untuk mengisi TLE baru |

### Pelacakan satelit

![Layar satelit](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4w/rev4w_satellite_id.png)

Buka **Menu > Satellite**, pilih lintasan, lalu tekan **MENU (Track)**. Posisi dan jam diambil dari GPS radio.

| Tombol | Di layar pelacakan |
|---|---|
| **PTT** | memancar di frekuensi yang sudah dikoreksi, dengan nada yang benar |
| **MENU** | monitor / squelch |
| **UP / DOWN** | geser halus frekuensi terima ±0,5 kHz |
| **`#` atau `*`** | mode berikutnya (Voice, APRS, SSTV, Arm) |
| **EXIT** | selesai; kanal Anda kembali seperti semula |

Lima satelit sudah terpasang, dengan TLE 31 Desember 2026:

| Satelit | RX / TX (MHz) | Nada TX | Mode lain dengan `#` |
|---|---|---|---|
| **IO-86** | 435.880 / 145.880 | 88,5 | APRS 145.825, hanya terima |
| **ISS** | 437.800 / 145.990 | 67,0 | APRS 145.825 dan SSTV 145.800, hanya terima |
| **SO-50** | 436.795 / 145.850 | 67,0 | Arm (74,4 Hz): tekan PTT 2 detik untuk membangunkan repeater |
| **PO-101** | 145.900 / 437.500 | 141,3 | |
| **AO-123** | 435.400 / 145.850 | 67,0 | |

### Isi TLE baru lewat browser

![Halaman upload TLE](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4w/rev4w_tle_upload_id.png)

TLE lama-lama kedaluwarsa. Perbarui tiap 1 sampai 2 minggu:

1. Unduh `NUSA_TLE_Upload.html` di bawah, lalu buka di **Chrome atau Edge di komputer**.
2. Tutup CPS, colok kabel program, nyalakan radio, dan biarkan di layar utama.
3. Klik **Ambil dari aprsid.com**, lalu **Hubungkan**, lalu **Upload ke radio**.

Satelit orbit rendah lain bisa ditambahkan di halaman yang sama, total 31.

### GPS satu halaman, dan tanda "D" digipeater

![Layar GPS dan tanda digipeater](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4w/rev4w_gps_digi_id.png)

- **Tekan lama tombol merah (Back / EXIT)** di layar utama: latitude, longitude, altitude, dan speed di kiri; sistem satelit di kanan. `7/11` artinya 7 terkunci dari 11 yang terlihat, `Lock` adalah jumlah totalnya. Sebelumnya harus menekan Confirm lalu menggulir.
- **Speed sekarang berfungsi.** Di layar lama nilainya selalu 0.0.
- Tekan lama tombol merah sekali lagi untuk radar, seperti biasa. Tanggal dan jam tetap ada di Menu > GNSS > GPS Info.
- **"D" di bar atas** berarti digipeater sedang bekerja: DIGI ON dan APRS Ctrl ON.

Di radio pembuat, dengan digipeater aktif dan GPS masih mencari satelit:

<img src="https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4w/rev4w_photo_radio.jpg" width="760" alt="Tanda D di bar atas dan halaman GPS baru di radio (foto)">

> **Status: TEST.** **Sudah terlihat bekerja di radio pembuat:** REV4W berjalan di **Board V1 dan Board V2**; tanda "D" dan halaman GPS baru sudah dikonfirmasi di Board V1, dan **backlight LCD sudah normal di Board V2** dengan file Board V2. Upload TLE lewat kabel dan menu Satellite sudah dikonfirmasi di Board V1 dengan REV4V, build tepat sebelum ini. **Belum dikonfirmasi di radio:** kontak satelit sungguhan (penerimaan, Doppler, dan pancaran baru diperiksa di emulator) dan halaman GPS saat sudah fix. Laporan sangat membantu.

### Perlu diketahui

- Radio tidak bisa mendengar selama memancar, jadi suara sendiri dari satelit tidak akan terdengar.
- Mungkin terdengar bunyi klik kecil saat frekuensi terima dikoreksi.
- IO-86, PO-101, dan repeater ISS tidak selalu aktif. SO-50 cocok untuk percobaan pertama.
- Lintasan yang tidak sampai 5° tidak ditampilkan. Antena arah sangat membantu.
- Radio pembuat melaporkan GPS dan BDS (BeiDou). Sistem lain hanya muncul bila modul GPS Anda memilikinya. Kalau halaman GPS menampilkan `--` di sebelah GPS / BDS / GLO padahal sudah fix, modul GPS Anda tidak mengirim rincian itu. Angka `Lock` tetap benar.
- Ukuran filenya 24 KB lebih besar dari REV4T. Radio Board V1 dan Board V2 milik pembuat menerimanya. Kalau program flash menolak filenya, tetap pakai REV4T dan tolong laporkan.

### Cara mengujinya

Semua uji menjalankan kode mesin dari file `.dat` itu sendiri di emulator.

- Lintasan: 294 lintasan di 12 tempat dibandingkan dengan Skyfield, selisih jam terbit dan terbenam paling banyak 1 detik.
- Doppler: terima dalam 193 Hz (disetel ulang tiap 200 Hz) dan pancar dalam 5 Hz dari nilai hitungan, sepanjang satu lintasan SO-50.
- Upload TLE: halaman asli di Chrome dengan kabel simulasi, juga dengan paket yang terpotong, pada kedua file. Urutan koneksi driver CHIRP buatan komunitas untuk radio ini juga tetap jalan.
- GNSS: 681 kiriman data, 330 di antaranya rusak, tanpa hitungan salah dan tanpa macet.
- Fungsi lama: 368 layar, digipeater, PTT, dan penerimaan sama seperti REV4T; yang berubah hanya halaman GPS.

### Pemasangan

1. Siapkan firmware yang sekarang dipakai sebagai cadangan.
2. Flash file sesuai board Anda. Jangan matikan radio saat proses berjalan.
3. Pastikan radio menampilkan `NUSA UE` (Board V1) atau `NUSA UE2` (Board V2).

**Board saya yang mana?** Lihat versi software bawaan radio: `v1_...` mengarah ke Board V1, `v2_...` ke Board V2. Kalau backlight terbalik setelah flash, flash file satunya.

Flashing dengan risiko sendiri, dan Anda bertanggung jawab atas izin serta aturan setempat, termasuk saat memancar ke satelit.

Idenya berawal dari fitur satelit UV-5RM-Kestrel. Kode di sini buatan sendiri.

---

## REV4W files and checksums / File dan checksum REV4W

Each firmware file is 434,256 bytes. / Setiap file firmware berukuran 434.256 byte.

```
NUSA_UV5RH_BOARDV1_REV4W_GNSS_GU_ONEPAGE_UE_SATELLITE_TEST.dat
SHA-256  83e45e242040f721a75d49bb4ef41e6170c49482b33f76d58e11b5ad7ddf839f
MD5      5a09f19d2a43270f712a902f031502f9

NUSA_UV5RH_BOARDV2_REV4W_GNSS_GU_ONEPAGE_UE2_SATELLITE_TEST.dat
SHA-256  6a5d8e7cabac607afd87a4c20df577fd36129e81c3426374822ddd7593ecae31
MD5      7acb1319c54d10e80011a789480bec66

NUSA_TLE_Upload.html
SHA-256  c858892841e85e260af2fda037ac7522c2f8d7552599f6b915cb722a0d37c8b5
MD5      2057a3f074bb977bd7652bb4cad9e4e4
```

Build history (Indonesian) / histori build: `CHANGELOG_GU_to_UE_id.md`

---

> **The REV4T and REV4R notes follow unchanged. All features described there are also in REV4W.** Only the file names, checksums, version texts and the GPS page described in them belong to the older releases; for REV4W use the tables above.
>
> **Di bawah ini keterangan REV4T dan REV4R, tidak diubah. Semua fiturnya juga ada di REV4W.** Hanya nama file, checksum, tulisan versi, dan halaman GPS di dalamnya yang berlaku untuk rilis lama; untuk REV4W pakai tabel di atas.

![REV4T / NUSA UB](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4t/rev4t_banner.png)

# REV4T / NUSA UB: see which letter or symbol you are picking, also for Board V2

**[English](#english-1)** · **[Bahasa Indonesia](#bahasa-indonesia-1)** · **[Everything from REV4R / Semua dari REV4R](#rev4r--nusa-tz-a-digipeater-that-works-shorter-beacons-better-position-new-screens)**

## English

> **Files replaced on 1 January 2027.** This release first carried REV4S. It now carries REV4T, which also makes the letter you are picking readable in the Day theme. If your radio shows `NUSA UA` or `NUSA UA2`, please flash the new file.

REV4S was REV4R plus a clear marker in the typing screen and, for the first time, a file for **Board V2**. REV4T keeps all of that and fixes the letters too.

| Your radio | File | The radio shows |
|---|---|---|
| **Board V1** | `NUSA_UV5RH_BOARDV1_REV4T_GNSS_GU_ONEPAGE_UB_NUSASTYLE_TEST.dat` | `NUSA UB` |
| **Board V2** | `NUSA_UV5RH_BOARDV2_REV4T_GNSS_GU_ONEPAGE_UB2_NUSASTYLE_TEST.dat` | `NUSA UB2` |

### New in REV4T: the letter you are picking can be read

![Picking a letter, before and now](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4t/rev4t_letter_picker_en.png)

In the Day theme the letter you were picking was black in an almost black box, so you could not tell which letter you would get. Now it is yellow.

- This applies to all text screens: `Ana APRS SMS`, `Input ID`, `Source CallSign`, `Target CallSign`, `Signal Path`, `Upload Text`, channel names and so on.
- The Navy theme was already readable and has not changed.

### New since REV4S: the picked symbol is easy to see

![Picking a symbol, before and now](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4s/rev4s_symbol_picker_en.png)

In REV4R all symbols in the row looked the same in the Navy theme, and in the Day theme the picked one was almost invisible. Now it is a light box with a dark symbol.

- **How to use it:** in a text screen such as `Ana APRS SMS`, press **1**, move the box with **UP / DOWN**, then press **Confirm**.
- The small arrows that show there are more symbols are now visible in the Day theme too.
- The keys and the symbols themselves have not changed.

### New since REV4S: a file for Board V2

On a Board V2 radio the Board V1 file works with the LCD backlight reversed: on in standby, off when you press a key. The Board V2 file uses the backlight code of the factory V2.0.9 firmware. Everything else is the same as in the Board V1 file.

**Which board do I have?** Look at the software version the radio came with, before flashing anything else: factory firmware `v1_...` drives the backlight the Board V1 way, `v2_...` the Board V2 way. If the backlight is reversed after flashing, you have the file for the other board: flash the other one.

> **Status: TEST.** The symbol problem and the reversed backlight were found on the author's radios with REV4R, the letter problem after that. All three fixes have so far been tested only in an emulator that runs the real firmware code. Reports are very welcome, above all from Board V2. *Update, 1 January 2027: the backlight is now confirmed normal on a Board V2 radio, with REV4W.*

### Install

1. Keep the firmware you use now ready as a fallback.
2. Flash the file for your board. Do not switch the radio off while flashing.
3. Check that the radio shows `NUSA UB` (Board V1) or `NUSA UB2` (Board V2).

Flashing is at your own risk, and you are responsible for your licence and local rules.

---

## Bahasa Indonesia

> **File diganti pada 1 Januari 2027.** Rilis ini awalnya berisi REV4S. Sekarang isinya REV4T, yang juga membuat huruf yang sedang dipilih terbaca di tema Day. Kalau radio Anda menampilkan `NUSA UA` atau `NUSA UA2`, silakan flash file yang baru.

REV4S adalah REV4R ditambah penanda yang jelas di layar ketik dan, untuk pertama kalinya, file untuk **Board V2**. REV4T mempertahankan semuanya dan memperbaiki hurufnya juga.

| Radio Anda | File | Tampil di radio |
|---|---|---|
| **Board V1** | `NUSA_UV5RH_BOARDV1_REV4T_GNSS_GU_ONEPAGE_UB_NUSASTYLE_TEST.dat` | `NUSA UB` |
| **Board V2** | `NUSA_UV5RH_BOARDV2_REV4T_GNSS_GU_ONEPAGE_UB2_NUSASTYLE_TEST.dat` | `NUSA UB2` |

### Baru di REV4T: huruf yang sedang dipilih terbaca

![Memilih huruf, sebelum dan sekarang](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4t/rev4t_letter_picker_id.png)

Di tema Day, huruf yang sedang dipilih tampil hitam di dalam kotak yang hampir hitam, jadi tidak kelihatan huruf apa yang akan masuk. Sekarang hurufnya kuning.

- Berlaku di semua layar ketik: `Ana APRS SMS`, `Input ID`, `Source CallSign`, `Target CallSign`, `Signal Path`, `Upload Text`, nama channel, dan lainnya.
- Tema Navy sejak awal terbaca dan tidak berubah.

### Baru sejak REV4S: simbol yang dipilih terlihat jelas

![Memilih simbol, sebelum dan sekarang](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4s/rev4s_symbol_picker_id.png)

Di REV4R, semua simbol di baris itu tampak sama pada tema Navy, dan pada tema Day simbol yang dipilih malah hampir tidak terlihat. Sekarang simbol yang dipilih tampil sebagai kotak terang dengan simbol gelap.

- **Cara memakainya:** di layar ketik seperti `Ana APRS SMS`, tekan **1**, geser kotaknya dengan **UP / DOWN**, lalu tekan **Confirm**.
- Panah kecil penanda masih ada simbol lain sekarang juga terlihat di tema Day.
- Tombol dan pilihan simbolnya tidak berubah.

### Baru sejak REV4S: file untuk Board V2

Di radio Board V2, file Board V1 bisa jalan tetapi backlight LCD-nya terbalik: menyala saat standby, mati saat tombol ditekan. File Board V2 memakai kode backlight dari firmware pabrik V2.0.9. Selebihnya sama dengan file Board V1.

**Board saya yang mana?** Lihat versi software bawaan radio sebelum di-flash apa pun: firmware pabrik `v1_...` mengatur backlight dengan cara Board V1, `v2_...` dengan cara Board V2. Kalau backlight terbalik setelah flash, berarti filenya untuk board yang lain: flash file satunya.

> **Status: TEST.** Masalah simbol dan backlight terbalik ditemukan di radio pembuat dengan REV4R, lalu menyusul masalah huruf. Ketiga perbaikannya baru diuji di emulator yang menjalankan kode firmware asli. Laporan sangat membantu, terutama dari Board V2. *Tambahan, 1 Januari 2027: backlight sudah dikonfirmasi normal di radio Board V2, dengan REV4W.*

### Pemasangan

1. Siapkan firmware yang sekarang dipakai sebagai cadangan.
2. Flash file sesuai board Anda. Jangan matikan radio saat proses berjalan.
3. Pastikan radio menampilkan `NUSA UB` (Board V1) atau `NUSA UB2` (Board V2).

Flashing dengan risiko sendiri, dan Anda bertanggung jawab atas izin serta aturan setempat.

---

## REV4T files and checksums / File dan checksum REV4T

Both files are 409,680 bytes. / Kedua file berukuran 409.680 byte.

```
NUSA_UV5RH_BOARDV1_REV4T_GNSS_GU_ONEPAGE_UB_NUSASTYLE_TEST.dat
SHA-256  6fb19bf0d829e48437fadd1caff277f3ea99f672fa078c7b32a73d649a6c72f7
MD5      1bbe56638559e45165fac621ce083931

NUSA_UV5RH_BOARDV2_REV4T_GNSS_GU_ONEPAGE_UB2_NUSASTYLE_TEST.dat
SHA-256  8fa809fb6ac5243ed5b167c53f00c6c6b76785503330ad4dfc93be2f962272f2
MD5      f9fd76d555ff6e26fb4bad1d3d992be3
```

Replaced REV4S files, for reference / File REV4S yang sudah diganti, sebagai catatan:

```
NUSA_UV5RH_BOARDV1_REV4S_GNSS_GU_ONEPAGE_UA_NUSASTYLE_TEST.dat
SHA-256  368ddb74f0ed672f66b1bb42dadd264a1ea7baff0c0399161c76bda308d2f64c
MD5      efff7dba496d33be942b3178e7d8f896

NUSA_UV5RH_BOARDV2_REV4S_GNSS_GU_ONEPAGE_UA2_NUSASTYLE_TEST.dat
SHA-256  6d7198d6367439357a12ab1238e0edcfa3045e58a6cc0fdae26f483992798d2b
MD5      17d2b00be68f5c5ba2b7bc9416a9b809
```

Build history (Indonesian) / histori build: `CHANGELOG_GU_to_UB_id.md`

---

> **The REV4R notes follow unchanged. All features described there are also in REV4T.** Only the file name, the checksums, the version text and the Board V2 advice (REV2K) in them belong to REV4R; for REV4T use the tables above.
>
> **Di bawah ini keterangan REV4R, tidak diubah. Semua fiturnya juga ada di REV4T.** Hanya nama file, checksum, tulisan versi, dan anjuran Board V2 (REV2K) di dalamnya yang berlaku untuk REV4R; untuk REV4T pakai tabel di atas.

![REV4R / NUSA TZ](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_banner.png)

# REV4R / NUSA TZ: a digipeater that works, shorter beacons, better position, new screens

**[English](#english-2)** · **[Bahasa Indonesia](#bahasa-indonesia-2)**

## English

Firmware for **Baofeng UV-5RM / UV-5RH Pro, hardware Board V1** (internal code `5RH-501-NRF`, hardware v1.0.4), V2.0.9 family. It is a binary patch on top of REV4H / NUSA TN. All earlier features stay: automatic message ACK, APRS radar, receive time in the APRS List, SmartBeaconing, Mic-E, two themes.

> **Status: TEST.** The new screens, packet reception and distance / bearing were seen working on the author's radio with REV4P, an earlier test build with the same screens and nearly the same receiver. **The digipeater, the new preamble, the GNSS fixes and the handling of signals that break off have only been tested in an emulator that runs the real firmware code.** Reports from the air are very welcome.

### At a glance, compared with REV4H

| | REV4H | REV4R |
|---|---|---|
| Digipeater (DIGI ON) | never repeated a packet | repeats `WIDE1-1`, `WIDE2-1`, `WIDE2-2` |
| Beacon path | only the first hop was sent | all hops are sent |
| Beacon preamble | 0.53 s | 0.30 s |
| Average rounding error of the position | 14 m, always in the same direction | 7 m, no constant shift |
| Damaged GNSS sentences | could overwrite the beacon position | discarded |
| Packets in one squelch opening | one | several |
| Screens | bold font, simple icons | new thin font, new icons and colours |

### Digipeater

DIGI ON existed in REV4H, but its path check looked for the wrong value, so nothing was ever repeated. It is fixed, and `WIDE1-1` is new.

![Digipeater paths](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_digipeater_en.png)

- **Switch it on:** open the APRS menu page and hold **SK2 (PF2)**. The title changes from `DIGI OFF` to `DIGI ON`.
- **It is always OFF after power-on.**
- It also works while the GNSS has no fix. Your own GPS beacon still waits for a fix.
- Use it only where it is needed. Next to an existing digipeater, extra repeats only fill the channel.

### Beacon

The preamble is shorter, and a path such as `WIDE1-1,WIDE2-1` now goes out completely.

![Beacon time on air](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_beacon_airtime_en.png)

### GNSS and position

![Position error before and after](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_position_en.png)

- **Rounded instead of cut:** GPS beacons and Fixed Beacons no longer sit about 9 m off on each axis.
- **Checksum first:** a damaged NMEA sentence can no longer change your beacon position.
- **No more hang** when the first GNSS data after power-on is cut off.

### Receiver

![Results on the TNC Test CD](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_rx_test_cd_en.png)

- Several packets in one squelch opening are now decoded, not only one.
- A weak signal that breaks off in the middle is dropped instead of shown as a corrupted packet.
- No false packet on all four tracks of the CD.

### New screens

![All screens, Navy and Day](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_screens_both_themes.png)

The radar on the author's radio (REV4P, same screen code), with a station 118 m away:

<img src="https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_photo_radar.jpg" width="560" alt="Radar on the radio (photo)">

### Also changed since REV4H

- SmartBeacon with the Day theme: a stock routine that started Weather Alert at power-on is disabled. It is the suspected reason for missing SmartBeacons after a restart. Not confirmed on a radio.
- Key lock (long `*`) is remembered after power-off. It works in the emulator and is not confirmed on a radio.

### Good to know

- **Do not use squelch 0 for APRS.** Only the first 2.7 s after the squelch opens are decoded.
- The preamble (0.30 s) and tail (0.20 s) are fixed in the firmware; the values set in the CPS are ignored.
- The digipeater looks at the first path entry only and has no duplicate filter.
- FX.25 is receive only. ACK is always on.

### How it was tested

All tests run the machine code of the `.dat` file itself in an emulator; Direwolf decodes the transmitted audio.

- Digipeater: 25 path scenarios from received audio to repeated audio, plus 90 random packets, all correct.
- Beacons: uncompressed, compressed, Mic-E and messages decoded by Direwolf, with 0 to 3 hops.
- GNSS: data cut at 429 different points, 0 hangs (REV4H: 130). 500 bursts with one damaged byte, 0 wrong positions (REV4H: 67).
- Screens: 72 screens in both themes without a fault.

### Install

1. Keep REV4H or REV3Z ready as a fallback.
2. Flash `NUSA_UV5RH_BOARDV1_REV4R_GNSS_GU_ONEPAGE_TZ_NUSASTYLE_TEST.dat` with your usual updater. Do not switch the radio off while flashing.
3. Check that the radio shows `NUSA TZ`.
4. If the APRS List or reception behaves strangely, do a **Factory Reset / Reset ALL** first.

**Try it on the air:** switch DIGI ON, send a beacon from another radio with the path `WIDE1-1,WIDE2-1`, and look for your callsign with a `*` at the receiving station.

**Only for Board V1.** Board V2: keep using REV2K. Flashing is at your own risk, and you are responsible for your licence and local rules.

---

## Bahasa Indonesia

Firmware untuk **Baofeng UV-5RM / UV-5RH Pro, hardware Board V1** (kode internal `5RH-501-NRF`, hardware v1.0.4), keluarga V2.0.9. Ini patch biner di atas REV4H / NUSA TN. Semua fitur lama tetap ada: ACK pesan otomatis, radar APRS, jam terima di APRS List, SmartBeaconing, Mic-E, dan dua tema.

> **Status: TEST.** Tampilan baru, penerimaan paket, serta jarak dan arah sudah terlihat bekerja di radio pembuat dengan REV4P, build uji sebelumnya dengan layar yang sama dan penerima yang hampir sama. **Digipeater, preamble baru, perbaikan GNSS, dan penanganan sinyal terputus baru diuji di emulator yang menjalankan kode firmware asli.** Laporan dari udara sangat membantu.

### Ringkasnya, dibanding REV4H

| | REV4H | REV4R |
|---|---|---|
| Digipeater (DIGI ON) | tidak pernah mengulang paket | mengulang `WIDE1-1`, `WIDE2-1`, `WIDE2-2` |
| Path beacon | hanya hop pertama yang terkirim | semua hop terkirim |
| Preamble beacon | 0,53 detik | 0,30 detik |
| Galat pembulatan posisi rata-rata | 14 m, selalu ke arah yang sama | 7 m, tanpa geseran tetap |
| Kalimat GNSS yang rusak | bisa menimpa posisi beacon | dibuang |
| Paket dalam satu bukaan squelch | satu | beberapa |
| Tampilan | huruf tebal, ikon sederhana | huruf tipis baru, ikon dan warna baru |

### Digipeater

DIGI ON sudah ada di REV4H, tetapi pemeriksa path-nya mencari nilai yang salah, jadi tidak ada paket yang pernah diulang. Sekarang sudah dibetulkan, dan `WIDE1-1` ditambahkan.

![Path digipeater](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_digipeater_id.png)

- **Cara menyalakan:** buka halaman menu APRS lalu tekan lama **SK2 (PF2)**. Judulnya berubah dari `DIGI OFF` menjadi `DIGI ON`.
- **Setiap radio baru dinyalakan, statusnya selalu OFF.**
- Tetap jalan walau GNSS belum fix. Beacon GPS sendiri tetap menunggu fix.
- Nyalakan hanya bila dibutuhkan. Di dekat digipeater lain, pancar ulang tambahan hanya memenuhi kanal.

### Beacon

Preamble lebih pendek, dan path seperti `WIDE1-1,WIDE2-1` sekarang terkirim lengkap.

![Lama beacon di udara](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_beacon_airtime_id.png)

### GNSS dan posisi

![Galat posisi sebelum dan sesudah](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_position_id.png)

- **Dibulatkan, bukan dipotong:** beacon GPS dan Fixed Beacon tidak lagi meleset sekitar 9 m di tiap sumbu.
- **Checksum diperiksa dulu:** kalimat NMEA yang rusak tidak bisa lagi mengubah posisi beacon.
- **Tidak macet lagi** bila data GNSS pertama setelah menyala terpotong.

### Penerima

![Hasil di TNC Test CD](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_rx_test_cd_id.png)

- Beberapa paket dalam satu bukaan squelch sekarang terbaca semua, bukan hanya satu.
- Sinyal lemah yang terputus di tengah dibuang, tidak ditampilkan sebagai paket rusak.
- Tidak ada paket palsu di keempat track CD.

### Tampilan baru

![Semua layar, Navy dan Day](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_screens_both_themes.png)

Radar di radio pembuat (REV4P, kode layar sama), dengan stasiun berjarak 118 m:

<img src="https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_photo_radar.jpg" width="560" alt="Radar di radio (foto)">

### Perubahan lain sejak REV4H

- SmartBeacon dengan tema Day: rutin bawaan yang menyalakan Weather Alert saat radio menyala dimatikan. Itu dugaan penyebab SmartBeacon tidak memancar setelah radio dinyalakan ulang. Belum dikonfirmasi di radio.
- Kunci tombol (tekan lama `*`) diingat setelah radio dimatikan. Bekerja di emulator, belum dikonfirmasi di radio.

### Perlu diketahui

- **Jangan pakai squelch 0 untuk APRS.** Hanya 2,7 detik pertama setelah squelch terbuka yang dibaca.
- Preamble (0,30 detik) dan ekor (0,20 detik) dikunci di firmware; setelan dari CPS diabaikan.
- Digipeater hanya melihat isian path pertama dan tidak punya penyaring paket ganda.
- FX.25 hanya untuk terima. ACK selalu aktif.

### Cara mengujinya

Semua uji menjalankan kode mesin dari file `.dat` itu sendiri di emulator; audio pancarnya dibaca oleh Direwolf.

- Digipeater: 25 skenario path dari audio masuk sampai audio pancar ulang, ditambah 90 paket acak, semuanya benar.
- Beacon: uncompressed, compressed, Mic-E, dan pesan terbaca Direwolf, dengan 0 sampai 3 hop.
- GNSS: data dipotong di 429 titik berbeda, 0 kali macet (REV4H: 130). 500 kiriman dengan satu byte rusak, 0 posisi salah (REV4H: 67).
- Tampilan: 72 layar di dua tema tanpa kesalahan.

### Pemasangan

1. Siapkan REV4H atau REV3Z sebagai cadangan.
2. Flash `NUSA_UV5RH_BOARDV1_REV4R_GNSS_GU_ONEPAGE_TZ_NUSASTYLE_TEST.dat` dengan updater yang biasa dipakai. Jangan matikan radio saat proses berjalan.
3. Pastikan radio menampilkan `NUSA TZ`.
4. Jika APRS List atau penerimaan terasa aneh, lakukan **Factory Reset / Reset ALL** dulu.

**Coba di udara:** nyalakan DIGI ON, kirim beacon dari radio lain dengan path `WIDE1-1,WIDE2-1`, lalu cari callsign Anda dengan tanda `*` di stasiun penerima.

**Khusus Board V1.** Board V2 tetap memakai REV2K. Flashing dengan risiko sendiri, dan Anda bertanggung jawab atas izin serta aturan setempat.

---

## File and checksums / File dan checksum

`NUSA_UV5RH_BOARDV1_REV4R_GNSS_GU_ONEPAGE_TZ_NUSASTYLE_TEST.dat` (409,680 bytes)

```
SHA-256  d78820930af73d7a565df311dd1336588fb3a5533fdc152500f07f7601cf30b3
MD5      9ce06a777c983d938d5a62c8e05c8f0f
```

Build history (Indonesian) / histori build: `CHANGELOG_GU_to_TZ_id.md`
