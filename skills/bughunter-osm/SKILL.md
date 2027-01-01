---
name: bughunter-osm
description: osm (Limbo0x01/osm) AI bug bounty terminal agent — markdown-only guidance. Use only in-scope/dummy/local with scope sandbox, gate first, proven evidence. No script/hook/API key bundled.
---

# Bughunter osm

Sumber resmi: https://github.com/Limbo0x01/osm (MIT), docs di repo `docs/`.
Audit: AI bug bounty agent terminal (Go, 0 Go module dependencies), sandbox hanya mencapai scope, 181 playbooks/skills, 86 tools terintegrasi, model via API key sendiri atau model lokal (llama.cpp/Ollama/LM Studio/vLLM), klaim benchmark XBOW/Cybench dari repo. Install resmi `git clone` + `agent/setup.sh` — audit setup.sh dulu sebelum jalan, jangan curl|bash. Linux; macOS via VM Linux.

## Gate dulu (wajib)
1. Rules -> scope/exclusions -> known issues resmi. Reward tunai jelas, payout, fee, KYC/IDV, channel resmi, AI/automated rule program.
2. Program melarang automated scanner/AI testing = STOP/manual. AI-sent ditolak = draft bos kirim sendiri.
3. Scope exact saja: `/scope <host-in-scope>`, workspace per target, mode ask-before-change (`/mode auto` hanya bila paham risikonya). Dummy A/B sendiri, local/fork/testnet. Jangan data/dana orang.
4. API key model milik sendiri via `/connect` di mesin sendiri, jangan ke chat/repo/log. Skill ini markdown-only, tanpa script/hook/API key.

## Cara pakai aman
- Hunt terarah: sebut kelas bug + target in-scope, mis. access-control/IDOR dengan dummy A pemilik, B tanpa akses, unauth; canary data dummy A.
- `/fast-hunt` (live hosts, web archive, nuclei, proofs) hanya bila program mengizinkan automated scanning dan rate wajar; kalau tidak, manual surface-by-surface.
- Verdict osm PROVEN/NOT PROVEN bukan vonis akhir: cek kondisi pembeda (negative control), reproduce manual, evidence redacted.
- CTF tools (`osm -ctf-tools`) hanya CTF/lab sendiri.

## Validasi temuan (5 saringan)
Intended behavior melarang, boundary + pihak dirugikan jelas, data privat/sensitif atau state-changing, negative control A/B/unauth, scope/duplicate/known-issue + dampak realistis. Anomali kecil laporkan, kandidat 0 hanya sesudah uji dalam/metode beda, ledger clean/inconclusive/blocked + negatives.

## Larangan
Tanpa brute-force/DDoS/scanner agresif/social engineering/exfiltrasi data orang/persistence. Host di luar scope jangan disentuh walau sandbox memblokir. Proof minimal lalu stop, submit channel resmi sesudah approval.
