---
name: bughunter-strix
description: Strix (usestrix/strix) AI pentesting — markdown-only guidance. Use only on in-scope bug bounty targets, own dummy/local/fork/testnet, with gate first and reproducible PoC. No script/hook/API key bundled.
---

# Bughunter Strix

Sumber resmi: https://github.com/usestrix/strix (Apache-2.0), docs https://docs.strix.ai
Audit: autonomous AI pentesting agents, multi-agent, HTTP proxy (Caido), browser exploitation, shell/Python sandbox, recon/OSINT, SAST+DAST, PoC validation, CVSS/OWASP reporting, CI/CD integration, 9 skills bawaan (api/app/ci/code-fix/managed/owasp/pentest/web-app). Prasyarat resmi: Docker berjalan + LLM API key provider sendiri. Installer resmi `curl | bash` — JANGAN jalankan tanpa audit script; pilih pipx/uv/pip `strix-agent` atau clone repo resmi dan baca install script dulu.

## Gate dulu (wajib)
1. Rules -> scope/exclusions -> known issues resmi sebelum test. Reward tunai jelas, payout, fee, KYC/IDV, channel resmi, AI/automated-scanning rule program.
2. Program melarang automated scanner/AI testing = STOP, manual saja / draft bos kirim sendiri bila AI-sent ditolak.
3. Target hanya: scope resmi program, akun dummy sendiri A/B, local/fork/testnet, repo sendiri. Jangan data/dana orang, jangan mainnet/production di luar scope.
4. API key LLM milik sendiri di env lokal/VPS sendiri, jangan kirim ke chat/repo/log. Skill ini tidak membawa script/hook/API key.

## Cara pakai aman
- Lokal dulu: `strix --target ./app-directory` pada kode dummy/sendiri; hasil di `strix_runs/<run-name>`, viewer lokal `strix view` bind 127.0.0.1, jangan expose port/token viewer ke internet.
- Web/API in-scope: target exact dari scope, rate manual wajar, header riset bila program mewajibkan, dummy A pemilik + B tanpa akses + unauth negative control.
- API contract: OpenAPI/Swagger/Postman dummy + base URL in-scope saja.
- Matikan auto-fix/PR/CI cloud pada repo orang; auto-fix hanya repo dummy/sendiri sesudah review diff.

## Validasi temuan (5 saringan)
Intended behavior melarang, boundary + pihak dirugikan jelas, data privat/sensitif atau state-changing, negative control A/B/unauth membuktikan beda izin, scope/duplicate/known-issue + dampak realistis lolos. Output Strix bukan bukti: reproduce manual dummy/local, evidence redacted, odds jujur, anomali kecil tetap laporkan, jangan klaim clean tanpa ledger clean/inconclusive/blocked.

## Larangan
Tanpa brute-force/credential stuffing/DDoS/scanner agresif/social engineering, tanpa exfiltrasi data orang, tanpa persistence/backdoor, proof minimal lalu stop. Submit hanya channel resmi sesudah approval, satu issue per report, severity + PoC reproducible.
