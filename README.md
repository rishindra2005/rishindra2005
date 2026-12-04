# Risheendra

I'm a B.Tech CSE student (Aurora University, 2024 to 2028) in Telangana, India. I like making things fast and then measuring honestly whether they are: assembly sieves, Linux kernel schedulers, GPU kernels, io_uring servers. I also build products, and I run a LaTeX-editor startup, Alephtex, on the side.

## Things I would point you to

- [quest-to-find-1billion-primes-under-a-sec](https://github.com/rishindra2005/quest-to-find-1billion-primes-under-a-sec): hand-written x86-64 assembly and AVX-512 that finds the 1,000,000,000th prime (22,801,763,489) in about 31 ms on one core, checked against OEIS. A full sieve to that point takes 898 ms on 24 threads. Both numbers are in the README, with the method behind each.
- [scx_optima](https://github.com/rishindra2005/scx_optima): a sched_ext (eBPF) CPU scheduler for asymmetric P/E-core machines, with a paper and artifact bundle. Pipe latency 2.55 us vs 16.06 us under CFS in a QEMU/KVM suite; it also loses on kernel compile (+83%), and the write-up says so.
- [wa-desk](https://github.com/rishindra2005/wa-desk) and [wa-bridge](https://github.com/rishindra2005/wa-bridge): a desktop client for a personal WhatsApp archive (Rust, Tauri, Svelte) on a Go bridge with an MCP server. 389 Rust test functions and 107 Playwright e2e tests; v0.4.0 shipped three weeks after the first commit.
- [x402-avm](https://github.com/x402-avm): open-source SDKs for paying per API call or MCP tool in ALGO or USDC on Algorand. 8 public repos, around 590 tests, a 64-listing demo marketplace.
- [multicore-server-challenge](https://github.com/rishindra2005/multicore-server-challenge): my clean-room Rust + io_uring entry. 115,000 concurrent users validated on a Docker rig, against 150,000 for the leader on the same rig. It does not win; the README is upfront about that.
- [gpu-unlock-ada](https://github.com/rishindra2005/gpu-unlock-ada): I added the RTX 4070 Laptop as an experimental target to a community tensor-throughput unlock; BF16 GEMM went from 40.51 to 75.60 TF/s on my machine (open upstream PR). Most of that project is other people's work.

Also public: [logicpp](https://github.com/rishindra2005/logicpp) (C++20 / Qt 6 logic simulator with Verilog import and export), [vothor](https://github.com/rishindra2005/vothor) (Rust system monitor), [trackmania-ai](https://github.com/rishindra2005/trackmania-ai), [agastya-assist](https://github.com/rishindra2005/agastya-assist) (voice assistant for Indian government portals). Models and training logs: [Hugging Face](https://huggingface.co/risheendra).

## Contact

[LinkedIn](https://www.linkedin.com/in/risheendra) | [Hugging Face](https://huggingface.co/risheendra) | rishindra.hackbox@gmail.com
