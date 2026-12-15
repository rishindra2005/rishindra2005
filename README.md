<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Risheendra. A sieve strip from 2 to the billionth prime, 22,801,763,489, found in 31 ms.">
</p>

I build things that have to be fast, then measure them against the best open competitor: an assembly sieve against primecount, a kernel scheduler against CFS, a web server against a public leaderboard. The work runs from x86-64 assembly and eBPF up through CUDA kernels, agent tooling and full products, and I founded Alephtex, an AI-assisted LaTeX workspace. B.Tech (Hons.) CSE at Aurora University, 2024–2028.

### Selected work

| Project | What it does | The number |
|---|---|---|
| [Billionth prime under a second](https://github.com/rishindra2005/quest-to-find-1billion-primes-under-a-sec) | Hand-written x86-64 assembly and AVX-512 sieve plus prime counting, verified against OEIS | p(10⁹) = 22,801,763,489 in **31 ms**; exact up to p(10¹²) in 3.4 s |
| [scx_optima](https://github.com/rishindra2005/scx_optima) | sched_ext (eBPF) CPU scheduler for P/E-core laptops, with a paper and artifact bundle | pipe latency **2.55 µs** vs 16.06 µs under CFS |
| [multicore-server-challenge](https://github.com/rishindra2005/multicore-server-challenge) | Clean-room Rust + io_uring server with hand-written Blowfish assembly for bcrypt | **115,000** concurrent users validated on 8 cores |
| [wa-desk](https://github.com/rishindra2005/wa-desk) + [wa-bridge](https://github.com/rishindra2005/wa-bridge) | Local-first desktop app (Rust, Tauri, Svelte) for a personal WhatsApp archive, on a Go bridge with an MCP server | **389** Rust tests, 107 Playwright e2e; v0.4.0 six days after the first commit |
| [x402-avm](https://github.com/x402-avm) | SDKs that let AI agents pay per API call or MCP tool over HTTP 402, in ALGO or USDC | **8** public repos, ~590 tests, released in about 14 hours |
| [gpu-unlock-ada](https://github.com/rishindra2005/gpu-unlock-ada) | Added the RTX 4070 Laptop as a target to a kernel module that lifts a tensor-core speed cap | BF16 GEMM **40.5 → 75.6 TF/s** (+86.6%) |
| [logicpp](https://github.com/rishindra2005/logicpp) | C++20 / Qt 6 digital-logic simulator with nine-state signals and an 8-bit CPU running Pong | **74/74** end-to-end cases passing |

### By area

**Systems & kernels** · [scx_optima](https://github.com/rishindra2005/scx_optima) · [multicore-server-challenge](https://github.com/rishindra2005/multicore-server-challenge) · [logicpp](https://github.com/rishindra2005/logicpp) · [java_profiler](https://github.com/rishindra2005/java_profiler) (JVMTI agent) · my_cool_os (private: x86_64 hobby OS in Rust that runs DOOM and compiles C on itself)

**GPU & inference** · a from-scratch CUDA engine for Qwen3.5-9B that runs the exact GGUF weights at 91 tok/s for one user and 1,100 tok/s for 32 on an 8 GB laptop GPU (private) · [gpu-unlock-ada](https://github.com/rishindra2005/gpu-unlock-ada) · [vothor](https://github.com/rishindra2005/vothor) (Rust GPU monitor) · [segmentation-offroad](https://github.com/rishindra2005/segmentation-offroad) · [trackmania-ai](https://github.com/rishindra2005/trackmania-ai) · [Quantum-Tunnaling](https://github.com/rishindra2005/Quantum-Tunnaling)

**Agents & payments** · [x402-avm](https://github.com/x402-avm) · [agastya-assist](https://github.com/rishindra2005/agastya-assist) (voice assistant for government portals, 11 Indian languages) · [SQLMCP](https://github.com/rishindra2005/SQLMCP) · [Paytm_hackthon](https://github.com/rishindra2005/Paytm_hackthon) (payments OS, 422 tests, built in a day)

**Products** · [wa-desk](https://github.com/rishindra2005/wa-desk) · Alephtex (private: collaborative LaTeX with sandboxed compiles, AI edits and billing, 73 API routes) · [car-game](https://github.com/rishindra2005/car-game) (WebGPU street racer, procedural cars and audio)

**Earlier** · [Image-Aesthetic-Prediction](https://github.com/rishindra2005/Image-Aesthetic-Prediction) (6th place, AIIJC 2023) · [Pneumonia-Detection](https://github.com/rishindra2005/Pneumonia-Detection) (finalist, AIIJC 2021) · [ProECG](https://github.com/rishindra2005/ProECG) · [Dataclenz](https://github.com/rishindra2005/Dataclenz)

### Currently

Shipping [wa-desk](https://github.com/rishindra2005/wa-desk) releases. The prime engine was just extended to exact answers from p(10⁹) in 31 ms to p(10¹²) in 3.4 s, and my clean-room server entry is up for review in the [challenge repo](https://github.com/arjaythedev/multicore-server-challenge/pull/237).

---

[LinkedIn](https://www.linkedin.com/in/risheendra) · [Hugging Face](https://huggingface.co/risheendra) · rishindra.hackbox@gmail.com
