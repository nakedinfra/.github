<p align="center">
  <img src="../assets/logo.svg" alt="NakedInfra" width="112" height="112" />
</p>

<h1 align="center">NakedInfra</h1>
<p align="center"><strong>No OS. Just data.</strong><br/>Formally verified bare-metal infrastructure built with SPARK / Ada.</p>

---

**NakedInfra** is an open-source research ecosystem spun out of **[NaughtCrash](https://github.com/naughtcrash)** (*"Don't Just Test It. Prove It."*).

We replace multi-million-line host operating systems, containers, and GC runtimes with small, memory-safe, zero-OS bare-metal appliances designed to boot directly on `x86-64` and `ARM64` hardware — or as isolated cells inside **NakedHyper**.

> **Research Prototype — Not for Production Use.**
> These projects are experimental systems and formal-verification prototypes. They have not undergone third-party security audits; see each repository's README for exact proved, model-checked, tested, and pending boundaries.

### Architecture

```text
  C / C++ (freestanding) / Rust (no_std) / Zig / SPARK        Wasm / WASI Apps
                        |                                             |
                   [ NakedABI ]                            [ NakedWasm + NakedWASI ]
                        \                                             /
[ NakedKV ]  [ NakedProxy ]  [ NakedDNS ]  [ NakedQUIC + NakedWebTransport ]
         \         \               |                 /
          +--------- [        NakedCLI (`naked`)        ] ---------+
                             [ NakedHyper ]     <-- Type-1 separation hypervisor
                             [ NakedCore  ]     <-- Zero-OS L2-L4 runtime & Chunk_Slab
                             [ Bare Metal ]     <-- x86-64 / ARM64 (No Linux, No Dom0)
```

### Repositories (11)

#### Silicon & Runtime
| Project | Role | Current Verification |
| :--- | :--- | :--- |
| **[nakedcore](https://github.com/nakedinfra/nakedcore)** | Freestanding zero-OS runtime (`x86-64` & `ARM64` W^X, SMP, TCP/UDP, `Chunk_Slab`) | GNATprove clean, bare-metal & QEMU CI green |
| **[nakedhyper](https://github.com/nakedinfra/nakedhyper)** | Type-1 separation hypervisor (Stage-2/NPT `W^X`, dedicated + fractional CPU, `NakedBus`, `STAGE_*` ELF64 validator) | **16-unit SPARK (0 unproved, 0 justified)**, TLA+, `tcb-minimization` & QEMU CI green |

#### Multi-Language ABI & WebAssembly
| Project | Role | Current Verification |
| :--- | :--- | :--- |
| **[nakedabi](https://github.com/nakedinfra/nakedabi)** | Minimal bare-metal ABI v1 with C, Rust `no_std`, Zig & Ada SDKs — zero OS/libc | **220/220** `gnatprove`, 50 KB bare-metal `x86-64` QEMU runner, CI green |
| **[nakedwasm](https://github.com/nakedinfra/nakedwasm)** | Pure-SPARK bare-metal WebAssembly Core 1.0 (subset) interpreter — zero C/JIT, bounded fuel & memory | Flow clean (0 errors, 0 `pragma Assume`), 57 KB bare-metal `x86-64` QEMU runner, CI green |
| **[nakedwasi](https://github.com/nakedinfra/nakedwasi)** | Capability-based SPARK WASI Preview 1 + bounded `wasi:filesystem`/`wasi:sockets` adapter | **239/239** `gnatprove`, 61 KB bare-metal `x86-64` QEMU runner, CI green |

#### Networking & Protocols
| Project | Role | Current Verification |
| :--- | :--- | :--- |
| **[nakeddns](https://github.com/nakedinfra/nakeddns)** | Bare-metal authoritative DNS + RFC 8080 Ed25519 DNSSEC server | **401/401** `gnatprove`, 18/18 tests, CI green |
| **[nakedquic](https://github.com/nakedinfra/nakedquic)** | Pure-SPARK/Ada + SPARKNaCl QUIC v1/v2, TLS 1.3 & HTTP/3 engine | 4 fuzzing jobs, Linux unit/interop/bench green; `server-engine` & Windows CI being finalized |
| **[nakedwebtransport](https://github.com/nakedinfra/nakedwebtransport)** | WebTransport (Extended `CONNECT` + RFC 9297 Datagram) layer over NakedQUIC | **158/158** `gnatprove`, 5/5 live `aioquic` scenarios in QEMU, CI green |
| **[nakedproxy](https://github.com/nakedinfra/nakedproxy)** | Minimal SPARK L4/L7 edge & reverse proxy on NakedCore | Unit suite & CI green |

#### Data & Control Plane
| Project | Role | Current Verification |
| :--- | :--- | :--- |
| **[nakedkv](https://github.com/nakedinfra/nakedkv)** | Bare-metal RESP2/3 multi-tenant HA KV store (replication, `-READONLY`, fencing, failover, `-MOVED`, live migration) | 12-gate CI green (host, QEMU, 2-node HA pilot) |
| **[nakedcli](https://github.com/nakedinfra/nakedcli)** | Unified `naked` CLI, `.naked` Ed25519 package spec & declarative cluster manager | E2E & CI green |

### Honest Limitations (Open Roadmap)
- Not a POSIX/Linux replacement: arbitrary Linux binaries (`nginx`, `postgres`, `python`, `tokio` apps) are out of scope by design.
- `nakedwasm` / `nakedwasi` currently implement documented Core 1.0 / Preview 1 subsets; full `WebAssembly/testsuite` and `wasi-testsuite` conformance are pending.
- Live `nakedhyper` Stage-2/NPT `VMMCALL`/`HVC` trap plumbing for untrusted native `nakedabi` cells is still in progress.
- `nakedquic` post-quantum `ML-KEM-768`, full X.509 chain validation, `P-256`/RSA cert support, and `ARM64 RNDR` remain open.

### Engineering Philosophy

**Specify → Implement → Prove → Test → Deploy**

- Zero host OS, zero `malloc`, zero garbage collector.
- Bounded memory, explicit contracts, and fail-closed verification.
- Honest separation between what is **proved**, **model-checked**, **measured**, and **planned**.

---

*Built with [NaughtCrash](https://github.com/naughtcrash) — Less Guesswork. More Proof.*
