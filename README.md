# Nadia & Rizky — Wedding Invitation Template

Template undangan pernikahan digital berbahasa Indonesia dengan dua tema yang bisa diganti: **Earthy Elegan** dan **Floral Pastel**. Satu file `index.html` tanpa build step, dibangun sebagai karya portofolio.

**Live demo:** https://yanuarmdhn.github.io/wedding-invitation-template/
**Nama tamu personal:** tambahkan `?to=Nama+Tamu` pada tautan, misalnya `?to=Bapak/Ibu+Yanuar`.

## Preview

### Sampul Mobile — Earthy Elegan
![Sampul mobile Earthy](screenshots/preview-mobile.png)

### Desktop
![Preview desktop](screenshots/preview-desktop.png)

### Isi Undangan — Earthy
![Earthy terbuka](screenshots/earthy-open.png)

### Tema Floral Pastel
![Floral mobile](screenshots/floral-mobile.png)

## Fitur

- Sampul pembuka dengan nama tamu dari parameter `?to=` dan tombol Buka Undangan
- Musik instrumental yang dihasilkan di browser (WebAudio) dengan tombol mute, tanpa file audio dan tanpa lisensi lagu komersial
- Salam pembuka dan kutipan QS Ar-Rum 21
- Mempelai berilustrasi SVG beserta nama orang tua dan tautan Instagram
- Countdown hari H
- Kartu Akad dan Resepsi: tanggal, jam, alamat, tautan Google Maps, unduhan kalender `.ics`
- Kisah cinta, galeri ilustrasi dengan lightbox
- RSVP kehadiran, jumlah tamu, dan sesi
- Ucapan dan doa dari tamu
- Amplop digital: QRIS, transfer bank, e-wallet dengan tombol salin nomor
- Dress code, live streaming, penutup
- Navigasi bawah lima menu khas undangan digital, aman dari navigation bar ponsel
- Dua tema dalam satu file: Earthy Elegan (krem, sage, terracotta) dan Floral Pastel (putih, pink lembut, emas tipis)

## Menyesuaikan

Ganti nama mempelai, orang tua, tanggal, venue, nomor rekening, dan tautan di dalam `index.html`. Ilustrasi mempelai dan galeri adalah SVG yang bisa diganti foto pasangan. Tema bawaan diatur lewat atribut `data-theme` pada elemen `html` (`earthy` atau `floral`).

## Catatan

Template statis satu file. RSVP dan ucapan tersimpan di browser selama sesi; untuk pemakaian sungguhan keduanya memerlukan backend atau Google Sheets agar terkumpul untuk mempelai.
