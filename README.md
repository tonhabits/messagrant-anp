# Messagrant ANP

Web-OS hybrid & orchestrator AI deterministik. Dua inti proyek hidup di sini: **Messagrant** (Web-OS + storage virtual + gateway API) dan **Red Bean 3** (mesin penalaran deterministik C++20 + vault `.rbn`).

Lihat [docs/blueprint.md](docs/blueprint.md) untuk peta arsitektur lengkap dan status klaim teknis.

## Struktur

- `src/core/`     - engine inti C++20 (Red Bean: rubik synth, state vault, grammar mask, CRC64)
- `src/storage/`  - cloud-chunked storage (chunking, enkripsi, byte-range, driver)
- `src/network/`  - WebRTC swarm, API gateway, OAuth & state sync
- `src/engines/`  - engine pluggable (WebGPU, swarm MoE, bridge)
- `src/ui/`       - shell Web-OS (HTML/TS/CSS)
- `relay/`        - signaling relay ringan
- `docs/`         - rancangan & blueprint
- `tests/`        - unit test deterministik

## Build

Belum ada kode sumber. Fondasi build (CMake native + Emscripten) ditambahkan pada tahap 1 sesuai blueprint.

## Lisensi

MIT — lihat `LICENSE`.
