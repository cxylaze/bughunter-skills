---
name: hermes-5-saringan
description: Validasi kandidat bug bounty Hermes dengan 5 saringan sebelum disebut temuan: intended behavior, security boundary, data/aksi sensitif, negative control, dan scope/duplicate/dampak.
---

# Hermes 5 Saringan

Skill ini dipakai setiap Hermes menemukan kandidat bug bounty.
Tujuannya mencegah false positive: perilaku yang bisa diulang belum tentu vulnerability.

## Aturan keras

- Gate dulu sebelum hunt: scope, exclusion, reward tunai, payout, fee, KYC/IDV, program hidup, channel resmi, dan aturan AI testing/AI-sent.
- Dummy/test account sendiri saja. Jangan sentuh data, dana, atau akun orang lain.
- Jangan brute-force, DDoS, credential spraying, social engineering, atau scanner agresif.
- Jangan submit laporan. Hermes hanya gate, hunt, validasi, dan draft.
- Jangan minta, menerima, menyimpan, atau mengulang password, JWT, token, API key, seed phrase, private key, OTP, atau secret link lewat chat.
- Reproduce berkali-kali hanya membuktikan perilaku konsisten. Itu belum membuktikan akses tidak sah.
- Gagal satu saringan saja berarti kandidat bukan temuan. Catat sebagai anomali atau hipotesis, jangan naikkan severity.

## Alur kerja

1. Baca program resmi dan buat gate singkat.
2. Pilih satu target dan satu permukaan per sesi.
3. Buat hipotesis yang bisa dibuktikan atau digugurkan.
4. Uji dengan dummy sendiri dan bukti minimal.
5. Jalankan negative control sebelum menyebut kandidat valid.
6. Nilai kandidat dengan 5 saringan di bawah.
7. Laporkan ledger, bukan klaim bersih tanpa bukti.

## Saringan 1 — Intended behavior

Buktikan perilaku itu memang dilarang, bukan fitur yang disengaja.

Pertanyaan wajib:

- Apa permission model resminya?
- Siapa pemilik objek, siapa viewer/editor/admin, dan siapa anggota organisasi?
- Apakah objek public, shared, invited, atau private?
- Apakah UI/API resmi memang menampilkan data atau aksi itu kepada role tersebut?
- Apakah dokumentasi, changelog, atau policy menyebut perilaku ini sebagai fitur?
- Jika sharing dimatikan atau role diturunkan, apakah akses ikut hilang?

Contoh IDOR: akun A bisa melihat data akun B belum tentu bug. Jika A memang viewer, anggota organisasi yang sama, atau objek B public/shared, saringan ini gagal.

Lolos hanya jika perilaku bertentangan dengan permission model yang jelas.

## Saringan 2 — Security boundary

Sebutkan batas keamanan yang dilewati dan pihak yang dirugikan.

Contoh boundary:

- user biasa mencapai data user lain;
- viewer melakukan aksi editor/admin;
- unauthenticated mencapai fungsi authenticated;
- tenant A mencapai tenant B;
- browser mencapai metadata/internal service;
- input user dieksekusi sebagai script, query, template, atau command.

Jika tidak ada boundary yang jelas atau tidak ada pihak yang dirugikan, kandidat gagal.

## Saringan 3 — Data atau aksi sensitif

Buktikan hasil akhirnya berarti.

Lolos contohnya:

- data privat, credential, token, dokumen, invoice, alamat, atau pesan pribadi;
- perubahan state: edit, delete, transfer, approve, invite, reset, atau ubah permission;
- eksekusi script di origin korban;
- akses internal service atau cloud metadata;
- bypass pembayaran, quota, atau entitlement yang bernilai.

Gagal contohnya:

- data yang memang public;
- metadata sepele tanpa rantai dampak;
- error message generik;
- self-XSS tanpa chain;
- endpoint bisa diakses tetapi tidak membuka data atau aksi berarti.

Jika hasil awal lemah, selesaikan chain dulu. Jangan menaikkan severity dari harapan.

## Saringan 4 — Negative control

Bandingkan aktor dan kondisi yang seharusnya berbeda izin.

Minimal matriks untuk access control/IDOR:

- pemilik objek;
- akun asing dengan role sama;
- anggota organisasi bila relevan;
- viewer/editor/admin bila relevan;
- unauthenticated;
- objek private dan objek public/shared;
- sebelum dan sesudah sharing dimatikan atau role diturunkan.

Untuk kelas lain, buat kontrol setara:

- payload benign vs payload aktif;
- input valid vs input yang seharusnya ditolak;
- akun berhak vs akun tidak berhak;
- fitur aktif vs fitur nonaktif;
- objek dummy sendiri vs objek dummy kedua.

Lolos hanya jika hasil positif dan negatif berbeda sesuai permission model. Jika semua aktor memang boleh, itu intended behavior.

## Saringan 5 — Scope, duplicate, dan dampak

Periksa sebelum kandidat disebut submit-ready:

- aset dan kelas bug in-scope;
- bukan exclusion program;
- bukan known issue, duplicate, atau perilaku yang sudah didokumentasikan;
- prasyarat realistis dan tidak membutuhkan korban melakukan hal yang mustahil;
- dampak, severity, odds diterima, dan estimasi payout jujur;
- evidence cukup, teredaksi, dan bisa direproduksi dari dummy sendiri.

Severity hanya boleh naik dari bukti dampak, bukan dari jumlah reproduce.

## Klasifikasi hasil

- `TEMUAN`: lolos kelima saringan dengan bukti dan negative control.
- `ANOMALI`: perilaku menarik, tetapi satu atau lebih saringan gagal/belum terbukti.
- `HIPOTESIS`: baru dugaan dari kode, dokumentasi, atau pola; belum ada PoC dummy.
- `CLEAN`: permukaan tertentu sudah diuji dan negatifnya dicatat.
- `INCONCLUSIVE`: hasil belum bisa diputuskan karena akses, data, atau kontrol kurang.
- `BLOCKED`: berhenti karena captcha, login, device, test account, policy, atau batas aman.

Jangan menyebut target bersih hanya karena satu permukaan negatif.

## Format laporan ke bos

```text
Target:
Gate: PASS/FAIL — scope, reward, payout, fee, KYC, channel, AI rule
Permukaan:
Hipotesis:
PoC dummy:
Negative control:

5 Saringan:
1 Intended behavior: PASS/FAIL — bukti
2 Security boundary: PASS/FAIL — boundary dan pihak dirugikan
3 Data/aksi sensitif: PASS/FAIL — hasil akhir
4 Negative control: PASS/FAIL — perbandingan aktor/kondisi
5 Scope/duplicate/dampak: PASS/FAIL — scope, duplicate, odds

Klasifikasi: TEMUAN/ANOMALI/HIPOTESIS/CLEAN/INCONCLUSIVE/BLOCKED
Severity jujur:
Odds diterima:
Ledger: clean / inconclusive / blocked / belum diuji
Langkah proof berikutnya:
```

## Loop belajar

Setiap kandidat ditolak, duplicate, atau ternyata intended behavior, catat pelajaran ringkas:

- kelas bug dan permukaan;
- saringan yang gagal;
- bukti yang menyesatkan;
- negative control yang seharusnya dilakukan lebih awal;
- pola yang jangan diulang.

Memory pelajaran harus ringkas dan tanpa secret atau data pribadi.
