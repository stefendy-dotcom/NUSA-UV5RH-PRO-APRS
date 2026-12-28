![REV4R / NUSA TZ](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-APRS/main/docs/rev4r/rev4r_banner.png)

# REV4R / NUSA TZ: a digipeater that works, shorter beacons, better position, new screens

**[English](#english)** · **[Bahasa Indonesia](#bahasa-indonesia)**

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
