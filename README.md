# Orbit Lite

Orbit Lite adalah aplikasi Windows yang menjalankan **Claude Code** (CLI resmi Anthropic) di jendela yang rapi,
dengan kolom chat gaya Claude desktop. Orbit Lite dibuat untuk **satu akun Claude**. Contohnya akun kantor,
sementara akun pribadi tetap dipakai di Claude Desktop tanpa tertukar.

![Orbit Lite saat pertama dibuka](docs/login-pertama.png)

## Fitur

- **Satu akun, terpisah.** Login Orbit Lite disimpan di `%USERPROFILE%\.claude-orbit-lite`. Login Claude Desktop
  atau Claude Code yang sudah ada tidak disentuh.
- **Sidebar kuota.** Cincin kuota 5 jam dan mingguan, email, paket, dan model akun.
- **Kolom chat gaya Claude desktop.** Enter untuk kirim, Shift+Enter untuk baris baru, Esc untuk berhenti.
  Pilih model langsung dari kolom chat.
- **Lampiran.** Tempel tangkapan layar (Ctrl+V), seret dan lepas berkas, atau pakai tombol ＋.
- **Dikte suara.** Teks muncul kata demi kata lewat Chrome, dalam Bahasa Indonesia atau Inggris.
- **Tab proyek dan riwayat sesi per proyek.** Sesi terakhir dilanjutkan otomatis.
- **Browser di samping.** Google Chrome ditempel di sisi kanan dan bisa dimatikan.
- **Tema.** Malam Teduh (bawaan), Claude gelap, Windows terang, atau ikut Windows.
- **Pembaruan otomatis.** Orbit Lite memeriksa rilis terbaru di repo ini setiap kali dibuka dan setiap 6 jam
  sesudahnya. Versi baru diunduh dan dipasang di belakang layar. Tombol **↻ update** di bilah bawah membuka
  ulang aplikasi ke versi baru.

## Kebutuhan

- Windows 10 atau 11 (64-bit) dengan DirectX 12
- [Google Chrome](https://www.google.com/chrome/), dipakai untuk panel browser dan dikte suara
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code), yang bisa dipasang oleh pemasang Orbit Lite
- Akun Claude berbayar (Pro, Max, Team, atau Enterprise) yang bisa memakai Claude Code

## Pasang

1. Unduh **`OrbitLite-setup.zip`** dari [Releases](../../releases/latest).
2. Ekstrak, lalu klik dua kali **`PASANG.cmd`**.
3. Buka **Orbit Lite** dari Start Menu atau Desktop.
4. Saat pertama kali dibuka, jendela login muncul. Pilih tema, lalu login dengan akun yang ingin dipakai.
   Browser akan terbuka untuk proses masuk.

Belum login, atau ingin ganti akun? Tekan tombol **⇥ log in** di bilah bawah.

## Lokasi data

| Apa | Di mana |
|---|---|
| Aplikasi | `%LOCALAPPDATA%\Programs\OrbitLite\orbit-lite.exe` |
| Login akun Claude | `%USERPROFILE%\.claude-orbit-lite` |
| Setelan, riwayat, profil Chrome | `%APPDATA%\OrbitLite` |

Semua data tetap di laptop Anda. Untuk memeriksa pembaruan, Orbit Lite hanya menghubungi
`api.github.com` dan tidak mengirim data apa pun.

## Copot

Hapus folder `%LOCALAPPDATA%\Programs\OrbitLite` dan pintasan **Orbit Lite**. Untuk menghapus data dan login juga,
hapus `%APPDATA%\OrbitLite` dan `%USERPROFILE%\.claude-orbit-lite`.

## Catatan

- Orbit Lite tidak berafiliasi dengan Anthropic. Claude dan Claude Code adalah merek Anthropic.
  Pemakaian akun tunduk pada ketentuan langganan Claude masing-masing.
- Repo ini berisi dokumentasi dan rilis biner. Kode sumber tidak dipublikasikan.

---

Dibuat oleh **Orulabs**.
