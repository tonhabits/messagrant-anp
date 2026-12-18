# Blueprint: Red Bean 3 / Messagrant

Rangkuman arsitektur dari dokumen sumber di `red-bean-3` dan `messagrant-wellq`, disusun ulang sebagai rancangan publik. Bagian akhir memisahkan klaim yang terukur dari yang masih visi.

## 1. Identitas

- Red Bean 3: mesin penalaran deterministik C++20 (~33 MB) + vault pengetahuan terindeks (`.rbn`).
- Messagrant: Web-OS hybrid yang mengorkestrasi instance, storage virtual, jaringan, dan model open-weight.
- Prinsip bersama: zero-bloat (tanpa Python/PyTorch/Electron di inti), deterministik (CRC64/SHA-256), bisa dibaca via `mmap`/byte-range, lisensi terbuka.

## 2. Red Bean 3: komponen mesin

| Modul | Fungsi |
|---|---|
| `hal/platform_hal.hpp` | Zero-copy mmap (POSIX/Windows/Wasm), append-only lock, SIMD XOR/popcnt |
| `core/rubik_synth` | Sintesis permutasi bit berbasis seed primitif (XOR, ROTL, PEXT, PDEP) |
| `core/state_vault` | Fixed-size recurrent state (O(1) memori), ring 512 KB |
| `core/grammar_mask` | Bitmask grammar constraint (JSON, C++, OpenSCAD, DXF, dll.) |
| `vault/merkle_vault` | `.rbn` append-only + rantai Merkle SHA-256 + crash recovery |
| `vault/vun_federation` | Box-in-Box Radix-Trie + B-Tree, federasi multi-kartrid |
| `bapc/` | Kompilasi/dekompilasi prompt <-> `.rbn`, Matrix-Key DRM (ChaCha20-Poly1305) |
| `autonomous/gap_scanner` | Antrean `challenge/`, pemindaian celah modalitas, validasi sandbox |
| `autonomous/stream_distiller` | Penyerapan aliran web, persona cartridge |
| `core/rb4_evolver` | Shadow mutation + regression gate untuk Red Bean 4 |

Format `.rbn`: header 64 byte (`magic "RBN3CORE"`, versi, flag lisensi/enkripsi), blok Merkle berantai dengan `ModalityType`, `prev_block_hash`, `payload_hash`, `confidence_score`, footer `ENDBLOCK`.

Kontrol: CLI `redbean --query/--daemon/--bapc-compile/--bapc-decompile`, sinyal `SIGUSR1` (pause + checkpoint atomik) / `SIGUSR2` (resume), Web UI tertanam, endpoint OpenAI-compatible (`/v1/chat/completions`, `/v1/models`).

## 3. Messagrant: 6 lapisan

1. Shell Web-OS multi-tab + UI guardrails.
2. OAuth PKCE (Google/GitHub) + cross-device state recovery.
3. Userspace, marketplace engine, antrean `challenge/`.
4. Storage virtual (thin-provisioning logis), chunking zstd + ChaCha20, backend Telegram/HF byte-range.
5. Relay signaling, WebRTC mesh, API key gateway OpenAI-compatible.
6. Engine hybrid: WebGPU lokal, swarm MoE, slot engine pluggable.

## 4. Menggabungkan keduanya

```
User (browser / Tauri shell)
   |
   +- Red Bean 3 core (~33 MB) -- vault.rbn (mmap, CRC64/Merkle)
   |     +- challenge/ watcher, gap scanner, grammar mask
   |
   +- API Gateway OpenAI-compatible (sk-msg-...)
   |     +- Model besar via inference provider (API mount)
   |     +- Model kecil lokal (WebGPU / llama.cpp server)
   |
   +- Cloud-chunked storage (HF byte-range, Telegram, R2)
```

Dua jalur eksekusi dipisah tegas: Red Bean (deterministik, lokal) dan LLM MoE konvensional (bobot besar, mount/offload). Mereka tidak berbagi hukum komputasi yang sama.

## 5. Status klaim (ringkas)

**Terukur / standar:** format `.rbn` biner sendiri, mmap, Merkle/SHA-256, ChaCha20-Poly1305, zstd, grammar-constrained decoding, API gateway, OAuth, chunked storage, expert offload (pola KTransformers/llama.cpp), kuantisasi GGUF IQ1-IQ4.

**Perlu diukur:** TPS/TTFT di hardware target, hit-rate cache expert, batas WebGPU per perangkat, throughput byte-range nyata.

**Visi / belum terbukti:** "0% halusinasi", "infinite context O(1)", "3.000-15.000 TPS", "secara fisik setara 5T parameter dari seed 32 MB", "400 TB fisik", browser swarm skala besar.

Catatan realistis: kualitas penalaran sebuah mesin berasal dari bobot/knowledge yang dipelajarinya. Mesin kecil deterministik + retrieval bagus untuk tugas terstruktur dan grounded, tetapi bukan pengganti model frontier untuk penalaran umum. Blueprint ini karena itu memisahkan peran: Red Bean untuk logika cepat tertarget, LLM besar untuk penalaran luas.

## 6. Langkah bertahap

1. Fondasi: `CMakeLists.txt`, `platform_hal.hpp`, format `.rbn` + unit test.
2. Core: rubik_synth, state_vault, grammar_mask dengan test bit-exact.
3. Vault: merkle_vault, vun_federation.
4. BAPC + DRM.
5. Daemon + challenge engine + API gateway.
6. UI Web-OS + integrasi Messagrant.
