# Analisis Video Referensi Portofolio

- **Sumber video**: `https://vt.tiktok.com/ZSGMTVhxH/` (TikTok `@ekawahyumaulidan`, ID `7705234156321541394`, durasi `42.07s`, resolusi `1072×576` @ 30fps)
- **Subjek dalam video**: Rekaman layar browser desktop membuka `ekawahyu-portofolio.vercel.app`
- **Metode pengamatan**: Ekstraksi 42 frame (`1 fps`, `s_01.jpg`–`s_42.jpg`) dan inspeksi visual langsung seluruh frame + crop area navigasi.

---

## 1. Tampilan Awal / Hero Section (`s_01`–`s_03`)
- **Detik 1–2 (`s_01`–`s_02`)**: Pemandangan alam full-viewport (`100vh`) menampilkan bingkai siluet pepohonan & dedaunan di kiri-kanan-bawah, gunung bersalju dengan cahaya matahari di puncak, dan siluet seseorang membelakangi kamera menghadap gunung. Belum ada judul teks, badge, atau tombol CTA.
- **Detik 3 (`s_03`)**: Kamera/viewport melakukan zoom-in melewati bingkai pohon; muncul teks raksasa putih rata tengah **`WELCOME TO MY`** (baris 1) dan **`PORTFOLIO`** (baris 2).
- **Depth layering**: Sosok orang di tengah berada **di depan** layer tulisan `WELCOME TO MY PORTFOLIO` (sebagian huruf tertutup tubuh/bahu).
- **Elemen yang TIDAK ada di Hero**: Tidak ada badge eyebrow, tidak ada kartu avatar/identitas, tidak ada paragraf subjudul, tidak ada tombol CTA, dan tidak ada teks `SCROLL`.

## 2. Background & Efek Visual
- **Hero**: Foto lanskap alam + efek zoom-in saat transisi awal; **tidak ada** jaringan garis/partikel 3D (seperti Vanta NET) di Hero.
- **Section gelap (`About Me`, `Education & Experience`, `Folders`, transisi `PORTOFOLIO`)**: Warna navy sangat gelap (sekitar `#040a14`–`#07101e`) dengan pola garis **kontur topografi** tipis samar. Tidak ada glowing orb warna-warni.
- **Section terang (`Portfolio Detail`, `Galeri Foto`, `Contact`)**: Latar putih/abu sangat terang (sekitar `#f8fafc`–`#ffffff`) dengan pola **kontur topografi** tipis abu-abu halus yang konsisten.

## 3. Posisi Foto Profil / Objek Utama
- **Di Hero (`s_01`–`s_03`)**: Siluet orang berdiri membelakangi kamera di tengah bawah lanskap gunung.
- **Di About (`s_06`–`s_13`)**: Foto portrait cutout **tanpa frame/kotak/border** di kolom tengah (jas biru, kemeja putih), tepi bawah memudar halus (*fade-out*) menyatu ke background gelap.
- **Di Galeri (`s_35`–`s_36`)**: Kumpulan foto aktivitas berbentuk kartu polaroid/rounded miring yang menyebar di atas latar terang sebelum bagian Contact.
- **Di Contact / Find Me (`s_42`)**: 1 foto portrait/kegiatan di bagian bawah kartu `Find Me`.

## 4. Susunan Tulisan, Ukuran Font, & Tipografi
- **Font**: Sans-serif geometris/humanis modern (mirip Plus Jakarta Sans / Inter). Tidak terlihat font monospace bernomor section (`01`, `02`, dst.).
- **Hero**: Judul all-caps sangat besar (`WELCOME TO MY PORTFOLIO`), 2 baris rata tengah, putih solid.
- **About (`s_05`–`s_12`)**:
  - Heading section `About Me` rata tengah di atas (`s_05`).
  - Kolom kiri: `Hi, I'm` (biru terang) di atas nama putih besar bold (`Eka Wahyu Maulidan`).
  - Kolom kanan: 1 paragraf deskripsi singkat rata kiri (tanpa chip/tag).
- **Transisi `PORTOFOLIO` (`s_27`–`s_28`)**: Teks all-caps ekstra lebar/tebal `PORTOFOLIO` mengisi hampir seluruh lebar layar sebelum membesar dan masuk ke latar terang.
- **Detail (`s_30`–`s_34`)**: Watermark/judul `Portfolio` besar berwarna abu lembut di belakang barisan tab.

## 5. Warna Dominan & Aksen
- **Mode gelap (bagian atas)**: Latar navy gelap (`~#050b16`), teks putih (`#ffffff`), teks sekunder abu kebiruan.
- **Mode terang (bagian bawah)**: Latar putih/off-white (`~#f8fafc`), kartu putih bersih dengan bayangan lembut, teks gelap (`~#111827`), input form abu muda (`~#f3f4f6`).
- **Aksen utama**: Biru royal solid (`~#2563eb` / `#2b67eb`) untuk pill menu aktif, `Hi, I'm`, tombol `View CV`, `<> View Projects`, tab aktif, tombol panah carousel, tombol `Details →`, dan `Kirim Pesan` / `Kirim Komentar`.

## 6. Navigasi & Menu
- **Bentuk**: Floating pill horizontal terpusat di atas layar.
- **Item menu**: Hanya **4 tautan** — `Home`, `About`, `Portfolio`, `Contact`. Tidak ada `Journey`, tidak ada avatar di dalam navbar, dan tidak ada ikon/link `Login Admin`.
- **Indikator maskot**: Ikon bulat putih kecil berwajah 2 mata + penunjuk belah ketupat menempel tepat di atas tab yang sedang aktif (`Home` → `About` → `Portfolio` → `Contact`).
- **Adaptasi warna**: Pill gelap transparan saat berada di section gelap (`s_01`–`s_28`), berubah menjadi pill putih frosted berbayang halus dengan teks gelap saat memasuki section terang (`s_30`–`s_42`).

## 7. Susunan Setiap Section (Urutan Atas → Bawah)
1. **Hero (`s_01`–`s_03`)**: Lanskap gunung + siluet + `WELCOME TO MY PORTFOLIO` di belakang subjek.
2. **About Me (`s_05`–`s_13`)**: Heading `About Me`, lalu grid 3 kolom (`Hi, I'm [Nama] + View CV` | `Foto cutout` | `Paragraf bio + <> View Projects`).
3. **Education & Experience (`s_14`–`s_19`)**: Grid 2 kolom sejajar di latar gelap (tanpa section `Skill & Tools` dan tanpa pita `Marquee` di antaranya). Tiap item punya indikator angka lingkaran (`1`, `2`, dst.), logo/ikon instansi, judul, sub-info, dan badge tahun di kanan.
4. **3 Folder Portfolio (`s_20`–`s_26`)**: 3 folder glassmorphic gelap sejajar (`6 Projects`, `6 Certificates`, `5 Awards`) dengan tombol titik tiga `ooo` di pojok kanan bawah.
5. **Transition Title `PORTOFOLIO` (`s_27`–`s_29`)**: Teks raksasa `PORTOFOLIO` zoom-in lalu berganti latar ke putih penuh.
6. **Portfolio Tabs & Carousel (`s_30`–`s_34`)**: Tab lebar (`<> Projects`, `Certificates`, `Awards`) + carousel kartu horizontal + tombol panah bulat biru `<` `>` di kiri/kanan.
   - Kartu Project: thumbnail, judul, deskripsi 2–3 baris, tombol biru `Details →`.
   - Kartu Certificate / Award: gambar sertifikat dalam frame putih, tombol `View Certificate` muncul overlay di tengah saat hover.
7. **Galeri Foto Scattered (`s_35`–`s_36`)**: Kartu foto miring tersebar di latar putih berkontur.
8. **Contact & Komentar (`s_37`–`s_42`)**: Layout 2 kolom berbasis kartu Bento putih:
   - Kiri atas: Kartu **Hubungi** (input `Nama Anda`, `Email Anda`, `Pesan Anda` + tombol `Kirim Pesan`).
   - Kiri bawah: Kartu **Find Me** (LinkedIn, Instagram, GitHub, TikTok + foto kegiatan di bagian bawah kartu).
   - Kanan atas: Kartu **Tulis Komentar** (`Nama`, `Komentar`, upload `Foto Profil (opsional)`, tombol `Kirim Komentar`).
   - Kanan bawah: Kartu **Komentar (87)** berisi daftar komentar & tanggal.
9. **Footer (`s_42`)**: Teks copyright satu baris rata tengah di atas latar terang (`© 2026 Eka Wahyu™. All Rights Reserved.`).

## 8. Animasi Saat Halaman Dibuka
- Video mulai dari `s_01` yang sudah menampilkan lanskap Hero dan navbar aktif di `Home` (tidak menampilkan preloader sebelum `s_01`).
- Di `s_03` terjadi pembesaran/zoom-in frame pepohonan dan kemunculan teks `WELCOME TO MY PORTFOLIO`.

## 9. Animasi Saat Halaman Di-scroll
- Scroll Hero → About Me (`s_03`–`s_05`): Transisi gelap ke heading `About Me`.
- Timeline Education & Experience (`s_14`–`s_19`): Item yang aktif/disorot terang (angka lingkaran putih solid), item lainnya tampak redup hingga tersorot.
- Folder (`s_20`–`s_26`): Tetap stabil; isi menyembul keluar saat interaksi kursor.
- `PORTOFOLIO` (`s_27`–`s_29`): Teks membesar/zoom-in lalu beralih dari latar gelap ke putih penuh (tanpa rounded sheet overlay).
- Galeri foto (`s_35`–`s_36`): Foto awal berjumlah sedikit lalu mekar/menyebar menjadi kolase lebih banyak saat scroll.
- Pill navbar berpindah indikator aktif + maskot dan berganti tema gelap ↔ terang sesuai section.

## 10. Efek Hover & Interaksi Tombol
- **Foto About Me (`s_06`–`s_12`)**: Hover kursor menyingkap layer Spider-Man secara lokal mengikuti posisi pointer (efek reveal/masking).
- **3 Folder (`s_21`–`s_25`)**: Hover mengangkat preview proyek/sertifikat nyata keluar dari mulut folder.
- **Tab Portfolio (`s_31`–`s_34`)**: Mengganti isi carousel antara `Projects`, `Certificates`, dan `Awards`.
- **Kartu Sertifikat/Awards (`s_31`–`s_33`)**: Hover memunculkan tombol overlay `View Certificate` di tengah kartu.

## 11. Transisi Antarelemen
- Perubahan gelap → terang terjadi tepat setelah blok `PORTOFOLIO` zoom-in (`s_27`–`s_29`), menghasilkan kanvas putih penuh berkontur, bukan efek lembar putih melengkung menimpa section sebelumnya.
- Tombol-tombol utama memakai sudut *rounded rectangle* (`~8–10px`), bukan kapsul *full-pill*.

## 12. Keterbatasan Pengamatan (Belum Diketahui dari Video)
1. **Tampilan mobile (`< 860px`)**: Video hanya merekam layar desktop (`1072×576`). Susunan nav mobile, stacking kolom About/Journey/Contact, dan perilaku folder/galeri di HP tidak terlihat dalam video.
2. **Isi Modal Detail**: Video tidak memperlihatkan popup modal setelah tombol `Details →` atau `View Certificate` diklik.
3. **Nilai pasti CSS & Library**: Warna hex persis, durasi animasi, font exact, dan library (mis. React/Next.js/GSAP/Framer Motion) tidak bisa dipastikan dari rekaman video semata.
4. **Preloader awal**: Tidak terlihat apakah ada animasi loading sebelum `s_01`.
