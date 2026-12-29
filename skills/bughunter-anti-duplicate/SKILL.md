---
name: bughunter-anti-duplicate
description: Anti-duplicate gate for bug bounty findings. Use before claiming or submitting any finding to check disclosed reports, advisories, changelogs, and known issues, compare root cause + endpoint + impact, separate duplicate from variant, and record a ledger with honest odds. Do not submit known duplicates, out-of-scope issues, or scanner-only output.
---

# Bughunter Anti-Duplicate

Skill Markdown-only untuk mengurangi laporan ditolak sebagai duplicate. Gunakan sebelum mengklaim temuan, sebelum menulis draft final, dan sekali lagi tepat sebelum submit.

Aturan program exact selalu menang. Skill ini tidak memberi izin menguji di luar scope, menyentuh data/dana orang lain, brute-force, DoS, scanner agresif, atau submit tanpa validasi manual.

## Prinsip inti

Duplicate ditentukan oleh kombinasi ini, bukan oleh judul laporan:

1. **Root cause** — cacat kode/logika/konfigurasi yang sama.
2. **Endpoint / komponen** — permukaan, route, fungsi, kontrak, atau aset yang sama.
3. **Dampak** — pihak yang dirugikan dan kemampuan penyerang yang sama.

Judul berbeda tidak menyelamatkan laporan bila tiga unsur itu sama. Payload berbeda juga tidak otomatis menjadi temuan baru bila hanya variasi cara memicu root cause yang sama.

## Langkah 1 — Kunci identitas temuan

Tulis dulu, sebelum mencari:

- Program dan aset in-scope exact.
- Endpoint/komponen, method, parameter, dan prasyarat auth.
- Root cause dalam satu kalimat teknis.
- Dampak terbukti pada dummy/local sendiri, bukan dampak yang dibayangkan.
- Severity yang bisa dibuktikan dan batasannya.
- Kata kunci pencarian: nama program, domain, endpoint, parameter, kelas bug, pesan error, nama fungsi/komponen, CVE/GHSA bila ada.

Bila root cause atau dampak belum jelas, statusnya **dugaan**, bukan temuan. Reproduksi dulu di dummy/local atau turunkan klaim.

## Langkah 2 — Cek sumber duplicate

Cek semua sumber yang relevan dan catat tanggal/jam pengecekan:

1. **HackerOne disclosed reports** untuk program dan kelas bug yang sama.
2. **Bugcrowd** disclosed/known issues dan halaman program.
3. **YesWeHack** disclosed reports dan aturan program.
4. **GitHub** issues, pull requests, releases, security advisories/GHSA, commit/fix, dan pencarian kode publik yang relevan.
5. **Advisory resmi vendor**, CVE database, dan security bulletin.
6. **Changelog / release notes** sesudah tanggal versi yang diuji.
7. **Known issues, out-of-scope, exclusions, FAQ, dan safe-harbor** program exact.
8. Write-up publik, blog peneliti, dan arsip disclosure yang menyebut endpoint/root cause sama.

Gunakan beberapa variasi query: kelas bug + endpoint, domain + parameter, pesan error exact, nama komponen + "security fix", dan sinonim kelas bug. Satu pencarian kosong bukan bukti clean.

Jangan memakai data bocor, kredensial orang, atau laporan privat orang lain untuk cek duplicate. Hanya sumber publik dan catatan sendiri.

## Langkah 3 — Bandingkan, jangan hanya samakan judul

Untuk setiap kandidat mirip, buat tabel:

| Unsur | Temuan kita | Laporan/advisory lama | Sama/beda |
|---|---|---|---|
| Root cause |  |  |  |
| Endpoint/komponen |  |  |  |
| Prasyarat/auth |  |  |  |
| Dampak terbukti |  |  |  |
| Versi/tanggal fix |  |  |  |

Keputusan:

- **DUPLICATE** — root cause, endpoint/komponen, dan dampak sama. Stop, jangan submit.
- **LIKELY DUPLICATE** — root cause sama dan dampak sama, endpoint hanya varian dekat. Downgrade odds tajam; submit hanya bila program eksplisit menerima varian dan perbedaan dampak bisa dibuktikan.
- **VARIANT** — endpoint mirip tetapi root cause berbeda, atau prasyarat/dampak terbukti berbeda secara material. Lanjut dengan penjelasan perbedaan di laporan.
- **REGRESSION** — bug lama sudah difix lalu muncul lagi pada versi sekarang. Buktikan versi/tanggal fix lama dan reproduksi current; sebut regression, jangan pura-pura temuan baru.
- **KNOWN / OUT OF SCOPE** — tercantum known issue, exclusion, accepted risk, atau aset di luar scope. Stop.
- **INCONCLUSIVE** — sumber tidak cukup untuk memutuskan. Sebut dugaan/inconclusive, jangan klaim clean.

## Langkah 4 — Verifikasi ulang temuan

- Reproduksi manual di akun dummy sendiri, local, fork, atau testnet sesuai scope.
- Bukti minimal: langkah, request/response teredaksi, screenshot/video bila perlu, timestamp, dan hasil sebelum/sesudah.
- Pisahkan fakta terbukti dari hipotesis rantai dampak.
- Cek apakah perilaku itu fitur/by-design, self-only, butuh korban melakukan aksi tidak realistis, atau hanya hardening.
- Scanner/AI output saja bukan temuan. Validasi manual wajib; scanner-only jangan submit.

## Langkah 5 — Ledger wajib

Simpan ledger per kandidat:

```text
Program:
Aset/endpoint:
Root cause:
Dampak terbukti:
Severity jujur:
Sumber dicek: HackerOne / Bugcrowd / YesWeHack / GitHub / advisory / changelog / known issues
Query penting:
Kandidat mirip terdekat:
Perbedaan material:
Keputusan: DUPLICATE / LIKELY DUPLICATE / VARIANT / REGRESSION / KNOWN-OOS / INCONCLUSIVE / CLEAN
Odds diterima:
Odds dibayar:
Alasan odds:
Next step:
```

Ledger harus menyebut permukaan yang clean, inconclusive, dan blocked. Jangan menulis "tidak ada bug" atau "pasti bukan duplicate" tanpa daftar sumber dan query yang dicek.

## Odds jujur

Turunkan odds bila:

- Program tua/ramai, kelas bug umum, endpoint mudah ditemukan.
- Ada disclosed report sekelas pada komponen yang sama.
- Root cause sama dengan fix/advisory lama.
- Dampak self-only, butuh prasyarat berat, atau severity diperdebatkan.
- Bukti hanya lokal/dugaan dan rantai live belum terbukti.
- Program menolak AI/scanner-only, low-impact, atau kelas bug tersebut.

Naikkan odds hanya bila ada bukti: root cause baru, dampak material berbeda, regression terbukti, atau permukaan baru yang belum tercakup disclosure lama.

## Gate submit

Jangan submit bila salah satu benar:

- Duplicate diketahui atau likely duplicate tanpa perbedaan material terbukti.
- Out of scope, known issue, accepted risk, atau kelas bug dikecualikan.
- Hanya scanner/AI tanpa validasi manual dan PoC reproducible.
- Dampak belum terbukti dan laporan akan menjual dugaan sebagai temuan.
- Bukti memakai data, dana, akun, atau kredensial orang lain.

Bila lanjut submit, laporan harus menyebut secara jujur:

- Root cause dan dampak terbukti.
- Kenapa bukan duplicate dari kandidat terdekat, bila ada kemiripan publik.
- Prasyarat dan batasan dampak.
- Evidence teredaksi dari dummy/local sendiri.
- Severity dan alasan, tanpa inflasi.

## Prompt singkat

```text
Cek anti-duplikat dulu sebelum klaim/submit.
Cari disclosed HackerOne, Bugcrowd, YesWeHack, GitHub issue/PR/advisory, CVE, changelog, known issues, dan out-of-scope program exact.
Bandingkan root cause + endpoint/komponen + dampak, bukan judul.
Keputusan: DUPLICATE / LIKELY DUPLICATE / VARIANT / REGRESSION / KNOWN-OOS / INCONCLUSIVE / CLEAN.
Tulis ledger sumber/query/kandidat terdekat/perbedaan material/odds diterima/odds dibayar.
Jangan submit duplicate diketahui, out of scope, atau scanner-only. Dugaan sebut dugaan.
```
