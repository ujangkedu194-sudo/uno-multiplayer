# 🃏 UNO Multiplayer P2P

Game kartu **UNO Multiplayer Online** untuk 2 pemain dari jarak jauh berbasis web. Dibangun dalam satu file HTML tanpa memerlukan backend atau database (Firebase) karena menggunakan koneksi **WebRTC Peer-to-Peer (PeerJS)**.

## ✨ Fitur Utama
- **Desain Klasik Autentik**: Tampilan meja hijau *felt* dengan kartu 4 warna (Merah, Biru, Hijau, Kuning), kartu aksi, serta Wild & Draw Four.
- **Tanpa Database / Serverless**: Sinkronisasi real-time antar pemain menggunakan PeerJS.
- **Sistem Room & Link Undangan**: Cukup buat room untuk mendapatkan kode 6 karakter atau salin link undangan (`?room=KODE`) untuk langsung mengajak teman.
- **Aturan Lengkap 2 Pemain**: 
  - Deck standar 108 kartu.
  - Kartu *Reverse* berfungsi sebagai *Skip*.
  - Tombol **UNO!** saat kartu tersisa 1.
  - Opsi *Mainkan* atau *Lewati* setelah mengambil kartu yang cocok dari deck.
  - Modal pemilih warna untuk kartu Wild / +4.
- **Efek Interaktif**: Efek suara bawaan (*Web Audio API*), animasi konfeti saat menang, dan fitur *Main Lagi (Rematch)*.

## 🎮 Cara Bermain
1. Buka link game di browser (HP atau Laptop).
2. **Pemain 1 (Host)**: Masukkan nama, lalu klik **Buat Room Baru**.
3. Klik tombol **Salin Link** atau bagikan **Kode Room (6 karakter)** ke temanmu.
4. **Pemain 2 (Guest)**: Buka link yang dibagikan (atau masukkan kode room secara manual), lalu klik **Gabung Room**.
5. Game otomatis dimulai setelah kedua pemain terhubung!

## 🛠️ Teknologi yang Digunakan
- **HTML5, CSS3, JavaScript (Vanilla)**
- **[PeerJS](https://peerjs.com/)** — Untuk koneksi real-time WebRTC Peer-to-Peer.
- **Web Audio API** — Untuk efek suara tanpa file audio eksternal.

## 🚀 Cara Menjalankan secara Lokal / Deploy
1. Clone repository ini:
   ```bash
   git clone [https://github.com/username-kamu/nama-repo.git](https://github.com/username-kamu/nama-repo.git)
