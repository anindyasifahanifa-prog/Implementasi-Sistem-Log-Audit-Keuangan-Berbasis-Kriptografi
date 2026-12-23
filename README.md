# Implementasi-Sistem-Log-Audit-Keuangan-Berbasis-Kriptografi
Prototype sistem log audit transaksi keuangan yang tamper-evident menggunakan  Python dengan menggabungkan JSON kanonik, Hash Chain (SHA-256), HMAC-SHA256, Batched Merkle Tree dan Tanda Tangan Digital Ed25519.

## Arsitektur dan Konfigurasi Sistem
Sistem diuji menggunakan data transakasi sintesis dengan konfigurasi utama (`KONFIG`):
- Jumlah Entri: `2000`
- Ukuran Batch: `256`
- Algoritma Batch: `256` (menghasilkan 8 checkpoint)
- Algoritma Tanda Tangan: `ed25519`
- seed: `7001`
- Skala uji waktu verifikasi: `1000, 10000`

 ### Lapisan Verifikator
 1. `V-hash`: Memeriksa integritas rantai `prev_hash` dan `hash_entri` serta mencatat indeks kerusakan (`posisi_gagal`).
 2.  `V-hmac`: Memeriksa rantai hash sekaligus memvalidasi tag `HMAC-SHA256` per entri menggunakan `KUNCI_HMAC`.
 3.  `V-ttd`: Memeriksa rantai hash, keabsahan tanda tangan digital `Ed25519` pada tiap checkpoint, kesesuaian `merkle_root`, serta kelengkapan jumlah entri ( mencegah truncation).

## Cara Menjalankan

### 1. Google Colab (Direkomdasikan)
Klik tombol "Open in Colab" pada file `Projek KID.ipynb` di repositori ini, atau unggah langsung file `ipynb` ke Google Colab, lalu jalankan seluruh sel secara berurutan

### 2. Lokal (Python 3.13+)
Pastikan library yang dibutuhkan sudah terpasang: 
```bash
pip install cryptography pandas matplotlib
