---
name: bughunter-headless-display
description: Headless display setup for bug bounty hunting on a VPS or server without a monitor. Use when an agent such as Hermes needs Chromium headless, Xvfb virtual display, DOM dump, or screenshot evidence, and when snap Chromium prints D-Bus/AppArmor errors. Dummy/local and in-scope targets only; never put credentials, cookies, tokens, or sessions into the browser profile, prompts, logs, or screenshots.
---

# Bughunter Headless Display

Skill Markdown-only untuk menjalankan browser di VPS/server tanpa monitor: Chromium headless untuk DOM/screenshot, dan Xvfb sebagai display virtual untuk aplikasi yang tetap meminta layar.

Aturan program exact selalu menang. Skill ini tidak memberi izin menguji di luar scope, menyentuh data/dana orang lain, brute-force, DoS, scanner agresif, bypass captcha, atau submit tanpa validasi manual.

## Konsep

- **Headless browser** — browser jalan tanpa jendela/monitor, tetapi tetap membuka halaman, menjalankan JavaScript, membaca DOM, dan mengambil screenshot.
- **Xvfb** — monitor virtual di memori (X virtual framebuffer) untuk aplikasi GUI yang error bila tidak ada display.
- **VPS hunting** — pakai headless dulu; pakai Xvfb hanya bila tool/browser meminta display sungguhan.

## Install di Ubuntu/Debian VPS

```bash
sudo apt update
sudo apt install -y xvfb chromium-browser || sudo apt install -y xvfb chromium
```

Nama binary bisa `chromium`, `chromium-browser`, atau `google-chrome` tergantung distro. Cek dulu:

```bash
which chromium chromium-browser google-chrome xvfb-run
```

## Tes headless: dump DOM

```bash
DBUS_SESSION_BUS_ADDRESS=/dev/null chromium --headless=new --no-sandbox --disable-gpu --disable-dev-shm-usage --dump-dom https://example.com 2>/dev/null
```

Berhasil bila keluar HTML halaman target. Ganti `example.com` dengan target in-scope atau dummy/local sendiri.

Flag yang dipakai:

- `--headless=new` — mode headless modern.
- `--no-sandbox` — perlu di banyak VPS/container; hanya untuk profil dummy sekali pakai, bukan profil berisi sesi penting.
- `--disable-gpu` — VPS biasanya tidak punya GPU.
- `--disable-dev-shm-usage` — hindari crash karena `/dev/shm` kecil.
- `DBUS_SESSION_BUS_ADDRESS=/dev/null` — matikan percobaan konek D-Bus desktop yang tidak ada di VPS.
- `2>/dev/null` — sembunyikan noise stderr; pakai hanya sesudah error asli dipahami.

## Tes display virtual Xvfb

```bash
DBUS_SESSION_BUS_ADDRESS=/dev/null xvfb-run -a chromium --no-sandbox --disable-gpu --disable-dev-shm-usage --dump-dom https://example.com 2>/dev/null
```

`xvfb-run -a` memilih nomor display virtual kosong secara otomatis. Gunakan pola ini untuk tool GUI, browser non-headless, atau library yang membuka jendela.

## Screenshot evidence

```bash
DBUS_SESSION_BUS_ADDRESS=/dev/null chromium --headless=new --no-sandbox --disable-gpu --disable-dev-shm-usage --window-size=1280,900 --screenshot=/tmp/evidence.png https://example.com 2>/dev/null
```

Aturan evidence:

- Screenshot hanya halaman dummy/local atau in-scope yang memang perlu dibuktikan.
- Redaksi email, nama, alamat, token, cookie, API key, QR, dan data pribadi sebelum dibagikan.
- Catat URL exact, waktu, akun dummy yang dipakai, dan langkah reproduksi.
- Screenshot bukan temuan; temuan tetap butuh PoC reproducible dan dampak terbukti.

## Error snap Chromium yang boleh diabaikan

Di Ubuntu, Chromium dari snap sering mencetak error seperti:

```text
ERROR:dbus/object_proxy.cc Failed to call method: org.freedesktop.DBus.ListActivatableNames
org.freedesktop.DBus.Error.AccessDenied: An AppArmor policy prevents this sender from sending this message
label="snap.chromium.chromium (enforce)"
```

Itu error D-Bus/AppArmor karena Chromium snap mencoba mengakses layanan desktop yang tidak ada di VPS. Bukan error display dan bukan kegagalan hunting, selama DOM/screenshot tetap keluar.

Penanganan:

1. Tambahkan `DBUS_SESSION_BUS_ADDRESS=/dev/null`.
2. Tambahkan `2>/dev/null` sesudah dipastikan output utama keluar.
3. Bila DOM kosong atau proses exit nonzero, jangan abaikan: jalankan tanpa `2>/dev/null`, baca error terakhir, cek binary dan versi Chromium.

## Profil browser dummy

Pakai profil sekali pakai untuk hunting:

```bash
DBUS_SESSION_BUS_ADDRESS=/dev/null chromium --headless=new --no-sandbox --disable-gpu --disable-dev-shm-usage --user-data-dir=/tmp/bughunter-profile --dump-dom https://example.com 2>/dev/null
```

- Jangan login akun utama/Google utama di profil VPS.
- Jangan simpan password, cookie sesi, token, JWT, API key, atau OTP di profil, prompt, log, screenshot, atau repo.
- Login dummy hanya lewat jalur aman pemilik akun; agent tidak meminta credential di chat.
- Hapus profil dummy sesudah selesai bila tidak lagi dibutuhkan untuk evidence.

## Batas aman hunting

- Target hanya program berizin, scope resmi exact, dummy/local/fork/testnet sendiri.
- Jangan akses data/dana orang lain, jangan brute-force/credential spraying, jangan DoS/scanner agresif.
- Jangan pakai headless untuk bypass captcha, rate limit, bot protection, atau aturan program.
- Proof minimal lalu berhenti; dugaan disebut dugaan sampai reproducible.
- Sebelum submit: cek duplicate, severity jujur, dan channel resmi program.

## Checklist cepat

- [ ] Binary Chromium dan `xvfb-run` ditemukan.
- [ ] Dump DOM target dummy/in-scope keluar.
- [ ] Screenshot evidence teredaksi bila dipakai.
- [ ] Error D-Bus/AppArmor snap dipahami, bukan disembunyikan membabi buta.
- [ ] Profil dummy terpisah, tanpa credential/sesi akun utama.
- [ ] Ledger clean/inconclusive/blocked dicatat dengan langkah exact.
