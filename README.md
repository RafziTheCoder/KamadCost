# KamadMACost – Aplikasi Pencatat Keuangan Offline (Android)

Aplikasi sederhana untuk mencatat **dana masuk, pengeluaran harian, tabungan, dan dana darurat**, lengkap dengan grafik, rekap PDF, dan tema yang bisa diganti. Semua data tersimpan **di HP Anda sendiri**. Tidak ada server, tidak perlu akun, dan berjalan **tanpa internet**.

**Rumus sisa dana**

```
Sisa Dana = Total Dana Masuk − Total Pengeluaran − Total Tabungan − Total Dana Darurat
```

---

## 1. Isi paket

| Berkas | Fungsi |
|---|---|
| `index.html` | Seluruh aplikasi (tampilan, grafik, pembuat PDF) dalam satu berkas |
| `manifest.json` | Data agar bisa dipasang seperti aplikasi (nama, ikon, warna) |
| `sw.js` | Menyimpan aplikasi di HP agar jalan offline |
| `icon-192.png`, `icon-512.png` | Ikon aplikasi biasa (bertuliskan KM) |
| `icon-maskable-192.png`, `icon-maskable-512.png` | Ikon penuh tanpa latar putih (Android memotongnya jadi bulat/kotak membulat) |
| `README.md` | Panduan ini |

Tidak ada pustaka luar. Grafik dan PDF dibuat langsung oleh kode di `index.html`, jadi tidak butuh internet saat dipakai.

---

## Catatan: aplikasi ini terpisah dari Rafzi Cost

KamadMACost adalah salinan mandiri. Jika Anda juga memasang Rafzi Cost dari akun GitHub yang sama:
- Pakai **repository GitHub yang berbeda** (misalnya `kamadmacost`), sehingga alamatnya berbeda dan Android memasangnya sebagai aplikasi kedua.
- **Datanya terpisah.** Kunci penyimpanan, basis data foto, dan cache KamadMACost memakai nama sendiri, jadi catatan kedua aplikasi tidak bercampur.
- Untuk memindahkan data dari satu aplikasi ke yang lain: di aplikasi asal 🎨 → **Ekspor**, di aplikasi tujuan 🎨 → **Impor**.

---

## 2. Fitur

- **Catat** dana masuk, pengeluaran (dengan kategori), tabungan, dan dana darurat. Tombol **+** di tengah bawah.
- **Foto bukti pengeluaran** (opsional): di formulir Pengeluaran ketuk **📷 Ambil foto** (kamera) atau **🖼 Pilih dari galeri**. Foto dikecilkan otomatis, disimpan di HP, bisa diperbesar dengan mengetuknya atau dihapus dengan ✕. Catatan yang punya foto bertanda 📷. Foto ikut masuk cadangan Ekspor/Impor, tetapi tidak dicetak di PDF.
- **Ubah / hapus** catatan. Ketuk catatan untuk mengubah, atau ketuk ikon 🗑 (ketuk dua kali agar tidak terhapus tidak sengaja).
- **Beranda**: sisa dana, total tiap jenis, diagram pembagian dana masuk bulan ini, dan catatan terbaru.
- **Riwayat**: semua catatan, bisa difilter per jenis dan per bulan.
- **Grafik**
  - *Pengeluaran*: harian, mingguan, bulanan, tahunan (grafik gelombang emas) plus cincin kategori.
  - *Tabungan*: grafik batang kapsul bergambar koin, per bulan secara bawaan.
  - *Dana Darurat*: grafik lollipop, per bulan secara bawaan.
  - Tabungan dan dana darurat bisa dipilah per **Tanggal / Bulan / Tahun**, dengan pilihan bulan atau tahun di bawahnya.
  - Ketuk titik atau batang untuk melihat nilai tepatnya.
- **Excel pengeluaran**: di tab Rekap ketuk **📊 Unduh Excel Pengeluaran**. Rentang dipilih lewat tombol cepat (Hari ini / Minggu ini / Bulan ini / Bulan lalu / Tahun ini / Semua) atau dua tanggal bebas. File `.xlsx` hanya berisi satu tabel: Tanggal, Jenis Pengeluaran, Keterangan Pengeluaran, Nominal Pengeluaran, dan baris Total Pengeluaran di bawahnya. Dibuat langsung di HP tanpa internet.
- **Rekap PDF**: pilih rentang tanggal (atau tombol cepat Bulan ini / Bulan lalu / Tahun ini / Semua), lalu **Unduh Rekap PDF**. PDF berisi ringkasan, pengeluaran per kategori, grafik pengeluaran, dan daftar transaksi.
- **Target tabungan**: di tab **Grafik** pilih chip **🎯 Target** (atau ketuk kartu target di Beranda), lalu **Buat target tabungan**. Isi jumlah target dan rentang waktu (maksimal 5 tahun). Aplikasi menghitung semua catatan **Tabungan** bertanggal dalam rentang itu dan menampilkan:
  - lingkaran persen tercapai, sisa target, sisa waktu, jalur ideal hari ini, dan setoran yang diperlukan per bulan;
  - grafik batang setoran tiap bulan dan grafik garis kemajuan kumulatif (persen) dibandingkan jalur target;
  - tabel rekap tiap bulan (setoran, kumulatif, persen);
  - setelah batas waktu lewat, **analisis singkat penyebab selisih** (konsistensi setoran, bulan terlemah, arus dana masuk dan pengeluaran, kategori terbesar, saran). Analisis dibuat otomatis dari catatan Anda, jadi hasilnya hanya sebaik data yang dicatat.
  - Boleh membuat lebih dari satu target dan berpindah lewat daftar **Pilih target**. Target ikut masuk cadangan Ekspor/Impor.
- **Tema** (ikon 🎨 di kanan atas): Biru Laut (bawaan, ornamen garis emas dan putih), Satu Warna, Gradien (dua warna + arah), atau Foto dari galeri sebagai latar.
- **Cadangan data**: di menu 🎨 ada **Ekspor** (berkas `.json`) dan **Impor**.

---

## 3. Cara A – Pasang langsung dari Chrome (paling mudah, tanpa APK)

Cara ini butuh internet **satu kali saja** untuk memasang. Setelah itu aplikasi berjalan offline sepenuhnya.

Chrome hanya mengizinkan pemasangan dari alamat **https**, jadi berkas perlu ditaruh di internet dulu. Pilih salah satu:

### A1. Netlify Drop (tercepat, sekitar 2 menit)

1. Di komputer, **ekstrak** `KamadMACost.zip` sehingga ada folder `KamadMACost` berisi 6 berkas di atas.
2. Buka **https://app.netlify.com/drop** di browser komputer.
3. **Seret folder `KamadMACost`** ke kotak yang tersedia. Tunggu hingga muncul alamat seperti `https://nama-acak.netlify.app`.
4. Situs yang diunggah tanpa akun biasanya hanya aktif sementara. Buat akun gratis (atau masuk) dan klaim situs itu agar alamatnya permanen.
5. Lanjut ke bagian **Pasang di HP** di bawah.

### A2. GitHub Pages (gratis, permanen)

1. Buat akun di https://github.com, lalu **New repository** (nama bebas, misalnya `kamadmacost`, pilih *Public*).
2. Klik **uploading an existing file**, unggah **semua isi** folder `KamadMACost` (bukan foldernya), lalu **Commit changes**.
3. Buka **Settings → Pages**. Pada *Branch* pilih `main` dan folder `/ (root)`, lalu **Save**.
4. Tunggu 1–3 menit. Alamatnya `https://NAMA-ANDA.github.io/kamadmacost/`.
5. Lanjut ke **Pasang di HP**.

> Repository publik berarti berkas aplikasi bisa dilihat orang lain, tetapi **data keuangan Anda tidak ikut**. Data hanya ada di HP Anda.

### Pasang di HP

1. Di HP Android, buka alamat tadi di **Chrome**.
2. Ketuk menu **⋮** (titik tiga) di kanan atas, lalu pilih **Instal aplikasi** (atau **Tambahkan ke layar utama**, lalu **Instal**).
3. Ikon **KamadMACost** muncul di layar utama dan di daftar aplikasi.
4. **Buka sekali** aplikasi itu selagi online, supaya semua berkas tersimpan di HP.
5. Tes offline: aktifkan **mode pesawat**, lalu buka KamadMACost. Aplikasi harus tetap terbuka dan berfungsi.

Berkas PDF yang diunduh dari aplikasi ini tersimpan di folder **Download** HP (lihat notifikasi unduhan Chrome).

---

## 4. Cara B – Jadikan berkas APK sendiri (Android Studio + Capacitor)

Pakai cara ini jika ingin berkas `.apk` yang bisa dipasang langsung atau dibagikan. **Sekali dibuat, tidak butuh internet sama sekali.** Dikerjakan di komputer (Windows / macOS / Linux).

### Persiapan (sekali saja)

1. Pasang **Node.js versi LTS** dari https://nodejs.org. Cek dengan `node -v` di terminal atau CMD.
2. Pasang **Android Studio** dari https://developer.android.com/studio. Saat pertama dibuka, biarkan ia mengunduh **Android SDK** (ikuti wizard sampai selesai). JDK sudah termasuk di dalamnya.

### Langkah pembuatan

Buka terminal (Windows: *Command Prompt* atau *PowerShell*), lalu jalankan satu per satu.

```bash
# 1. Buat folder proyek
mkdir kamadmacost-app
cd kamadmacost-app
npm init -y

# 2. Pasang Capacitor dan plugin untuk menyimpan/membagikan PDF
npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor/filesystem @capacitor/share

# 3. Inisialisasi (nama aplikasi, id paket, folder web)
npx cap init "KamadMACost" com.kamadmacost.app --web-dir=www
```

4. Buat folder `www` di dalam `kamadmacost-app`, lalu **salin 6 berkas** (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md` boleh tidak) ke dalam `www`.

```bash
# 5. Tambahkan platform Android dan sinkronkan berkas web
npx cap add android
npx cap sync android

# 6. Buka proyek di Android Studio
npx cap open android
```

7. Di Android Studio, tunggu proses **Gradle sync** selesai (bilah progres di bawah, bisa beberapa menit pertama kali).
8. Buat APK lewat menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
9. Setelah selesai, klik **locate** pada notifikasi di pojok kanan bawah. Berkasnya ada di:
   `kamadmacost-app/android/app/build/outputs/apk/debug/app-debug.apk`

### Pasang APK di HP

1. Kirim `app-debug.apk` ke HP (kabel USB, WhatsApp ke diri sendiri, Google Drive, dll).
2. Buka berkas itu di HP. Jika diminta, izinkan **Instal aplikasi dari sumber ini** untuk aplikasi pengelola berkas yang Anda pakai.
3. Ketuk **Instal**, lalu buka **KamadMACost**.

### Izin kamera pada APK

Agar tombol **Ambil foto** bisa membuka kamera di APK, buka `android/app/src/main/AndroidManifest.xml` di Android Studio dan tambahkan baris ini di dalam `<manifest>` (di atas `<application>`), lalu bangun ulang APK:

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

Saat pertama dipakai, Android akan meminta izin kamera. Pilih **Izinkan**. Tombol **Pilih dari galeri** tidak perlu izin ini. Di Cara A (Chrome), izin kamera diminta Chrome saat pertama kali dipakai.

### Mengganti ikon APK (opsional)

Di Android Studio: klik kanan folder `app/src/main/res` → **New → Image Asset** → pilih `icon-512.png` pada *Foreground layer* → **Next → Finish**. Bangun ulang APK (langkah 8).

### APK untuk dibagikan luas (opsional)

APK *debug* sudah cukup untuk pemakaian pribadi. Untuk versi rilis bertanda tangan: **Build → Generate Signed Bundle / APK → APK**, buat *keystore* baru, **simpan berkas keystore dan sandinya baik-baik**, lalu pilih varian *release*.

### Perilaku unduh PDF di versi APK

Di APK, PDF disimpan ke folder **Documents** HP dan lembar **Bagikan** muncul, jadi Anda bisa langsung membuka atau mengirimnya. Jika penyimpanan langsung ditolak oleh versi Android Anda, lembar Bagikan tetap muncul dan Anda bisa memilih **Simpan ke Drive / Berkas**.

---

## 5. Cara memakai

1. **Catat dana masuk dulu** (gaji, uang saku, dll): ketuk **+**, pilih **Dana Masuk**, isi jumlah dan tanggal, **Simpan**.
2. Catat **Pengeluaran** setiap hari dan pilih kategorinya. Catatan teks boleh dikosongkan.
3. Pindahkan uang ke **Tabungan** atau **Dana Darurat** dengan memilih jenis itu di formulir. Jumlahnya langsung mengurangi Sisa Dana.
4. Lihat **Grafik** untuk perkembangan. Pada tab Tabungan/Dana Darurat, ganti *Tanggal / Bulan / Tahun* untuk memilah tampilannya.
5. Di tab **Rekap**, pilih rentang tanggal lalu ketuk **Unduh Rekap PDF**.
6. Buat **target tabungan** di Grafik → 🎯 Target. Catat setoran lewat jenis **Tabungan** seperti biasa, dan kemajuannya terhitung otomatis.
7. Ubah tampilan lewat ikon **🎨**.

---

## 6. Menjaga data tetap aman

- Data disimpan di penyimpanan browser/aplikasi di HP. **Jangan** pilih "Hapus data situs/aplikasi" atau "Hapus data" pada pengaturan Chrome atau aplikasi KamadMACost, karena semua catatan ikut hilang.
- Membuang (uninstall) aplikasi juga menghapus datanya.
- **Buat cadangan rutin**: ikon 🎨 → **Ekspor**. Simpan berkas `.json` di Google Drive atau kirim ke WhatsApp sendiri.
- Pindah HP atau pulihkan data: pasang aplikasi, ikon 🎨 → **Impor**, pilih berkas `.json`. Impor **menggantikan** semua data yang ada.
- Foto latar disimpan terkompresi di HP. Foto sangat besar dikecilkan otomatis.

---

## 7. Memperbarui / mengubah aplikasi

Aplikasi menyimpan salinan sendiri di HP, jadi perubahan pada `index.html` tidak langsung muncul.

1. Ubah baris `const V = 'kamadmacost-v1';` di `sw.js` menjadi `kamadmacost-v2` (naikkan angkanya tiap kali memperbarui).
2. Unggah ulang berkas ke Netlify/GitHub (Cara A), atau jalankan `npx cap sync android` lalu bangun APK lagi (Cara B).
3. Di HP, buka aplikasi dua kali saat online (yang pertama mengunduh versi baru, yang kedua memakainya). Data lama tetap aman.

---

## 8. Pemecahan masalah

| Masalah | Solusi |
|---|---|
| Menu **Instal aplikasi** tidak muncul di Chrome | Pastikan alamatnya **https://**, dibuka di **Chrome** (bukan browser bawaan lain), halaman sudah dimuat penuh. Muat ulang sekali lalu coba lagi. |
| Aplikasi kosong saat offline | Buka aplikasi sekali saat online, tunggu beberapa detik, lalu tutup dan coba lagi. |
| Tombol PDF tidak mengunduh | Pastikan Chrome tidak memblokir unduhan. Cek izin: Chrome → Pengaturan situs → Unduhan otomatis → Izinkan. |
| Foto latar gagal diterapkan | Penyimpanan penuh. Pilih foto yang lebih kecil, atau hapus foto lama lewat 🎨 → Foto → Hapus foto. |
| Tulisan sulit dibaca di atas foto | Di 🎨 → Foto, geser penggeser **Gelapkan foto**. |
| Android Studio: *SDK location not found* | Buka **File → Settings → Languages & Frameworks → Android SDK**, pasang SDK yang disarankan, lalu **Gradle sync** ulang. |
| `npx cap` tidak ditemukan | Pastikan perintah dijalankan di dalam folder `kamadmacost-app` dan `npm install` selesai tanpa galat. |
| Saat membuat APK ada galat Gradle/JDK | Gunakan JDK bawaan Android Studio: **File → Settings → Build Tools → Gradle → Gradle JDK**, pilih *jbr* / *Embedded JDK*. |

---

## 9. Ikon masih berlatar putih

Android memberi latar putih pada ikon yang tidak ditandai *maskable*. Paket ini sudah menyertakan ikon maskable. Jika ikon di HP masih putih:

1. Pastikan kelima berkas ikon dan `manifest.json` terbaru sudah diunggah, dan `sw.js` bernomor versi baru.
2. **Ekspor cadangan** (ikon 🎨), lalu **copot** aplikasi dari HP dan **pasang ulang** lewat Chrome (menu ⋮ → **Instal aplikasi**).
3. Pilih **Instal aplikasi**, bukan **Tambahkan ke layar utama**. Pintasan biasa tidak memakai ikon maskable.
4. Jika Anda mengganti ikon sendiri, beri ruang kosong sekitar 20% di tepi, dan isi seluruh kotak gambar dengan warna latar (tanpa bagian transparan).
