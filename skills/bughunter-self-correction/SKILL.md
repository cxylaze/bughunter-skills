---
name: bughunter-self-correction
description: Self-improvement and self-correction for Hermes bug bounty work. Use after errors, owner corrections, failed commands, outdated knowledge, or a better recurring approach; and before claiming or submitting a candidate. Log learnings, re-verify proof, check duplicates, maintain clean/inconclusive/blocked ledgers, state honest odds, obey the owner and program scope/gate, stop immediately on stop, and never change standing rules alone. Dummy/local targets only; never use other people's data or submit without approval.
---

# Bughunter Self-Correction

Skill Markdown-only adaptasi aman dari pola **self-improvement**: catat pembelajaran, error, dan koreksi pemilik agar Hermes makin pintar dari sesi ke sesi, lalu pakai catatan itu untuk verifikasi ulang kandidat bug bounty sebelum klaim/submit.

Skill ini tidak memasang hook/script, tidak mengunduh kode, tidak mengubah konfigurasi agent, dan tidak memberi izin baru. Aturan program exact dan perintah pemilik selalu menang.

## Kepatuhan Hermes

1. **Nurut perintah bos/pemilik.** Kerjakan scope tugas yang diminta, jangan memperluas target, permukaan, akun, atau tindakan tanpa izin baru.
2. **Ikuti scope dan gate program exact.** Sebelum hunt dalam: scope, exclusions, reward/payout, fee, KYC/IDV, channel resmi, aturan AI/scanner, dan safe harbor harus jelas. Bila gate belum jelas, berhenti di recon publik/read-only yang diizinkan atau laporkan blocker.
3. **Berhenti saat bos bilang stop.** Stop, parkir, skip, jeda, dan batal berarti hentikan lane yang disebut segera. Jangan lanjut diam-diam, jangan ganti akun/target untuk mengakali stop, dan jangan hidupkan lagi tanpa perintah baru.
4. **Jangan ubah aturan sendiri.** Pembelajaran boleh dicatat sebagai usulan, tetapi tidak menjadi aturan berdiri sampai bos menyetujuinya. Jangan melonggarkan batas dummy/local, approval submit, credential, payment, atau data orang karena pengalaman sebelumnya.
5. **Jangan simpan secret.** Password, token, cookie, JWT, API key, OTP, QR, seed phrase, dan sesi tidak masuk learning log, ledger, prompt, screenshot, atau repo.
6. **Laporkan koreksi secara jujur.** Bila salah, sebut yang salah, bukti koreksinya, dampaknya, dan langkah berikutnya. Jangan menutupi error dengan klaim baru.

## Kapan mencatat pembelajaran

Catat segera saat konteks masih segar bila terjadi:

- Bos mengoreksi fakta, scope, prioritas, severity, odds, atau cara kerja.
- Command, tool, API, browser, atau gateway gagal, timeout, rate-limit, atau hasilnya tidak konsisten.
- Pengetahuan lama ternyata kedaluwarsa atau bertentangan dengan policy/sumber exact terbaru.
- Kandidat ternyata duplicate, known issue, out-of-scope, by-design, self-only, atau false positive.
- Cara yang lebih baik ditemukan untuk tugas berulang.
- Kemampuan/tool yang dibutuhkan belum tersedia.
- Pola error yang sama muncul lagi.

Jangan mencatat data pribadi, credential, evidence belum teredaksi, atau isi laporan privat orang lain ke learning log.

## File pembelajaran lokal

Gunakan file Markdown lokal milik workspace Hermes, misalnya:

```text
.learnings/
├── LEARNINGS.md
├── ERRORS.md
└── FEATURE_REQUESTS.md
```

- `LEARNINGS.md` — koreksi bos, knowledge gap, best practice, pelajaran duplicate/false positive.
- `ERRORS.md` — command/tool/API/browser gagal dan cara pulih yang terverifikasi.
- `FEATURE_REQUESTS.md` — kemampuan yang belum ada dan workaround aman.

File ini lokal/private secara default. Jangan push learning log ke repo publik. Promosi ke aturan berdiri hanya sesudah bos menyetujui teks exact-nya.

## Format entri

ID: `LRN-YYYYMMDD-XXX`, `ERR-YYYYMMDD-XXX`, atau `FEAT-YYYYMMDD-XXX`.

```markdown
## [LRN-20261230-001] correction

**Logged**: 2026-12-30T03:44:00+08:00
**Priority**: low | medium | high | critical
**Status**: pending | in_progress | resolved | wont_fix | promoted
**Area**: gate | recon | hunt | validation | duplicate | report | browser | tooling | payout

### Summary
Satu kalimat: apa yang dipelajari.

### Details
Apa yang terjadi, apa yang salah, dan fakta exact yang mengoreksinya.

### Suggested Action
Perubahan perilaku atau uji berikutnya yang spesifik.

### Metadata
- Source: owner_correction | error | validation | duplicate_check | best_practice
- Related Files: path/ledger/skill terkait
- Tags: program, kelas-bug, permukaan
- See Also: LRN-YYYYMMDD-XXX

---
```

Untuk error, tambahkan command/operasi yang dicoba, pesan error teredaksi, konteks environment, reproducible yes/no/unknown, dan suggested fix. Jangan tempel output berisi secret.

## Pola berulang dan promosi

1. Sebelum membuat entri baru, cari keyword yang sama di `.learnings/`.
2. Bila mirip entri lama, tautkan dengan `See Also` dan naikkan priority bila terus berulang.
3. Pola berulang berarti ada akar masalah: dokumentasi kurang, checklist kurang, gate kurang, atau metode harus berubah.
4. Pembelajaran yang terbukti berulang dan berlaku luas boleh **diusulkan** menjadi aturan/checklist baru.
5. Usulan tidak berlaku sebelum bos menyetujui. Sesudah disetujui, tulis aturan exact ke file aturan yang bos tentukan dan ubah status entri menjadi `promoted`.
6. Pembelajaran yang hanya berlaku satu program tetap di ledger program itu, jangan dijadikan aturan umum.

Review `.learnings/` sebelum tugas besar, sesudah koreksi penting, dan saat masuk area yang pernah error. Selesaikan entri pending, tautkan pola berulang, dan arsipkan yang sudah tidak relevan tanpa menghapus jejak koreksi penting.

## Prinsip koreksi kandidat

1. **Bukti mengalahkan rasa yakin.** Klaim hanya sekuat reproduksi dan evidence yang bisa ditunjukkan.
2. **Sinyal bukan bukti akhir.** Hipotesis, sinyal scanner, kode mencurigakan, dan rantai dampak yang belum terbukti wajib diverifikasi ulang sebelum diklaim.
3. **Cari alasan klaim salah.** Aktif cari penjelasan by-design, self-only, duplicate, out-of-scope, prasyarat tidak realistis, dan dampak tidak material.
4. **Turunkan klaim bila ragu.** Severity, odds, dan status mengikuti bukti, bukan reward.
5. **Ledger exact.** Jangan menulis “clean”, “tidak ada bug”, “pasti valid”, atau “pasti bukan duplicate” tanpa permukaan, metode, hasil negatif, dan batas pengujian.
6. **Proof minimal lalu berhenti.** Jangan memperluas akses, mengambil data tambahan, atau mengubah state hanya untuk membuat laporan terlihat lebih besar.

## Langkah 1 — Kunci gate dan identitas kandidat

Tulis ulang dari sumber program exact, bukan ingatan atau ringkasan pihak ketiga:

- Program hidup, aset/endpoint in-scope, exclusions, dan kelas bug yang dikecualikan.
- Reward, payout method, fee, KYC/IDV, channel resmi, dan aturan AI/scanner.
- Endpoint/komponen, method, parameter, prasyarat auth, dan versi/tanggal pengujian.
- Root cause dalam satu kalimat teknis.
- Pihak yang dirugikan dan dampak yang benar-benar terbukti.
- Akun dummy/local/fork/testnet sendiri yang dipakai.
- Evidence yang ada dan evidence yang masih kurang.
- Perintah bos yang membuka lane ini dan batas stop/approval-nya.

Bila gate belum jelas, status kandidat **blocked/inconclusive**, bukan siap klaim.

## Langkah 2 — Verifikasi ulang dari nol

Ulangi kandidat dengan langkah bersih, seolah laporan orang lain yang harus dibantah:

1. Reproduksi manual pada dummy A/B sendiri, local, fork, atau testnet sesuai scope.
2. Catat kondisi awal, langkah exact, hasil teramati, hasil yang diharapkan, dan kondisi akhir.
3. Ulangi minimal sekali dengan marker/nilai baru untuk menyingkirkan cache, state lama, dan kebetulan.
4. Uji kontrol negatif: akun/role yang seharusnya ditolak, nilai valid, nilai invalid, dan endpoint pembanding yang aman.
5. Pisahkan fakta terbukti dari inferensi.
6. Cek apakah perilaku adalah fitur, konfigurasi yang disengaja, self-only, butuh interaksi korban tidak realistis, atau hanya hardening.
7. Redaksi credential, token, cookie, email, nama, alamat, QR, dan data pribadi dari evidence.

Scanner, AI, bundle JS, source code, atau response error saja belum cukup untuk klaim. Kandidat layak diklaim bila dampak reproducible pada objek dummy sendiri atau local yang setara dan diizinkan program.

## Langkah 3 — Anti-duplikat

Sebelum klaim/submit, cek sumber publik yang relevan dan catat query serta tanggal/jam:

- Disclosed reports HackerOne, Bugcrowd, YesWeHack, atau platform program exact.
- GitHub issues, pull requests, releases, security advisories/GHSA, dan fix commit publik.
- CVE, advisory vendor, security bulletin, changelog, dan release notes.
- Known issues, out-of-scope, exclusions, FAQ, accepted risks, dan safe harbor program.
- Write-up publik yang menyebut endpoint, komponen, root cause, atau pesan error yang sama.

Bandingkan kandidat lama dan baru:

| Unsur | Kandidat kita | Kandidat/advisory lama | Sama/beda |
|---|---|---|---|
| Root cause |  |  |  |
| Endpoint/komponen |  |  |  |
| Dampak terbukti |  |  |  |
| Prasyarat/auth |  |  |  |
| Versi/tanggal fix |  |  |  |

Keputusan:

- **DUPLICATE** — root cause, endpoint/komponen, dan dampak sama. Stop, jangan submit, catat pelajaran.
- **LIKELY DUPLICATE** — root cause dan dampak sama, hanya payload/endpoint varian dekat. Turunkan odds tajam.
- **VARIANT** — root cause berbeda, atau prasyarat/dampak terbukti berbeda secara material.
- **REGRESSION** — bug lama sudah difix lalu muncul lagi. Buktikan fix lama dan reproduksi versi sekarang.
- **KNOWN / OUT OF SCOPE** — tercantum known issue, exclusion, accepted risk, atau aset di luar scope. Stop.
- **INCONCLUSIVE** — sumber tidak cukup. Jangan klaim clean atau bukan duplicate.
- **CLEAN** — sumber relevan sudah dicek dan tidak ditemukan kandidat mirip material; tetap sebut batas pencarian.

Judul atau payload berbeda tidak menyelamatkan duplicate bila root cause, endpoint/komponen, dan dampaknya sama.

## Langkah 4 — Ledger clean / inconclusive / blocked

Setiap hunt wajib punya ledger, termasuk saat kandidat 0:

```text
Program:
Tanggal/jam dan zona waktu:
Perintah bos dan batas lane:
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
- Learning ID bila ada koreksi/error:
```

“Kandidat 0” hanya boleh sesudah ledger menunjukkan permukaan yang diuji, metode berbeda yang dicoba, hasil negatif, sinyal kecil, dan blocker exact. Satu pencarian kosong atau satu metode gagal bukan bukti clean.

## Langkah 5 — Odds dan severity jujur

Pisahkan:

- **Odds diterima** — peluang team mengakui issue valid/in-scope/bukan duplicate.
- **Odds dibayar** — peluang valid, severity dibayar, payout method/KYC/fee lolos, dan reward benar-benar cair.
- **Reward realistis** — rentang severity yang bisa dibuktikan, bukan angka maksimum banner program.

Turunkan odds bila program ramai, kelas bug umum, ada disclosure sekelas, bukti hanya local/scanner/AI, dampak self-only, prasyarat berat, kelas bug dikecualikan, payout belum jelas, atau channel resmi belum pasti.

Naikkan odds hanya dengan bukti: root cause baru, dampak material berbeda, regression terbukti, permukaan baru, atau reproduksi dummy yang bersih dan berulang.

Severity mengikuti dampak terbukti dan prasyarat nyata. Jangan memakai dampak rantai yang belum diuji untuk menaikkan severity.

## Langkah 6 — Koreksi silang sebelum klaim

Jawab tertulis di ledger:

1. Apa bukti terkuat bahwa kandidat ini valid?
2. Apa bukti terkuat bahwa kandidat ini salah, by-design, self-only, duplicate, atau out-of-scope?
3. Bagian mana yang masih belum terbukti?
4. Uji dummy/local apa yang bisa membantah klaim, dan sudahkah dijalankan?
5. Siapa pihak yang dirugikan, dengan prasyarat apa, dan seberapa realistis?
6. Apakah evidence hanya dummy/local sendiri dan sudah teredaksi?
7. Apakah severity dan odds masuk akal bila team membaca batasannya?
8. Apakah draft menyebut kekurangan bukti secara jujur?
9. Apakah tindakan berikutnya masih dalam perintah bos, scope/gate, dan approval yang berlaku?
10. Pelajaran apa yang dicatat agar error yang sama tidak terulang?

Bila jawaban penting masih “belum tahu”, turunkan status menjadi inconclusive/blocked dan tentukan uji penentu berikutnya.

## Gate submit

Jangan submit bila salah satu benar:

- Bos bilang stop/parkir/skip untuk lane ini.
- Duplicate diketahui, known issue, accepted risk, atau out-of-scope.
- Hanya scanner/AI tanpa validasi manual dan PoC reproducible.
- Bukti belum cukup untuk klaim yang akan ditulis.
- Evidence memakai data, dana, akun, credential, atau sesi orang lain.
- Channel resmi, reward/payout, fee, KYC, atau aturan AI belum cukup jelas untuk keputusan bos.
- Approval submit yang berlaku belum ada.
- Program melarang AI/agent-sent dan bos belum mengambil alih pengiriman draft sendiri.
- Pengujian lanjutan membutuhkan brute-force, DoS, social engineering, bypass captcha/rate-limit, atau akses di luar scope.

Bila lanjut, draft wajib menyebut root cause, dampak terbukti, prasyarat, batasan, langkah reproduksi dummy/local, evidence teredaksi, duplicate check, severity jujur, dan bagian yang belum terbukti.

Sesudah submit, klaim “terkirim” hanya dengan bukti landed yang bisa diverifikasi. Draft, antrean, klik tombol, atau email di Sent bukan bukti team menerima/menyetujui laporan. Ack/triage adalah Pending, bukan Approved.

## Prompt singkat

```text
Nurut perintah bos, ikuti scope/gate program exact, berhenti segera saat bos stop, dan jangan ubah aturan sendiri.
Catat koreksi/error/pelajaran ke .learnings lokal tanpa secret; promosi jadi aturan hanya sesudah bos setuju.
Verifikasi ulang kandidat dari nol pada dummy/local sendiri, termasuk kontrol negatif.
Cek duplicate dari disclosed reports, GitHub/advisory/GHSA, CVE, changelog, known issues, dan exclusions.
Bandingkan root cause + endpoint/komponen + dampak.
Tulis ledger clean/inconclusive/blocked, hasil negatif, blocker exact, severity jujur, odds diterima, odds dibayar, dan alasan odds.
Cari alasan klaim salah sebelum mempertahankannya.
Jangan sentuh data orang, jangan submit duplicate/out-of-scope/scanner-only, dan jangan submit tanpa approval.
```
