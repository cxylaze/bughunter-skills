Referensi Bug Bounty Gratis — 19 Des 2026
Disusun dari LEARNING-2026-12-19.md + bug-bounty.md + pencarian web 19 Des 2026. Aturan tetap: gate dulu (fee/deposit/KYC $0,
program live, route non-email, payout wallet), PoC lokal PASS, jangan submit tanpa persetujuan Ayah, peluang % + nominal realistis
sebelum submit. Catatan lingkungan: cek which forge/slither/... di VM ini kosong — tool di bawah direkomendasikan/diambil
referensinya, belum terpasang di VM ini (catatan lama menyebut Foundry+Slither terpasang, mungkin di box/VM lain). Tidak ada repo
mencurigakan yang diinstall, tidak ada pembayaran/submit dalam penyusunan daftar ini.


1. Tools audit resmi & gratis (ambil/direkomendasikan)

        Tool                               Repo resmi                                           Fungsi                          Kenapa

                                                                                                                         Standar PoC
                                                                               forge/cast/anvil: test, fork, fuzz,       kontrak; semua
  Foundry              https://github.com/foundry-rs/foundry
                                                                               invariant, PoC 1 perintah                 challenge/audit
                                                                                                                         modern pakai ini

                                                                                                                         Triage cepat
                                                                                                                         sebelum baca
                                                                               Static analysis Solidity/Vyper (Trail
  Slither              https://github.com/crytic/slither                                                                 manual; function-
                                                                               of Bits/crytic), detector + printer
                                                                                                                         summary/vars-and-
                                                                                                                         auth

                                                                                                                         Invariant
  Echidna              https://github.com/crytic/echidna                       Property-based fuzzer (crytic)            ERC20/4626 dll,
                                                                                                                         shrink kasus gagal

                                                                                                                         Lebih cepat dari
                                                                               Parallel coverage-guided fuzzer go-
  Medusa               https://github.com/crytic/medusa                                                                  Echidna untuk
                                                                               ethereum (crytic)
                                                                                                                         invariant besar

                                                                                                                         Bukti semua input
                                                                               Symbolic testing test Foundry             untuk fungsi
  Halmos               https://github.com/a16z/halmos
                                                                                check_ (a16z)                            sempit
                                                                                                                         (rounding/overflow)

                                                                                                                         Tinggal pasang
                                                                               168 property siap pakai
  crytic/properties    https://github.com/crytic/properties                                                              harness, langsung
                                                                               ERC20/721/4626/ABDKMath
                                                                                                                         fuzz

                                                                                                                         Metodologi
  building-secure-     https://github.com/crytic/building-secure-              Panduan + latihan Trail of Bits
                                                                                                                         invariant +
  contracts            contracts                                               (Echidna/Medusa/Slither/Manticore)
                                                                                                                         workflow aman

                                                                                                                         Pembanding
  OpenZeppelin         https://github.com/OpenZeppelin/openzeppelin-
                                                                               Pola implementasi benar                   "seharusnya
  Contracts            contracts
                                                                                                                         begini" saat hunt

                                                                                                                         Reproduksi bug
  solc-select          https://github.com/crytic/solc-select                   Ganti versi compiler Solidity
                                                                                                                         versi lama

                                                                                                                         Alternatif PoC bila
  Hardhat              https://hardhat.org/docs                                Test/deploy JS
                                                                                                                         target JS/TS


Jangan andalkan: Aderyn (Cyfrin) — repo diarsip Nov 2026, read-only. Lisensi: Slither/Echidna/Medusa/Halmos/properties AGPL-3.0
(aman untuk hunt pribadi, hati-hati bila jadi layanan jaringan), Foundry MIT/Apache-2.0.


2. Database pola & checklist

    Solodit (Cyfrin): solodit.cyfrin.io — 50rb+ findings audit nyata, kategori teratas access control, input validation, reentrancy, oracle.
    Checklist 370 item/13 kategori. Pakai untuk pola per jenis protokol sebelum hunt.
    SWC Registry: https://swcregistry.io — klasifikasi kelemahan kontrak.
    Secureum: seri Ethereum/Solidity 101–201, Audit Findings 101/201, checklist pitfalls.
    ConsenSys Smart Contract Best Practices + SCSVS + Solcurity Standard — checklist audit terstruktur.
    crytic/awesome-ethereum-security — daftar kurasi referensi keamanan Ethereum.
    DeFiHackLabs (SunWeb3Sec) — reproduksi insiden hack nyata pakai Foundry.
    Immunefi Vulnerability Library — pola per kelas bug (referensi saja; submit Immunefi berfee, bukan gratis).
    Hacker101 + Hacktivity (HackerOne) — pola appsec & writeup terdisclose.


3. Latihan (gratis, lokal/testnet)

    Ethernaut (OpenZeppelin): https://ethernaut.openzeppelin.com — ±41 level, dasar bug class.
    Damn Vulnerable DeFi v4 (The Red Guild): 18 challenge Foundry lokal — flash loan, oracle, governance, wallet, proxy.
    DeFiHackLabs: tulis exploit insiden nyata sebelum buka solusi mereka.
    Paradigm CTF archives (2021–2023) + Remedy CTF archives — level lanjut, jalan lokal.
    EVM Puzzles — opcode/calldata.
    Capture The Ether: lewati, testnet Ropsten sudah deprecated.


4. Pola bug wallet/SDK yang terbukti dibayar / dinilai Medium

Checklist hunt wallet (dari audit CertiK Gem Wallet Apr 2026 + Coinspect Wallet Security Ranking + writeup payout):

 1. eth_sign masih didukung tanpa warning = blind-sign permit drain. Contoh dibayar: Unstoppable Wallet $20 (severity dinilai none)
    — https://mikeystrauss.com/posts/a-one-tap-token-drain-in-unstoppable-wallet-and-the-20-bug-bounty-it-earned/
 2. EIP-712 domain.chainId tak divalidasi vs chain aktif (Gem GEW-06 Medium; Fluent kita sama). Wallet benar
    (MetaMask/Rabby/OneKey) menolak/warning; yang gagal: Kraken, TokenPocket, Coin98 (sebagian).
 3. SIWE (EIP-4361) origin/domain/chainId mismatch tak divalidasi (Gem GEW-08 Medium). Gagal di OneKey/Coin98/imToken; benar di
    MetaMask/Rabby/TokenPocket.
 4. Permit/Permit2: display tak validasi spender, allowance unlimited tak ditandai, domain/verifyingContract tak ditampilkan (Gem GEW-
    09).
 5. allowance() kirim tx bukan read (IoTeX kita), validateAddress terima non-20-byte.
 6. Origin spoofing extension (Minerva kita), chain_id parsing fallback diam-diam ke 1 (Bitget SDK/BlockSec), hash_typed_data_v4 salah,
    panic/DoS signing.
 7. Split-parser WYSIWYS: UI parse ketat, encoder longgar — duplicate JSON key, integer non-kanonis, decoy key tak ter-hash,
    chainId/verifyingContract dihilangkan dari types tapi ditampilkan dari domain. Referensi: https://othos.io/blog/what-you-see-is-not-
    what-you-sign-eip712-wallet-gaps/
 8. WalletConnect CAIP-2 scope tak ditegakkan per request (chainId sesi vs payload).

Sumber pola wallet:

    https://static.gemwallet.com/audits/Gem-Wallet-CertiK-Security-Audit-April-2026.pdf
    https://wallets.coinspect.com/reports/metamask-android/ (pembanding perilaku benar + laporan wallet lain di situs sama)


5. Platform & gate (gratis vs tidak)

    GitHub PVR: gratis, hanya repo yang mengaktifkan (SECURITY.md bukan bukti — cek tab Security/API). Limit resmi: 25 laporan/24
    jam per reporter, 5/repo, repo terima maks 10/24 jam; periode mulai dari laporan pertama yang terhitung. Docs:
    https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately
    BugRap: ±50 program open, fee $0 pada yang sudah kita submit; verifikasi per program (tabel floor, payout wallet, KYC).
    Remedy (r.xyz): ±6 program open; USDFC sudah kita submit; PancakeSwap/AUTOfinance/UFarm sudah bersih jangan ulang.
    HackerOne: BBP butuh ID verification (Veriff) + tax form sebelum payout — antre KYC kita (Notion/Chia/Neon/Phabricator/Tor/OTF)
    jangan submit sebelum beres. VDP gratis tapi tak bayar.
    Immunefi: berfee credits sejak Mar 2026 + KYC/invoice — bukan gratis, skip kecuali Ayah setuju modal.
    Cantina/Sherlock/Code4rena (tutup 2026)/huntr/YesWeHack/Bugcrowd/HackenProof/Intigriti: KYC/fee/deposit — gate gagal untuk
    kita.
    Agregator pembanding program (cek ulang di halaman resmi sebelum hunt): https://bugbounty.fyi/lists/no-kyc — 83 program tanpa
    KYC terdaftar, mayoritas Immunefi (berfee) jadi tetap saring gate sendiri.
6. Program live yang relevan (verifikasi ulang sebelum hunt)

   BugRap program wallet/SDK dengan floor Low jelas (pola Wizz Wallet Low $50–100/Medium $100–500 USDC, tanpa syarat identitas
   dinyatakan — tapi Wizz sudah bersih, jangan ulang; pakai sebagai pola tabel).
   Conflux bug-bounty-program (PVR, Low $50–200/Medium $200–1.000 CFX): Fluent + Conflux Go antre submit, jangan dobel.
   Minerva (PVR, Medium $2.500/Minor $1.000): antre retry limit advisory.
   IoTeX Ecosystem Bounty: 2 laporan tersubmit, review bulanan, jangan ulang.
   Remedy USDFC: tersubmit, monitor.
   Target bersih/jangan ulang: daftar lengkap di ~/memory/topics/bug-bounty.md (36 laporan tersubmit, 0 cair per 18 Des malam).


7. Workflow hunt yang dipakai

 1. Skor target: live + floor jelas + payout wallet + review cepat + route non-email.
 2. Cek GHSA/known-issue/versi patch (pelajaran SP1 duplikat).
 3. Static pass Slither → baca manual fungsi signing/allowance/access control.
 4. Invariant Echidna/Medusa/Foundry dari crytic/properties bila kontrak token/vault.
 5. PoC lokal 1 perintah: Foundry untuk kontrak, node mock-provider untuk wallet SDK (tangkap request, assert
   chainId/domain/spender).
 6. Laporkan ke Ayah: peluang % + nominal realistis + draft, tunggu persetujuan sebelum submit.


8. Tambahan 19 Des siang (writeup payout, checklist, tools, program)

Writeup payout wallet/SDK baru

   Trust Wallet Core / Binance (Bugcrowd): bug WYSIWYS Tron — raw_json.txID dipercaya verbatim, UI menampilkan tx berbeda dari
   yang ditandatangani. Fix PR #4666/#4737 publik. Dibayar $1.000 (P3) setelah 8 bulan, awalnya ditawari $200 P4. Pelajaran: derived-
   data field (txID/hash) yang diterima dari dApp tanpa recompute = kelas bug signing bernilai; payout platform besar lambat &
   severity ditawar turun. https://digitalguards.nl/blog/binance-trust-wallet-bug-bounty.html
   Coinspect Wallet Security Ranking per-wallet (skor per cek, berguna buat target hunt + pembanding perilaku benar): 1inch Android
   dan Coin Wallet (iOS/Android) serta Fox Android gagal EIP-712 chainId mismatch (0/3.5) dan sebagian gagal SIWE domain; Coinbase
   Wallet lolos keduanya. Catatan: temuan yang sudah dipublikasikan Coinspect = duplikat, jangan submit ulang; pakai sebagai pola
   cek ke wallet lain yang belum diuji.
       https://wallets.coinspect.com/reports/1inch-android/
       https://wallets.coinspect.com/reports/coin-wallet-android/
       https://wallets.coinspect.com/reports/coinbase-wallet-android/
       https://wallets.coinspect.com/reports/fox-android/


Checklist / repo audit tambahan (resmi/terpercaya, gratis)

   Trail of Bits skills marketplace (repo resmi trailofbits/skills): plugin smart-contract scanner multi-chain
   (Solana/Cairo/Cosmos/Substrate/TON/Algorand), token-integration checklist, entry-point analysis, variant analysis, fp-check. Ambil
   pola checklist-nya saja; jangan install plugin tanpa review.
   OfficierCia/tips-solidity-code-auditors: field guide auditor (recon, static arsenal, manual checklist access
   control/token/upgradeability/oracle). https://github.com/OfficierCia/tips-solidity-code-auditors
   crytic/not-so-smart-contracts: contoh vuln nyata per kelas (reentrancy, overflow, dll) buat latihan pola.
   Rari-Capital/security-checklist + OriginProtocol/security: checklist audit opinionated.
   a16z/metamorphic-contract-detector: deteksi red flag metamorphic proxy.
   QuillAudits pre-audit checklist 45 cek/8 grup (scope, invariants, access control, oracle, upgradeability, deployment keys):
   https://shield.quillaudits.com/tools/smart-contract-audit-readiness-checklist/


Tools fuzz/static tambahan

   Decurity semgrep-smart-contracts: rule Semgrep dari exploit DeFi nyata (reentrancy borrowFresh, sweepToken, oracle manipulation,
   encodePacked collision), registry p/smart-contracts. Solidity masih experimental di Semgrep, taint intra-procedural butuh --pro;
   pakai sebagai triage pola saja. https://github.com/decurity/semgrep-smart-contracts
   Mythril (ConsenSys) symbolic execution + Manticore (Trail of Bits) + Securify (ChainSecurity): pelengkap Slither untuk jalur sempit;
   berat, pakai selektif.
    Trail of Bits eth-security-toolbox: Docker image berisi tool audit; hanya bila perlu, jangan install sembarangan di VM utama.


Daftar program (agregator, verifikasi ulang resmi)

    bugbounty.fyi BugRap: 50 program, 33 bayar Low (median Low $200, Medium $1.000), tak ada fee/deposit per laporan terdaftar; 24
    fiat / 25 crypto — saring payout crypto wallet. https://bugbounty.fyi/platforms/bugrap
    bugbounty.fyi no-KYC: 83 program, mayoritas Immunefi (berfee, skip), Remedy 4; company-run contoh QNAP/LunoVPN (LunoVPN
    email-only, sudah gate-fail untuk kita). https://bugbounty.fyi/lists/no-kyc


9. Tambahan 19 Des sore: repo/skill baru + tools terinstall terverifikasi

Gate tetap: fee/deposit/dana nol, KYC boleh (tahap disebut di depan, Ayah kerjakan sendiri), PoC lokal, peluang % + nominal realistis
sebelum submit. Repo di bawah hanya diadaptasi polanya (parafrase, atribusi di SKILL.md), tidak diinstall, script-nya tidak dijalankan.


Repo/skill baru yang diadaptasi polanya

    ComposableSecurity/SCSVS (515★, CC BY-SA 4.0 per README, tanpa file LICENSE): ID requirement stabil G/C/I + compliance score →
    tag temuan kontrak.
    OWASP/wstg (10.710★, CC-BY-SA-4.0): ID skenario WSTG berversi → tag temuan web2 + gate checklist per kategori.
    OWASP/CheatSheetSeries (34.540★, CC-BY-SA-4.0): referensi remediasi untuk bagian fix laporan.
    KathanP19/HowToHunt (7.403★, GPL-3.0): metodologi per fitur (password reset/MFA/OAuth/race/account takeover) → routing web2
    fitur-dulu. Teknik live probing-nya wajib difilter scope.
    Pbuddy0/web3-drainer-anatomy (1★, CC BY-NC-SA per README): anatomi payload permit/Permit2/EIP-3009/EIP-
    7702/Seaport/eth_sign/ERC-1271 → checklist "apa yang ditandatangani". Exercise jangan dijalankan.
    coral-xyz/sealevel-attacks (673★, lisensi tidak terverifikasi): pasangan insecure/secure Anchor → template PoC Solana.
    Copenhagen0x/solana-security-standard (MIT belum terverifikasi langsung): rule ID SOL-0XX; jangan pasang CLI/MCP/Action-nya.
    PositiveSecurity/ton-audit-guide (49★, lisensi tidak terverifikasi): message-flow + bounce/partial-execution gate hunt TON.
    CosmWasm/advisories (lisensi tidak terverifikasi): cek versi target vs CWA sebelum hunt Cosmos.
    mariano-aguero/cairo-starknet-security-cheatsheet (2★, MIT): peta grep awal Cairo, verifikasi ke Cairo Book.
    ZephrFish/BugBountyTemplates (522★, Apache-2.0): filter do-not-submit + template bertingkat. ajaysenr/HackerOne-Disclosed-
    Reports (97★, lisensi tidak terverifikasi): kalibrasi nominal/peluang dari disclosed serupa, riset internal saja.
    zrack/security-audit-skill (2★, MIT): format finding confidence % terpisah severity + coverage limits wajib. Jangan jalankan installer-
    nya.


Ditolak/ditunda

    Auditware/AuditVault: agregasi Solodit yang sudah punya + script generator belum diaudit. evertrustai/bug-bounty-checklist: klaim
    6.118 test case tanpa provenans. MonkeyNull/security-auditor: install curl|sh. devanshbatham/Awesome-Bugbounty-Writeups:
    tanpa lisensi, basi 2023. dheeraj-jayaswal companion + parhamf6/sec-playbook: lisensi/format belum layak adaptasi.


Tools terinstall + terverifikasi 19 Des sore (smoke test lokal lolos)

                  Tool                       Versi              Sumber resmi                    Verifikasi                       Guna

                                                                                                                        static web2+Solidity,
                                                        PyPI semgrep → venv           rule lokal eval() → 1             custom rules; --
  Semgrep                                   1.190.0
                                                        bugbounty                     finding                           metrics=off, rules lokal
                                                                                                                        terpin

                                                                                                                        symbolic test Foundry;
                                                                                                                        pre-1.0/stale, batasi
                                                        PyPI halmos → venv
  Halmos                                    0.3.3                                     --version/--help                  solver memory; coba
                                                        bugbounty
                                                                                                                        forge test --symbolic
                                                                                                                        dulu

                                                        binary crytic/echidna
                                                                                      SHA-256 a77a9050… OK,             property/invariant fuzz
  Echidna                                   2.4.0       release →
                                                                                      --version/--help                  + symbolic worker
                                                        ~/workspace/tools/bin

  Medusa                                    1.5.1       binary crytic/medusa          SHA-256 ddfe1517… OK,             invariant fuzz paralel
                                                        release →                     --version/--help                  coverage-guided
                Tool                     Versi        Sumber resmi                    Verifikasi                  Guna

                                                 ~/workspace/tools/bin

                                                                                                         detektor statis opini-
                                                 PyPI eth-wake → venv                                    kedua pengganti
Wake                                    5.0.0                                --version/--help
                                                 ~/.venvs/wake                                           Aderyn + harness
                                                                                                         Python

                                                                             checksums.txt resmi OK,
                                                 binary gitleaks release →                               secret scan lokal repo
gitleaks                                8.30.1                               scan dir bersih "no leaks
                                                 ~/workspace/tools/bin                                   target/sendiri
                                                                             found"

                                                 binary google/osv-          osv-                        triase dependensi
osv-scanner                             2.8.0    scanner release →           scanner_SHA256SUMS          rentan (sering out-of-
                                                 ~/workspace/tools/bin       OK, --version               scope, hati-hati)

                                                 npm solhint →               --version + lint Vuln.sol   linter Solidity, opsional
solhint                                 6.2.5
                                                 ~/workspace/tools           jalan                       (noise style)

Sudah ada sebelumnya: Foundry
1.9.0, Slither 0.11.6 (smoke: deteksi
reentrancy-eth di kontrak contoh),
solc 0.8.20.

Skip/tunda: Aderyn (diarsip Nov
2026, binary ditarik 13 Nov),
Mythril (beku Mar 2024, rapuh
Python 3.12), Brownie (tidak
terawat), Certora cloud (upload
source target + API key), CodeQL
(~938MB, lisensi OSI-only, berat
RAM 8GB), TruffleHog (verifikasi
secret kontak provider; gitleaks
dipilih), hevm (cadangan symbolic,
butuh z3 eksternal).
