<div align="center">
  <img src="[ic_launcher_512.png](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjYmhKfpRO3cfympFFtSAuIAWT8QyPfTGB5CnNuVGtv3iZXgoiITMF8iO3UULn1XaJonvrePKAAIN95XifE6B2ikNiZMByZAwi4dO5PFfJf0qH0LBWzDM5wPC8ntTVDoQeZk9ABRz7usP8gs6e2MC91hkF4bNcRQ98XjrLCCMQrwx1LNWx38lMULpQI-LI/s1600/logo-bot-gemini.png)" alt="NemoAI Logo" width="128" height="128" />

  <h1>NemoAI v1.9.0 Final Release</h1>
  <p><strong>Aplikasi Auto-Responder WhatsApp &amp; Asisten Google Gemini AI Native Android Berbasis NotificationListenerService &amp; RemoteInput</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Version-1.9.0-E50914?style=for-the-badge" alt="Version 1.9.0" />
    <img src="https://img.shields.io/badge/Platform-Android%205.0%2B%20(API%2021--34)-0F0F12?style=for-the-badge&logo=android&logoColor=white" alt="Android API 21-34" />
    <img src="https://img.shields.io/badge/Language-Kotlin%201.9.24-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin 1.9.24" />
    <img src="https://img.shields.io/badge/AI%20Engine-Google%20Gemini%20Multi--Model-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini Multi-Model" />
    <img src="https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  </p>
</div>

---

## Apa Itu NemoAI?

**NemoAI** adalah aplikasi pembalas pesan otomatis untuk **WhatsApp Personal** dan **WhatsApp Business**. Saat ada pesan masuk, NemoAI membalasnya langsung dari HP Anda, tanpa perlu root, emulator, sewa server, apalagi biaya langganan bulanan.

Anda bisa membalas dengan dua cara, dan keduanya boleh dipakai bersamaan:

* **Aturan kata kunci:** Anda menulis sendiri balasan tetap untuk kata tertentu, misalnya "harga" dibalas daftar harga.
* **Asisten Google Gemini AI:** AI yang menjawab sesuai daftar layanan, harga, dan aturan yang Anda tetapkan.

---

## Cocok Untuk

* Pemilik toko online atau jasa yang ingin pelanggan langsung dapat jawaban walau Anda sedang sibuk atau tidur.
* Penjual voucher, pulsa, atau paket internet yang menerima pertanyaan serupa berulang-ulang.
* Siapa saja yang ingin pesan sambutan otomatis untuk kontak baru.

---

## Yang Perlu Disiapkan

* HP Android versi 5.0 ke atas.
* WhatsApp atau WhatsApp Business yang sudah login di HP tersebut.
* **API Key Google AI Studio** (hanya jika ingin memakai Gemini AI, gratis untuk dicoba).
* Koneksi internet (hanya untuk Gemini AI; balasan berbasis kata kunci tetap jalan tanpa internet).

---

## Cara Memasang

1. Unduh file APK NemoAI dari halaman GitHub: [github.com/8XPLOIT/AutoResponder-NemoAI](https://github.com/8XPLOIT/AutoResponder-NemoAI).
2. Buka file APK di HP. Jika diminta, izinkan **pasang dari sumber tidak dikenal** untuk aplikasi yang Anda pakai membuka file tersebut.
3. Ketuk **Pasang**, lalu buka NemoAI.

---

## Pengaturan Awal (Hanya Sekali)

Agar NemoAI bisa membaca pesan masuk dan tetap berjalan, lakukan tiga hal ini saat pertama kali membuka aplikasi:

1. **Aktifkan Izin Akses Notifikasi.** Ketuk tombol *Aktifkan Izin Akses Notifikasi*, cari **NemoAI** di daftar, lalu nyalakan. Jika berhasil, di bagian atas tertulis **Akses Notifikasi Aktif** dengan titik hijau.
2. **Izinkan notifikasi** saat Android menanyakannya (Android 13 ke atas).
3. **Bebaskan optimasi baterai.** Ketuk *Bebas Optimasi Baterai (Latar Belakang)* lalu pilih izinkan, supaya Android tidak mematikan NemoAI saat layar mati.

---

## Mengenal Layar Utama

| Bagian | Fungsinya |
| :--- | :--- |
| **Logo / nama NemoAI** | Ketuk untuk membuka situs NemoAI. |
| **Tombol bulan / matahari** | Ganti tampilan antara mode **gelap** dan **terang**. |
| **Import / Export** | Simpan cadangan aturan Anda, atau pulihkan dari file. |
| **Google Gemini AI** | Menampilkan status AI. Ketuk **Setelan AI >** untuk mengisi API Key dan mengatur AI. |
| **Switch Gemini** | Menyalakan atau mematikan balasan oleh Gemini AI. |
| **Switch "aturan rule autoreply"** | Menjeda atau menyalakan **semua** aturan balasan sekaligus. Saat dijeda, NemoAI tidak membalas apa pun, tetapi pengaturan tiap aturan tidak berubah. |
| **Aturan Balasan** | Daftar aturan Anda. Ketuk **+ Tambah** untuk membuat aturan baru. |
| **Tulisan di bawah layar** | Ketuk untuk melihat info aplikasi, lengkap dengan tombol **QRIS** dan **GITHUB**. |

---

## Membuat Aturan Balasan

Ketuk **+ Tambah**, lalu isi:

1. **Label / Catatan:** nama aturan agar mudah dikenali (opsional).
2. **Pesan Masuk:** kata kunci yang ingin dibalas. Untuk beberapa kata kunci sekaligus, pisahkan dengan `//`, misalnya `harga // info paket // menu`.
3. **Mode pencocokan:** cara NemoAI mencocokkan pesan dengan kata kunci (lihat tabel di bawah).
4. **Pesan Balasan:** isi balasan Anda. Ketuk **+ Tambah Pesan** untuk membuat beberapa balasan.
5. **Simpan.**

NemoAI memeriksa aturan dari **atas ke bawah** dan berhenti di **aturan pertama yang cocok**. Letakkan aturan yang paling spesifik di atas. Gunakan tombol panah di tiap aturan untuk mengatur urutan.

### Pilihan Mode Pencocokan

| Mode | Kapan Dipakai | Contoh |
| :--- | :--- | :--- |
| **Exact match** | Dibalas hanya jika pesan **persis sama** dengan kata kunci (huruf besar/kecil tidak berpengaruh). | Kata kunci `harga` membalas "harga", tapi tidak membalas "berapa harga paketnya?". |
| **Similarity match** | Dibalas jika pesan **mengandung atau mirip** kata kunci, termasuk salah ketik. | `assalamualaikum` tetap cocok dengan "asalamualaikum kak". |
| **Pattern matching** | Memakai tanda bintang untuk pola kalimat. `*` = karakter apa saja, `+` = minimal satu karakter, `?` = satu karakter. | `*voucher*` cocok dengan "beli voucher wifi". |
| **Expert pattern (RegEx)** | Untuk pengguna mahir yang butuh pola rumit seperti kode pesanan. | `^ORDER-[0-9]{4}$` cocok dengan "ORDER-1024". |
| **Welcome message** | Pesan sambutan otomatis saat seseorang **pertama kali** menghubungi Anda (tidak diulang dalam 24 jam). | "Halo! Selamat datang, ketik MENU untuk melihat daftar info." |

Di editor aturan ada tombol bantuan untuk setiap mode, jadi Anda bisa membaca penjelasan dan contohnya langsung di aplikasi.

### Pengaturan Tambahan pada Aturan

* **Beberapa balasan:** pilih mode **All** (semua balasan dikirim berurutan) atau **Random** (satu balasan dipilih acak, supaya tidak terkesan kaku).
* **Jeda balasan:** atur berapa detik NemoAI menunggu sebelum membalas agar terasa lebih natural.
* **Target penerima:** balas **Personal**, **Grup**, atau **Semua**.
* **Kontak spesifik / kontak diabaikan:** balas hanya ke kontak tertentu, atau jangan pernah balas kontak tertentu.
* **Submenu:** buat balasan berjenjang. Misalnya pelanggan mengetik "menu", lalu memilih angka `1` atau `2` untuk mendapat balasan lanjutan.
* **Gunakan Gemini AI pada aturan ini:** isi pesan balasan menjadi bahan pengetahuan untuk AI, bukan balasan tetap.

### Variabel Otomatis

Sisipkan variabel di dalam balasan, dan NemoAI akan menggantinya saat membalas. Ketuk tombol variabel di editor untuk menyisipkannya.

| Variabel | Akan Berubah Menjadi |
| :--- | :--- |
| `%first_name%` | Nama depan pengirim |
| `%name%` | Nama lengkap pengirim |
| `%message%` | Isi pesan yang diterima |
| `%day_of_week%` | Nama hari, mis. Senin |
| `%date%` | Tanggal, mis. 14/12/2026 |
| `%time%` | Jam saat ini |
| `%battery%` | Persentase baterai HP Anda |
| `<#>` | Pemisah agar balasan terkirim sebagai beberapa gelembung chat |

Contoh: `Halo %first_name%! Hari ini %day_of_week%, toko buka sampai jam 9 malam.`

Daftar variabel lengkap (jam, bulan, tahun, dan lainnya) tersedia sebagai tombol di editor aturan.

---

## Memakai Google Gemini AI

1. Buat **API Key** di [Google AI Studio](https://aistudio.google.com/).
2. Di layar utama, ketuk **Setelan AI >**.
3. Tempel API Key, lalu pilih model Gemini yang diinginkan.
4. Isi **Prompt Aturan / Skills** untuk membatasi AI. Contoh: *"Kamu adalah CS toko X. Hanya jawab pertanyaan seputar harga dan stok."* Semakin jelas isinya, semakin rapi jawaban AI.
5. Ketuk **Tes AI** untuk memastikan koneksi berhasil, lalu **Simpan & Aktifkan**.

Pilihan lain di pengaturan AI:

* **Gunakan Gemini untuk semua pesan** jika tidak ada aturan yang cocok.
* **Balasan cadangan otomatis:** jika Gemini sedang sibuk atau internet putus, NemoAI tetap membalas dengan pesan cadangan yang Anda tulis, sehingga pelanggan tidak diabaikan.
* **Reset Sesi:** menghapus ingatan percakapan AI jika Anda ingin mulai dari awal.

Jika model utama sedang padat, NemoAI otomatis mencoba model Gemini lain sebelum memakai pesan cadangan.

---

## Cadangan & Pindah HP (Export / Import)

* **Export:** ketuk *Export*, lalu pilih **CSV** (kompatibel dengan AutoResponder.AI) atau **JSON** (cadangan lengkap termasuk pengaturan AI).
* **Import:** ketuk *Import* dan pilih file. Pilih **Gabungkan** untuk menambahkan ke aturan yang ada, atau **Timpa Semua** untuk menggantinya.

Sebaiknya lakukan export secara berkala, terutama sebelum ganti HP atau mereset HP.

---

## Tips Agar NemoAI Selalu Aktif

* Pastikan **Akses Notifikasi Aktif** di bagian atas aplikasi.
* Jangan "swipe tutup paksa" NemoAI dari daftar aplikasi terbaru. Di beberapa HP (Xiaomi, Oppo, Vivo, Samsung, dan lainnya), kunci aplikasi di daftar terbaru dan izinkan **autostart** di pengaturan HP.
* Biarkan optimasi baterai dibebaskan untuk NemoAI.
* Pastikan WhatsApp menampilkan **notifikasi pesan** (jangan dimatikan atau disenyapkan total). NemoAI membaca balasan dari notifikasi tersebut.

---

## Pertanyaan yang Sering Diajukan

**NemoAI tidak membalas pesan. Apa yang harus dicek?**
Cek berurutan: (1) Akses Notifikasi sudah Aktif, (2) switch "aturan rule autoreply" dalam posisi menyala, (3) aturan yang dituju menyala dan tidak diabaikan oleh pengaturan kontak, (4) notifikasi WhatsApp muncul di HP, (5) optimasi baterai sudah dibebaskan.

**Gemini tidak menjawab.**
Pastikan API Key benar, internet aktif, dan switch Gemini menyala. Ketuk *Setelan AI >* lalu **Tes AI** untuk melihat pesan kesalahannya.

**Apakah akun WhatsApp saya bisa diblokir?**
NemoAI memakai fitur notifikasi resmi Android dan tidak mengubah WhatsApp. Meski begitu, WhatsApp bisa membatasi akun yang mengirim pesan massal atau terlalu agresif, jadi gunakan jeda balasan yang wajar dan hindari balasan berlebihan.

**Apakah pesan saya dikirim ke server pihak lain?**
Aturan dan pengaturan Anda tersimpan di HP. Pesan hanya dikirim ke Google ketika Gemini AI diaktifkan, supaya AI bisa menyusun jawaban. Jika Anda hanya memakai aturan kata kunci, tidak ada pesan yang keluar dari HP Anda.

**Bisa dipakai di dua WhatsApp sekaligus (Personal dan Business)?**
Bisa. NemoAI membaca notifikasi dari keduanya.

---

## Dukung NemoAI

NemoAI gratis. Jika aplikasi ini membantu, Anda bisa mendukung pengembangannya lewat tombol **QRIS** di kotak info aplikasi (ketuk tulisan di bagian bawah layar utama). Laporan masalah dan saran bisa disampaikan lewat tombol **GITHUB** di kotak yang sama.

> Untuk contoh rules: download di folder CONTOH ATURAN hehe

---

<div align="center">
  <p><strong>NemoAI v1.9.0 for WhatsApp by 8XPLOIT</strong></p>
  <p>Dikembangkan oleh <strong>Kapten Nemo (@nemospiritgeek)</strong></p>
</div>
