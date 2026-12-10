# PearlMax v0.3.0 — High-Efficiency Pearl (PRL) V3 NVIDIA Miner

Native SASS cubin kernels for **Blackwell (`sm_120a`), Ada (`sm_89`), Ampere (`sm_86`/`sm_80`), and Turing (`sm_75`)** with L2-aware auto-geometry, CUDA Graph launch capture, and <1 ms `clean_jobs` preemption.

- **Dev fee:** `2.0%` (60s every 50 min, pre-connected for zero GPU stall)
- **Supported pools:** Kryptex (`v2` gzip SSL/TCP), HeroMiners (`zstd`/raw), LuckyPool, Suprnova, AriaPool (`--dialect auto`)
- **Platform:** Linux x86_64 (CUDA driver >= 550; Blackwell >= 570) + HiveOS

## Measured Hashrates (Pearl V3, `K=65536`, Gate 1 Bit-Exact Verified)

| GPU | Arch | PearlMax Effective TH/s |
| :--- | :--- | :---: |
| **RTX 5090** | Blackwell (`sm_120a`) | **414.2 TH/s** |
| **RTX 4090** | Ada (`sm_89`) | **323.5 TH/s** |
| **RTX 5070 Ti** | Blackwell (`sm_120a`) | **180.7 TH/s** |
| **RTX 4070** | Ada (`sm_89`) | **119.2 TH/s** (194W, 0.616 TH/W) |
| **RTX 3090** | Ampere (`sm_86`) | **108.8 TH/s** (229W, 0.474 TH/W) |
| **RTX 2080 Ti** | Turing (`sm_75`) | **63.1 TH/s** |

## HiveOS Quick Setup (30 seconds)
1. **Flight Sheet -> Coin:** `PRL` -> **Miner:** `Custom` -> **Setup Miner Config**
2. **Installation URL:**
   `https://github.com/brokeninfinityx/pearlmax/releases/download/v0.3.0/pearlmax-hiveos.tar.gz`
3. **Hash algorithm:** `pearlhash`
4. **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
5. **Pool URL:** `stratum+ssl://prl.kryptex.network:8048` (or `stratum+tcp://us.pearl.herominers.com:1200`)
6. **Extra config arguments:** `--dialect auto --lock-mem-idle`
7. **OC Tip:** Lock memory clock to `810 MHz` in HiveOS to save 20–40W with zero hashrate loss.

## Standalone Linux CLI
```bash
chmod +x pearlmax
./pearlmax mine \
  --pool stratum+ssl://prl.kryptex.network:8048 \
  --wallet YOUR_WALLET \
  --worker rig0 \
  --dialect auto
```

## SHA256 Checksums
420624bfd72a5f9e0cf8e84dbbf476f2d2522f357a32dd38cc8d3a3107ba3c00 pearlmax d8d09ac0c55d95aebe4bc92b7e1e61da03d3ac3140c6539e2d28d3e53acb7437 pearlmax-hiveos.tar.gz
