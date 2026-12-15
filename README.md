# Messagrant ANP

Web-OS hybrid & orchestrator AI deterministik.

## Struktur

- `src/core/`     — engine inti C++20 (CRC64, virtual arena, profiler hardware)
- `src/storage/`  — cloud-chunked storage (chunking, enkripsi, byte-range, driver)
- `src/network/`  — WebRTC swarm, API gateway, OAuth & state sync
- `src/engines/`  — engine pluggable (WebGPU, swarm MoE, bridge)
- `src/ui/`       — shell Web-OS (HTML/TS/CSS)
- `relay/`        — signaling relay ringan
- `docs/`         — dokumen rancangan & arsitektur
- `tests/`        — unit test deterministik

## Build

Belum ada kode sumber. Fondasi build (CMake native + Emscripten) ditambahkan pada Task 1.1.
