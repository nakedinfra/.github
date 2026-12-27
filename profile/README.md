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
[ NakedKV ]   [ NakedProxy ]   [ Future NakedApps ]    <-- managed by NakedCLI (`naked`)
          \          |          /
             [   NakedHyper   ]                        <-- Type-1 separation hypervisor
             [   NakedCore    ]                        <-- Zero-OS L2-L4 runtime & Chunk_Slab
             [   Bare Metal   ]                        <-- x86-64 / ARM64 (No Linux, No Dom0)
```

### Repositories

| Project | Role | Status |
| :--- | :--- | :--- |
| **[nakedcore](https://github.com/nakedinfra/nakedcore)** | Freestanding zero-OS runtime (`x86-64` & `ARM64` W^X, SMP, `1M` TCP, `Chunk_Slab`, UEFI GOP HUD) | Active research prototype |
| **[nakedhyper](https://github.com/nakedinfra/nakedhyper)** | Type-1 separation hypervisor (Stage-2/NPT `W^X`, dedicated + fractional CPU, `NakedBus`, `STAGE_*` ELF64 validator) | Verified in QEMU (`x86-64` & `ARM64`) |
| **[nakedkv](https://github.com/nakedinfra/nakedkv)** | Bare-metal RESP2/3 in-memory KV store (`1M` TCP verified on bare-metal Dell, dynamic `Chunk_Slab` tenants & KV) | Bare-metal & QEMU tested |
| **[nakedproxy](https://github.com/nakedinfra/nakedproxy)** | Minimal SPARK edge layer (`Chunk_Slab` supervisor, TLS 1.3 `HKDF`/`ClientHello` via `SPARKNaCl`, HTTP/1.1 Upgrade) | Foundation `-gnata` verified |
| **[nakedcli](https://github.com/nakedinfra/nakedcli)** | Unified `naked` CLI, `.naked` v2+v1 Ed25519 package format, GitHub Releases resolver, YAML deployer | E2E & live QEMU staging tested |

### Engineering Philosophy

**Specify → Implement → Prove → Test → Deploy**

- Zero host OS, zero `malloc`, zero garbage collector.
- Bounded memory, explicit contracts, and fail-closed verification.
- Honest separation between what is **proved**, **model-checked**, **measured**, and **planned**.

---

*Built with [NaughtCrash](https://github.com/naughtcrash) — Less Guesswork. More Proof.*
