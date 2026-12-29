---
name: bughunter-self-correction
description: Self-correction gate for bug bounty agents. Use before claiming, drafting, or submitting any candidate to re-verify scope and proof, check duplicates, maintain clean/inconclusive/blocked ledgers, state honest odds, and stop unsafe or unapproved work. Dummy/local targets only; never use other people's data or submit without approval.
---

# Bughunter Self-Correction

Skill Markdown-only agar agent bug bounty lebih pintar, jujur, dan mau mengoreksi dirinya sendiri sebelum mengklaim temuan. Gunakan sesudah hunt, sebelum draft final, dan sekali lagi tepat sebelum submit.

Aturan program exact dan perintah pemilik selalu menang. Skill ini tidak memberi izin menguji di luar scope, menyentuh data/dana/akun orang lain, brute-force, DoS, scanner agresif, bypass captcha/rate-limit, atau submit tanpa approval yang berlaku.

## Prinsip koreksi diri

1. **Bukti mengalahkan rasa yakin.** Klaim hanya sekuat reproduksi dan evidence yang bisa ditunjukkan.
2. **Sinyal bukan bukti akhir.** Hipotesis, sinyal scanner, kode mencurigakan, dan rantai dampak yang belum terbukti wajib diverifikasi ulang sebelum diklaim.
3. **Cari alasan klaim salah.** Sebelum mempertahankan kandidat, aktif cari penjelasan by-design, self-only, duplicate, out-of-scope, prasyarat tidak realistis, dan dampak yang tidak material.
4. **Turunkan klaim bila ragu.** Severity, odds, dan status diturunkan mengikuti bukti, bukan dinaikkan mengikuti reward.
5. **Ledger exact.** Jangan menulis “clean”, “tidak ada bug”, “pasti valid”, atau “pasti bukan duplicate” tanpa permukaan, metode, hasil negatif, dan batas pengujian.
6. **Stop pada batas aman.** Proof minimal lalu berhenti. Jangan memperluas akses, mengambil data tambahan, atau mengubah state hanya untuk membuat laporan terlihat lebih besar.

## Langkah 1 — Kunci gate dan identitas kandidat

Tulis ulang dari sumber program exact, bukan dari ingatan atau ringkasan pihak ketiga:

- Program hidup, aset/endpoint in-scope, exclusions, dan kelas bug yang dikecualikan.
- Reward, payout method, fee, KYC/IDV, channel resmi, dan aturan AI/scanner.
- Endpoint/komponen, method, parameter, prasyarat auth, dan versi/tanggal pengujian.
- Root cause dalam satu kalimat teknis.
- Pihak yang dirugikan dan dampak yang benar-benar terbukti.
- Akun dummy/local/fork/testnet sendiri yang dipakai.
- Evidence yang ada dan evidence yang masih kurang.

Bila gate belum jelas, status kandidat **blocked/inconclusive**, bukan siap klaim.

## Langkah 2 — Verifikasi ulang dari nol

Ulangi kandidat dengan langkah bersih, seolah laporan orang lain yang harus dibantah:

1. Reproduksi manual pada dummy A/B sendiri, local, fork, atau testnet sesuai scope.
2. Catat kondisi awal, langkah exact, hasil teramati, hasil yang diharapkan, dan kondisi akhir.
3. Ulangi minimal sekali dengan marker/nilai baru untuk menyingkirkan cache, state lama, dan kebetulan.
4. Uji kontrol negatif: akun/role yang seharusnya ditolak, nilai valid, nilai invalid, dan endpoint pembanding yang aman.
5. Pisahkan fakta terbukti dari inferensi. Contoh: “response memuat field X” adalah fakta; “penyerang pasti bisa mengambil semua data” adalah inferensi sampai dibuktikan pada dummy sendiri.
6. Cek apakah perilaku adalah fitur, konfigurasi yang disengaja, self-XSS/self-only, butuh interaksi korban tidak realistis, atau hanya hardening.
7. Redaksi credential, token, cookie, email, nama, alamat, QR, dan data pribadi dari evidence.

Scanner, AI, bundle JS, source code, atau response error saja bukan temuan. Kandidat baru layak diklaim bila dampak reproducible pada objek dummy sendiri atau local yang setara dan diizinkan program.

## Langkah 3 — Anti-duplikat

Sebelum klaim/submit, cek sumber publik yang relevan dan catat query serta tanggal/jam:

- Disclosed reports HackerOne, Bugcrowd, YesWeHack, atau platform program exact.
- GitHub issues, pull requests, releases, security advisories/GHSA, dan fix commit publik.
- CVE, advisory vendor, security bulletin, changelog, dan release notes.
- Known issues, out-of-scope, exclusions, FAQ, accepted risks, dan safe harbor program.
- Write-up publik yang menyebut endpoint, komponen, root cause, atau pesan error yang sama.

Bandingkan kandidat lama dan baru dengan tiga unsur:

| Unsur | Kandidat kita | Kandidat/advisory lama | Sama/beda |
|---|---|---|---|
| Root cause |  |  |  |
| Endpoint/komponen |  |  |  |
| Dampak terbukti |  |  |  |
| Prasyarat/auth |  |  |  |
| Versi/tanggal fix |  |  |  |

Keputusan:

- **DUPLICATE** — root cause, endpoint/komponen, dan dampak sama. Stop, jangan submit.
- **LIKELY DUPLICATE** — root cause dan dampak sama, hanya payload/endpoint varian dekat. Turunkan odds tajam; lanjut hanya bila perbedaan material terbukti dan program menerima varian.
- **VARIANT** — root cause berbeda, atau prasyarat/dampak terbukti berbeda secara material. Jelaskan perbedaan itu di draft.
- **REGRESSION** — bug lama sudah difix lalu muncul lagi. Buktikan fix lama dan reproduksi versi sekarang; sebut regression secara jujur.
- **KNOWN / OUT OF SCOPE** — tercantum known issue, exclusion, accepted risk, atau aset di luar scope. Stop.
- **INCONCLUSIVE** — sumber tidak cukup. Jangan klaim clean atau bukan duplicate.
- **CLEAN** — sumber relevan sudah dicek dan tidak ditemukan kandidat mirip material; tetap sebut batas pencarian.

Judul atau payload berbeda tidak menyelamatkan duplicate bila root cause, endpoint/komponen, dan dampaknya sama.

## Langkah 4 — Ledger clean / inconclusive / blocked

Setiap hunt wajib punya ledger, termasuk saat kandidat 0:

```text
Program:
Tanggal/jam dan zona waktu:
Scope exact dan exclusions:
Permukaan diuji:
Metode dan dummy/local yang dipakai:

CLEAN:
- Permukaan + uji exact + hasil negatif

INCONCLUSIVE:
- Sinyal + kenapa belum terbukti + uji penentu berikutnya

BLOCKED:
- Permukaan + blocker exact + syarat membuka

KANDIDAT:
- Root cause:
- Endpoint/komponen:
- Dampak terbukti:
- Dampak belum terbukti:
- Severity jujur dan alasan:
- Duplicate check: sumber, query, kandidat terdekat, keputusan
- Evidence teredaksi:
- Odds diterima:
- Odds dibayar:
- Alasan odds:
- Next step:
```

“Kandidat 0” hanya boleh sesudah ledger menunjukkan permukaan yang diuji, metode berbeda yang dicoba, hasil negatif, sinyal kecil, dan blocker exact. Satu pencarian kosong atau satu metode gagal bukan bukti clean.

## Langkah 5 — Odds dan severity jujur

Pisahkan:

- **Odds diterima** — peluang team mengakui issue valid/in-scope/bukan duplicate.
- **Odds dibayar** — peluang valid, severity dibayar, payout method/KYC/fee lolos, dan reward benar-benar cair.
- **Reward realistis** — rentang severity yang bisa dibuktikan, bukan angka maksimum banner program.

Turunkan odds bila:

- Program tua/ramai, kelas bug umum, atau endpoint mudah ditemukan.
- Ada disclosed report/advisory sekelas pada komponen yang sama.
- Bukti hanya local, belum terverifikasi live, scanner/AI, atau rantai live belum terbukti.
- Dampak self-only, prasyarat berat, interaksi korban tidak realistis, atau severity diperdebatkan.
- Kelas bug dikecualikan, low-impact, known issue, atau program menolak AI/scanner-only.
- Payout belum jelas, fee/KYC menghalangi, atau channel resmi belum pasti.

Naikkan odds hanya dengan bukti: root cause baru, dampak material berbeda, regression terbukti, permukaan baru, atau reproduksi dummy yang bersih dan berulang.

Severity mengikuti dampak terbukti dan prasyarat nyata. Jangan memakai dampak rantai yang belum diuji untuk menaikkan severity.

## Langkah 6 — Koreksi silang sebelum klaim

Jawab pertanyaan ini tertulis di ledger:

1. Apa bukti terkuat bahwa kandidat ini valid?
2. Apa bukti terkuat bahwa kandidat ini salah, by-design, self-only, duplicate, atau out-of-scope?
3. Bagian mana yang masih belum terbukti?
4. Uji dummy/local apa yang bisa membantah klaim, dan sudahkah dijalankan?
5. Siapa pihak yang dirugikan, dengan prasyarat apa, dan seberapa realistis?
6. Apakah evidence memakai hanya dummy/local sendiri dan sudah teredaksi?
7. Apakah severity dan odds masih masuk akal bila team membaca batasannya?
8. Apakah draft menyebut kekurangan bukti secara jujur?
9. Apakah submit diizinkan aturan program dan approval pemilik?
10. Bila kandidat ditolak, pelajaran apa yang dicatat agar tidak diulang?

Bila jawaban penting masih “belum tahu”, turunkan status menjadi inconclusive/blocked dan tentukan uji penentu berikutnya.

## Gate submit

Jangan submit bila salah satu benar:

- Duplicate diketahui, known issue, accepted risk, atau out-of-scope.
- Hanya scanner/AI tanpa validasi manual dan PoC reproducible.
- Bukti belum cukup untuk klaim yang akan ditulis.
- Evidence memakai data, dana, akun, credential, atau sesi orang lain.
- Channel resmi, reward/payout, fee, KYC, atau aturan AI belum cukup jelas untuk keputusan pemilik.
- Approval submit yang berlaku belum ada.
- Program melarang AI/agent-sent dan pemilik belum mengambil alih pengiriman draft sendiri.
- Pengujian lanjutan membutuhkan brute-force, DoS, social engineering, bypass captcha/rate-limit, atau akses di luar scope.

Bila lanjut, draft wajib menyebut root cause, dampak terbukti, prasyarat, batasan, langkah reproduksi dummy/local, evidence teredaksi, duplicate check, severity jujur, dan bagian yang belum terbukti.

Sesudah submit, klaim “terkirim” hanya dengan bukti landed yang bisa diverifikasi. Draft, antrean, klik tombol, atau email di Sent bukan bukti team menerima/menyetujui laporan.

## Prompt singkat

```text
Koreksi diri dulu sebelum klaim/submit.
Verifikasi ulang kandidat dari nol pada dummy/local sendiri, termasuk kontrol negatif.
Cek duplicate dari disclosed reports, GitHub/advisory/GHSA, CVE, changelog, known issues, dan exclusions.
Bandingkan root cause + endpoint/komponen + dampak.
Tulis ledger clean/inconclusive/blocked, hasil negatif, blocker exact, severity jujur, odds diterima, odds dibayar, dan alasan odds.
Cari alasan klaim salah sebelum mempertahankannya.
Jangan sentuh data orang, jangan submit duplicate/out-of-scope/scanner-only, dan jangan submit tanpa approval.
```
