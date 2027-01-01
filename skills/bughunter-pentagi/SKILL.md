---
name: bughunter-pentagi
description: PentAGI (vxcontrol/pentagi) self-hosted multi-agent pentest — markdown-only guidance. Use only authorized in-scope/dummy/local, Docker sandbox isolated, gate first. No script/hook/API key bundled.
---

# Bughunter PentAGI

Sumber resmi: https://github.com/vxcontrol/pentagi (lihat LICENSE/EULA.md di repo sebelum pakai komersial), self-hosted multi-agent autonomous pentesting: planner + specialized agents, 20+ tools (nmap, Metasploit, sqlmap dll) di Docker sandbox terisolasi, PostgreSQL+pgvector memory, opsional Neo4j/Graphiti, Langfuse observability, REST/GraphQL API, LLM provider sendiri (cloud gateway sendiri atau Ollama/vLLM lokal), installer interaktif Docker Compose.

## Gate dulu (wajib)
1. Rules -> scope/exclusions -> known issues resmi. Reward tunai jelas, payout, fee, KYC/IDV, channel resmi, AI/automated-scanning rule program. PentAGI = automated pentest: program melarang scanner/AI testing = STOP.
2. Hanya target authorized: scope resmi, dummy A/B sendiri, local/fork/testnet/lab sendiri. Jangan data/dana orang, jangan production di luar scope.
3. Audit installer/docker-compose/.env.example dulu; jangan curl|bash tanpa audit. API key LLM/OAuth sendiri di .env mesin sendiri (chmod 600), jangan ke chat/repo/log/screenshot. Skill ini markdown-only tanpa script/hook/API key.
4. Isolasi: Docker sandbox saja, jangan beri agent akses Docker host/root/host network, jangan expose UI/API/Postgres/Neo4j/Langfuse ke internet (bind localhost/VPN, password kuat sendiri).

## Cara pakai aman
- Definisikan target + goal + scope exact + larangan program dalam prompt flow; batasi tool/rate/surface, mode supervised, review tiap langkah state-changing.
- Dummy A pemilik, B tanpa akses, unauth negative control untuk IDOR/access-control; canary dummy.
- sqlmap/Metasploit/nmap hanya in-scope, rate wajar, proof minimal, stop sesudah bukti; jangan dump data orang, jangan persistence/lateral movement di luar scope.
- Memory/knowledge graph bisa menyimpan evidence sensitif: redacted, backup terenkripsi, hapus sesudah report selesai bila perlu.

## Validasi temuan (5 saringan)
Intended behavior melarang, boundary + pihak dirugikan jelas, data privat/sensitif atau state-changing, negative control A/B/unauth, scope/duplicate/known-issue + dampak realistis. Output agent/tool bukan bukti: reproduce manual dummy/local, evidence redacted, odds jujur, ledger clean/inconclusive/blocked.

## Larangan
Tanpa brute-force/credential stuffing/DDoS/social engineering/exfiltrasi/persistence/backdoor. Submit channel resmi sesudah approval, satu issue per report, PoC reproducible.
