# Add-on Epuding V2 for Casemix — Notifikasi KMKB Connect

Userscript Tampermonkey untuk **Tim Casemix** di SmartPlus: memberi **notifikasi bersuara** bila ada pesan
**KMKB Connect** baru dari **perawat / unit** (Permintaan ACC, Coding Ulang, H-1, balasan perawat) untuk pasien ranap aktif.

Pasangan dari [Add-on Epuding V2 for Nurse](https://github.com/almunawarfikri/add-on-epuding-v2-for-nurse) — arahnya dibalik:
perawat dinotifikasi pesan dari Casemix, Casemix dinotifikasi pesan dari perawat.

## Fitur

- 🏥 Bawaan memantau **semua ruangan** (semua pasien ranap aktif). Bisa dipersempit ke ruangan / nomor kamar tertentu.
- 🔔 **Lonceng di header hijau** SmartPlus dengan angka pesan belum dibaca.
- 📥 **Hanya pesan dari perawat / unit** yang dibunyikan. Chat dari akun Casemix (Feedback ACC, Update Coding, Coding Final, chat bebas) masuk tab **📤 Chat Keluar** lengkap dengan status *Menunggu balasan*.
- 👥 **Akun Casemix** diisi di ⚙ Pengaturan (satu per baris, Nama atau Username SmartPlus). Akun yang login, dan akun yang nama/username-nya mengandung "casemix", otomatis terhitung Casemix. Semua akun lain = perawat / unit.
- 🔴 **Terus berbunyi sampai pesan DIBACA** oleh akun yang login: lonceng berkedip, pop-up tidak hilang, suara berulang (tiap 1 detik s.d. 5 menit, atau terus tanpa jeda) — dengan tombol 🔕 Senyap 10 menit.
- 📱 **Pop-up ala notifikasi HP** di bawah lonceng: nama pasien, ruang · kamar · bed, pesan terakhir, tombol **Buka KMKB**.
- 🔊 10 jenis suara (Lonceng, Chime, Ding-dong, Nurse call, Alarm monitor pasien, Pager, Dering telepon, Alarm, Sirene, Cuit singkat) + volume + tombol **Tes**.
- 💬 **Pop-up KMKB Connect langsung di halaman**: klik notifikasi → thread terbuka, baca & balas (Ctrl+Enter), buka topic / chat bebas baru.
- 🕘 **Riwayat** pesan masuk yang sudah dibaca (tombol di samping *Cek sekarang*).
- 🪟 Notifikasi desktop (opsional). Banyak tab SmartPlus terbuka? Hanya satu tab yang berbunyi.
- 🩺 **Riwayat Penyakit / Resume Sementara** (dari Casemix Workspace): tombol **🩺 Riwayat** di kolom Diagnosa (Dashboard & Workspace KMKB) dan di kepala pop-up chat — subjektif, objektif & TTV, lab, radiologi, echo, laporan operasi, tindakan & penunjang dari rincian invoice, obat, CPPT dokter, navigasi ◀ ▶ antar pasien, Copy Ringkasan.
- 📝 **Usulan Diagnosa → thread Coding Final** langsung dari modal Riwayat.
- 📋 **Template Diagnosa & Syarat Koding**: tombol di pop-up chat add-on dan pop-up KMKB Connect bawaan — pilih diagnosa, teks tersisip ke kolom pesan (tidak terkirim otomatis). Kelola daftar (⚙️), impor/ekspor CSV, atur format pesan.
- ☁️ **Sinkron Bersama (Google Sheets)**: template, mapping obat/alkes & usulan coding final — memakai URL Apps Script yang sama dengan Casemix Workspace.

## Pasang (sekali saja)

1. Pasang ekstensi **Tampermonkey** di browser (Chrome / Edge).
2. Buka tautan berikut, lalu klik **Install**:

   <https://raw.githubusercontent.com/almunawarfikri/add-on-epuding-v2-for-casemix/main/add-on-epuding-v2-for-casemix.user.js>

3. Buka SmartPlus → klik lonceng di header hijau → **⚙ Pengaturan** → isi **Akun Casemix** (semua akun tim Casemix).
4. **Klik sekali di mana saja pada halaman** — browser baru mengizinkan suara setelah ada interaksi.

## Catatan

- Daftar pasien diambil dari halaman **Nurse Station → Dashboard** (Cost Control Ranap); akun harus punya akses ke halaman itu.
- Biarkan minimal satu tab SmartPlus tetap terbuka (boleh di belakang) agar notifikasi berjalan.
- Bisa dipasang berdampingan dengan **Add-on Epuding V2 — Casemix Workspace** (keduanya punya lonceng sendiri). Template diagnosa, mapping obat, usulan & pengaturan sinkron disimpan di tempat yang sama, jadi otomatis dipakai bersama di browser yang sama.
- Jumlah "belum dibaca" mengikuti user yang sedang login.

## Update otomatis

Tampermonkey memeriksa versi baru secara berkala. Untuk memaksa: menu Tampermonkey → **Check for userscript updates**.

> Kode pada file di repo ini sengaja di-obfuscate. Sumber asli dikelola privat oleh Tim Casemix.
