<div align="center">

# 📂 BerbagiFile untuk Linux

**Kirim dan terima file antar HP & PC langsung lewat Wi-Fi / hotspot — tanpa internet.**

Pasangan resmi aplikasi **BerbagiFile Android**.

<a href="https://github.com/USERNAME/REPO/releases/latest/download/BerbagiFile-Linux.tar.gz">
  <img src="https://img.shields.io/badge/Download-BerbagiFile%20Linux-2ea44f?style=for-the-badge&logo=linux&logoColor=white" alt="Download BerbagiFile Linux" height="48">
</a>

![Platform](https://img.shields.io/badge/Platform-Linux%2064--bit-blue?style=flat-square&logo=linux&logoColor=white)
![Versi](https://img.shields.io/badge/Versi-2.5-orange?style=flat-square)
![Tanpa Internet](https://img.shields.io/badge/Tanpa-Internet-success?style=flat-square)

</div>

---

## 📑 Daftar Isi

1. [Fitur](#-fitur)
2. [Persyaratan Sistem](#-persyaratan-sistem)
3. [Download](#-download)
4. [Cara Instalasi](#-cara-instalasi)
5. [Memasang ke Menu Aplikasi (Opsional)](#-memasang-ke-menu-aplikasi-opsional)
6. [Pengaturan Firewall](#-pengaturan-firewall)
7. [Panduan Penggunaan](#-panduan-penggunaan)
8. [Pengaturan Aplikasi](#-pengaturan-aplikasi)
9. [Mengatasi Masalah](#-mengatasi-masalah)
10. [Menghapus Aplikasi](#-menghapus-aplikasi)
11. [Menjalankan dari Kode Sumber](#-menjalankan-dari-kode-sumber)
12. [Tentang](#-tentang)

---

## ✨ Fitur

- 📡 **Radar perangkat** — perangkat di jaringan yang sama muncul otomatis
- 📤 **Kirim & terima banyak file sekaligus**
- ✅ **Persetujuan penerima** — penerima dapat menekan *Terima* atau *Tolak*
- 📊 **Progres transfer** lengkap dengan kecepatan dan perkiraan sisa waktu
- ⏯️ **Jeda / Lanjut / Batal** saat transfer berjalan
- 🕘 **Riwayat transfer** — buka file atau folder langsung dari riwayat
- 🔢 **PIN 4 digit** untuk menyambung ke perangkat tujuan
- 🔳 **QR Code** — HP memindai QR yang tampil di PC
- 🌐 **Sambung manual lewat alamat IP**
- 🖱️ **Seret-lepas (drag & drop)** file ke jendela aplikasi
- 🌗 **Tema terang / gelap / ikuti sistem**

---

## 💻 Persyaratan Sistem

| Kebutuhan | Keterangan |
|---|---|
| Arsitektur | 64-bit (x86_64) |
| Distro | Ubuntu 22.04 atau lebih baru (dan turunan Debian/Ubuntu lain yang kompatibel) |
| Jaringan | PC dan HP berada di jaringan Wi-Fi yang sama, atau salah satunya menjadi hotspot |
| Internet | **Tidak diperlukan** |
| Aplikasi pasangan | BerbagiFile untuk Android (versi 2.5) |

---

## ⬇️ Download

Klik tombol di bawah untuk langsung mengunduh paket Linux (`.tar.gz`):

<p align="center">
  <a href="https://github.com/USERNAME/REPO/releases/latest/download/BerbagiFile-Linux.tar.gz">
    <img src="https://img.shields.io/badge/Download-BerbagiFile%20Linux%20(.tar.gz)-2ea44f?style=for-the-badge&logo=linux&logoColor=white" alt="Download BerbagiFile Linux" height="56">
  </a>
</p>

Isi paket:

| Berkas | Fungsi |
|---|---|
| `BerbagiFile` | Program utama (executable) |
| `berbagifile.desktop` | Pintasan untuk menu aplikasi |
| `berbagifile.png` | Ikon aplikasi (512 × 512) |
| `README.md` | Petunjuk singkat |

Atau unduh lewat terminal:

```bash
wget https://github.com/USERNAME/REPO/releases/latest/download/BerbagiFile-Linux.tar.gz
```

---

## 🛠️ Cara Instalasi

### Langkah 1 — Pasang pustaka pendukung

Buka **Terminal** (`Ctrl + Alt + T`), lalu jalankan:

```bash
sudo apt update
sudo apt install libxcb-cursor0
```

Lalu pasang pustaka tambahan agar jendela aplikasi tampil dengan benar:

```bash
sudo apt install libxkbcommon-x11-0 libxcb-xinerama0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-render-util0
```

> 💡 Langkah ini cukup dilakukan **satu kali** saja.

### Langkah 2 — Ekstrak paket

Masuk ke folder tempat file diunduh (biasanya `Downloads`), lalu ekstrak:

```bash
cd ~/Downloads
mkdir -p ~/BerbagiFile
tar -xzf BerbagiFile-Linux.tar.gz -C ~/BerbagiFile
cd ~/BerbagiFile
```

### Langkah 3 — Beri izin eksekusi

```bash
chmod +x BerbagiFile
```

### Langkah 4 — Jalankan aplikasi

```bash
./BerbagiFile
```

Jendela BerbagiFile akan terbuka. 🎉

> ⏳ Pembukaan pertama bisa memakan waktu beberapa detik karena ukuran program cukup besar (±75 MB).

---

## 🧩 Memasang ke Menu Aplikasi (Opsional)

Agar BerbagiFile muncul di menu aplikasi (seperti aplikasi lain) dan bisa dibuka lewat pencarian, jalankan perintah berikut **dari dalam folder `~/BerbagiFile`**:

```bash
# 1. Salin program dan ikon
mkdir -p ~/.local/bin ~/.local/share/icons/hicolor/512x512/apps ~/.local/share/applications
cp BerbagiFile ~/.local/bin/BerbagiFile
cp berbagifile.png ~/.local/share/icons/hicolor/512x512/apps/berbagifile.png

# 2. Pasang pintasan dengan alamat program yang lengkap
sed "s|^Exec=.*|Exec=$HOME/.local/bin/BerbagiFile|" berbagifile.desktop > ~/.local/share/applications/berbagifile.desktop
chmod +x ~/.local/share/applications/berbagifile.desktop

# 3. Segarkan menu
update-desktop-database ~/.local/share/applications 2>/dev/null || true
```

Setelah itu cari **BerbagiFile** di menu aplikasi. Jika belum muncul, keluar lalu masuk lagi (log out / log in).

---

## 🔥 Pengaturan Firewall

BerbagiFile memakai dua port jaringan lokal:

| Port | Protokol | Fungsi |
|---|---|---|
| `45454` | UDP | Radar / penemuan perangkat |
| `45455` | TCP | Transfer file |

Jika Anda memakai firewall **UFW**, buka kedua port tersebut:

```bash
sudo ufw allow 45454/udp
sudo ufw allow 45455/tcp
```

Cek statusnya:

```bash
sudo ufw status
```

> Jika UFW tidak aktif, langkah ini bisa dilewati.

---

## 📖 Panduan Penggunaan

### 1. Hubungkan PC dan HP ke jaringan yang sama

Pilih salah satu cara:

- **Wi-Fi yang sama** — PC dan HP tersambung ke router/Wi-Fi yang sama.
- **PC ke hotspot HP** — aktifkan hotspot di HP, lalu sambungkan PC ke hotspot tersebut.
- **HP ke hotspot PC** — buat hotspot dari PC, lalu sambungkan HP.

> Internet tidak diperlukan; yang penting keduanya berada di jaringan lokal yang sama.

### 2. Buka BerbagiFile di kedua perangkat

Jalankan BerbagiFile di PC (Linux) dan di HP (Android). Dalam beberapa detik, perangkat akan saling muncul di **radar**.

### 3. Mengirim file dari PC ke HP

1. Pilih perangkat tujuan di radar, **atau** seret-lepas file ke jendela aplikasi.
2. Pilih satu atau beberapa file yang ingin dikirim.
3. Tunggu penerima menekan **Terima** pada perangkatnya.
4. Pantau progres, kecepatan, dan sisa waktu. Gunakan **Jeda**, **Lanjut**, atau **Batal** bila perlu.

### 4. Menerima file dari HP ke PC

1. Biarkan BerbagiFile terbuka di PC.
2. Di HP, pilih perangkat PC Anda di radar lalu kirim file.
3. Di PC akan muncul permintaan persetujuan — klik **Terima** (atau **Tolak**).
4. File yang diterima tersimpan di folder `Downloads/BerbagiFile` (lokasi dapat diubah di Setting).

### 5. Jika perangkat tidak muncul di radar

Gunakan salah satu cara sambung alternatif:

| Cara | Langkah |
|---|---|
| 🔢 **PIN** | Ketik PIN 4 digit dari perangkat tujuan |
| 🔳 **QR Code** | Tampilkan QR di PC, lalu pindai dengan HP |
| 🌐 **IP manual** | Ketik alamat IP perangkat tujuan (mis. `192.168.43.1`) |

### 6. Melihat riwayat

Buka **Riwayat** untuk melihat daftar transfer. Dari sana Anda bisa memilih **Buka** (membuka file) atau **Folder** (membuka lokasi file).

---

## ⚙️ Pengaturan Aplikasi

Buka menu **Setting** untuk mengatur:

- **Nama perangkat** — nama yang tampil di radar perangkat lain
- **Tema** — terang, gelap, atau ikuti sistem
- **Folder penerimaan** — lokasi penyimpanan file yang diterima
- **PIN** — PIN 4 digit untuk penyambungan

---

## 🧯 Mengatasi Masalah

| Masalah | Solusi |
|---|---|
| Jendela tidak muncul / error `xcb` | Pasang pustaka pendukung di [Langkah 1](#langkah-1--pasang-pustaka-pendukung) |
| `Permission denied` saat menjalankan | Jalankan `chmod +x BerbagiFile` |
| Perangkat tidak muncul di radar | Pastikan satu jaringan, buka port firewall, atau gunakan **PIN / QR / IP manual** |
| Transfer tidak mau mulai | Pastikan penerima menekan **Terima** dan port `45455/tcp` tidak diblokir |
| Jaringan kantor/kampus memblokir | Gunakan hotspot HP sebagai jaringan penghubung |
| Menu aplikasi belum menampilkan BerbagiFile | Log out lalu log in kembali |

Untuk melihat pesan error, jalankan dari terminal:

```bash
./BerbagiFile
```

---

## 🗑️ Menghapus Aplikasi

Jika dipasang manual di `~/BerbagiFile`:

```bash
rm -rf ~/BerbagiFile
```

Jika dipasang ke menu aplikasi:

```bash
rm -f ~/.local/bin/BerbagiFile
rm -f ~/.local/share/applications/berbagifile.desktop
rm -f ~/.local/share/icons/hicolor/512x512/apps/berbagifile.png
```

---

## 🧑‍💻 Menjalankan dari Kode Sumber

Untuk pengembang:

```bash
pip install -r requirements.txt
python run.py
```

Build sendiri untuk Linux:

```bash
pip install -r requirements.txt pyinstaller
pyinstaller --noconfirm --onefile --name BerbagiFile --add-data "assets:assets" run.py
```

---

## ℹ️ Tentang

| | |
|---|---|
| **Aplikasi** | BerbagiFile |
| **Versi** | 2.5 |
| **Developer** | Jany Loji |
| **Deskripsi** | Aplikasi ini digunakan untuk berbagi file dengan menerapkan transfer dan receive menggunakan sinyal Wi-Fi AP & Client |

<div align="center">

Dibuat dengan ❤️ oleh **Jany Loji** · RSUD Kwaingga

</div>
