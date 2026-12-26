![Awesome High-Performance Runtime & Compiler Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img align="right" alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome High-Performance Runtime & Compiler

## 🚀 Top High-Performance Runtime & Compiler Ecosystem



**Curated List of SaaS / Commercial Enterprise Platforms & Open-Source GitHub Projects**  

*Focused on Ahead-of-Time (AOT) Native Compilers, Low-Pause Garbage Collectors (ZGC/Shenandoah/C4), Polyglot VMs, WebAssembly (Wasm/WASI) Runtimes & High-Speed JS/TS/Python Engines*  

**Last updated: December 2026**



This repository tracks notable **Commercial / Enterprise Managed Platforms** and **open-source projects** for **High-Performance Runtimes & Compilers**. These execution engines and compiler toolchains eliminate cold-start latency, shrink container memory footprints, and maximize peak CPU throughput—leveraging Ahead-of-Time (AOT) native compilation, Profile-Guided Optimization (PGO), pauseless concurrent garbage collectors, WebAssembly sandboxing, and native C++/Rust/Zig JIT architectures.



**Examples** include Oracle GraalVM (Enterprise / Oracle Java SE), Azul Platform Prime, Eclipse Temurin (Enterprise Distributions), Red Hat build of OpenJDK, Amazon Corretto, JetBrains Runtime, BellSoft Liberica JDK, WebAssembly / Wasmtime (Fermyon Spin / Fastly), Deno (Deno Deploy), and Bun (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for polyglot VMs & high-performance OpenJDK distributions (`GraalVM Community Edition`, `Eclipse Temurin`, `Eclipse OpenJ9`, `Amazon Corretto`, `JetBrains Runtime`, `BellSoft Liberica`), WebAssembly & WASI runtimes (`Wasmtime`, `Wasmer`, `WasmEdge`, `Wazero`, `Spin`), ultra-fast JS/TS & Python runtimes (`Bun`, `Deno`, `Node.js / V8`, `PyPy`, `Codon`, `Mojo / MAX`), and foundational compiler backends (`LLVM`, `Cranelift`, `GCC`) — ideal for systems programmers, cloud-native architects, compiler engineers, and performance specialists.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global serverless, edge computing, and high-performance application runtime market is estimated at **$11B–$33B** for serverless architectures and **$47B–$305B** for broader edge computing in 2026 (growing at 15%–28% CAGR). The sector exhibits a **dual market structure**: it is **highly concentrated** at the hyperscale core (dominated by AWS, Azure, and GCP), while remaining **moderately to highly fragmented** at the edge and specialized runtime layer (with fierce competition among Cloudflare, Fastly, Akamai/Fermyon, Deno, and commercial JVM vendors).

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Corretto (AWS Enterprise Support)](https://amazon.com)** | Production-ready, multi-platform OpenJDK distribution backed by AWS with long-term support, cryptographic optimizations, and Graviton ARM64 tuning. | `$0/month` (100% free binaries; AWS Enterprise Support starts at `$15,000/mo` or 10% of AWS spend) | Unlimited production & commercial use forever (GPLv2+CE) with no-cost LTS updates | ~$2.96T market cap (~$797.4B TTM revenue) |
| **[Oracle GraalVM (Oracle Java SE Subscription)](https://oracle.com)** | Enterprise polyglot VM and AOT native-image compiler offering PGO, G1/ZGC low-latency GC, and 24/7 Oracle support. | `$100/year` (1–10 employees), `$1,000/yr` (11–100), `$10,000/yr` (101–500), or `$10.50/employee/mo` (3,000+) | Free forever for dev/testing; LTS releases free in production under NFTC until 1 yr after next LTS | ~$373B market cap ($67.4B FY26 revenue) |
| **[Red Hat build of OpenJDK](https://redhat.com)** | Enterprise-supported OpenJDK distribution integrated across RHEL and OpenShift with Shenandoah low-pause GC and long-term security patches. | Included with RHEL/OpenShift; standalone RHEL Server Self-Support starts at `~$349/year` | Free forever for dev & individual production up to 16 nodes via Red Hat Developer Subscription | ~$268B IBM market cap (~$69.9B TTM revenue) |
| **[Cloudflare Workers (V8 Isolates & Wasm)](https://cloudflare.com)** | Globally distributed serverless runtime executing JS, TS, Python, and Wasm inside lightweight V8 isolates with zero cold-start overhead. | `$5/month` (includes 10M requests & 30M CPU-ms/mo; `$0.30` per additional 1M requests) | `100,000 requests/day` & `10 ms CPU time/request` forever (100k KV reads/day) | ~$135B–$142B market cap (~$3B ARR) |
| **[Fermyon Cloud (WebAssembly / Spin)](https://fermyon.com)** | Managed serverless WebAssembly cloud platform executing Wasmtime-based microservices in under a millisecond with near-zero idle overhead. | `$19.38/month` (Growth Plan) | `100,000 requests/month`, `5 apps`, & `5 GB egress/month` forever (Starter Plan) | Acquired by Akamai (~$13B–$15B market cap; $26M raised prior) |
| **[Fastly Compute (WebAssembly Edge Runtime)](https://fastly.com)** | High-speed edge compute platform built on Lucet and Wasmtime compiling Rust, JS, Go, and Python into sandboxed Wasm modules. | `$0.50 per 1M compute requests` + `$0.000035 per GB-sec` duration (+ regional bandwidth) | Developer free tier with monthly free bandwidth & compute request allowance (rolls over to PAYG) | ~$3.3B–$4.4B market cap (~$739M 2026E revenue) |
| **[Deno Deploy](https://deno.com)** | Globally distributed edge serverless runtime powered by the Deno V8 isolate engine running TS and JS across 35+ regions. | `$20/month` (Pro Plan: 5M requests, 200 GiB egress, 50 hrs CPU) | `1 million requests/month`, `20 GiB egress/month`, `10 hrs CPU/month`, & `5 custom domains` forever | ~$84M est. valuation ($26M raised) |
| **[Azul Platform Prime (Zing JVM & Optimizer Hub)](https://azul.com)** | High-performance commercial JVM featuring the pauseless C4 garbage collector, Falcon LLVM-based JIT, and cloud-shared JIT compilation. | Annual per-vCore subscription (custom enterprise quotes; discounts for <$25M revenue startups) | Free forever for evaluation, testing & dev via Stream Builds (no time limit); short-term prod trial on request | ~$50M–$84M est. annual revenue (private) |
| **[BellSoft Liberica JDK (Enterprise Support & NIK)](https://bell-sw.com)** | TCK-verified commercial OpenJDK and Liberica Native Image Kit (NIK) distribution engineered for Spring Boot microservices and Alpaquita Linux. | Commercial Enterprise Support via per-core/node subscription (custom quotes; standard binaries free) | Unlimited production & commercial use forever (GPLv2+CE) for standard Liberica JDK binaries | ~$6.7M est. annual revenue (private) |



- **[JetBrains Runtime & Fleet Cloud Tooling](https://jetbrains.com)**  

  Performance-tuned OpenJDK runtime optimized by JetBrains for low-latency UI rendering, Wayland/Metal acceleration, and fast dynamic class redefinition.



## Open-Source GitHub Projects



## 🛠️ Open-Source GitHub Projects (Sorted by Stars)

- **[Node.js (`nodejs/node`)](https://github.com/nodejs/node)** [![GitHub stars](https://img.shields.io/github/stars/nodejs/node?style=social&color=white)](https://github.com/nodejs/node/stargazers)  
  MIT-licensed cross-platform JavaScript runtime built on Google's V8 JIT engine and `libuv` event loop featuring native TypeScript type-stripping, WASI support, and single-executable applications.

- **[Deno (`denoland/deno`)](https://github.com/denoland/deno)** [![GitHub stars](https://img.shields.io/github/stars/denoland/deno?style=social&color=white)](https://github.com/denoland/deno/stargazers)  
  MIT-licensed modern, secure-by-default JavaScript, TypeScript, and WebAssembly runtime written in Rust on V8 featuring native TypeScript execution, Node compatibility, and single-binary compilation.

- **[Bun (`oven-sh/bun`)](https://github.com/oven-sh/bun)** [![GitHub stars](https://img.shields.io/github/stars/oven-sh/bun?style=social&color=white)](https://github.com/oven-sh/bun/stargazers)  
  MIT-licensed all-in-one JavaScript and TypeScript runtime, bundler, test runner, and package manager built from scratch in Zig on JavaScriptCore for ultra-fast startup and I/O throughput.

- **[Zig (`ziglang/zig`)](https://github.com/ziglang/zig)** [![GitHub stars](https://img.shields.io/github/stars/ziglang/zig?style=social&color=white)](https://github.com/ziglang/zig/stargazers)  
  MIT-licensed general-purpose programming language and toolchain for maintaining robust, optimal, and reusable software with zero hidden control flow and native C/C++ cross-compilation.

- **[LLVM Project (`llvm/llvm-project`)](https://github.com/llvm/llvm-project)** [![GitHub stars](https://img.shields.io/github/stars/llvm/llvm-project?style=social&color=white)](https://github.com/llvm/llvm-project/stargazers)  
  Apache-2.0 with LLVM Exception foundational modular compiler and toolchain infrastructure (`Clang`, `LLD`, `MLIR`, `LLDB`) powering Rust, Swift, Julia, Zig, and modern JIT/AOT compilers.

- **[V8 (`v8/v8`)](https://github.com/v8/v8)** [![GitHub stars](https://img.shields.io/github/stars/v8/v8?style=social&color=white)](https://github.com/v8/v8/stargazers)  
  BSD-3-Clause Google's high-performance open-source JavaScript and WebAssembly engine written in C++, powering Chrome, Node.js, Deno, and Cloudflare Workers.

- **[GraalVM Community Edition (`oracle/graal`)](https://github.com/oracle/graal)** [![GitHub stars](https://img.shields.io/github/stars/oracle/graal?style=social&color=white)](https://github.com/oracle/graal/stargazers)  
  GPL-2.0 with Classpath Exception high-performance polyglot VM and Native Image AOT compiler compiling Java, Kotlin, Scala, JavaScript, Python, and Ruby into standalone native binaries with instant startup.

- **[Wasmer (`wasmerio/wasmer`)](https://github.com/wasmerio/wasmer)** [![GitHub stars](https://img.shields.io/github/stars/wasmerio/wasmer?style=social&color=white)](https://github.com/wasmerio/wasmer/stargazers)  
  MIT-licensed ultra-fast WebAssembly runtime supporting multiple compiler backends (Cranelift, LLVM, Singlepass) and WASIX for running server-side Wasm containers across any OS or architecture.

- **[Wasmtime (`bytecodealliance/wasmtime`)](https://github.com/bytecodealliance/wasmtime)** [![GitHub stars](https://img.shields.io/github/stars/bytecodealliance/wasmtime?style=social&color=white)](https://github.com/bytecodealliance/wasmtime/stargazers)  
  Apache-2.0 Bytecode Alliance standalone JIT/AOT WebAssembly and WASI runtime written in Rust powered by the Cranelift code generator for near-native speed and capability-based sandboxing.

- **[.NET Runtime (`dotnet/runtime`)](https://github.com/dotnet/runtime)** [![GitHub stars](https://img.shields.io/github/stars/dotnet/runtime?style=social&color=white)](https://github.com/dotnet/runtime/stargazers)  
  MIT-licensed cross-platform .NET runtime featuring CoreCLR, RyuJIT, and Native AOT compilation for high-throughput cloud microservices and low-latency workloads.

- **[QuickJS (`bellard/quickjs`)](https://github.com/bellard/quickjs)** [![GitHub stars](https://img.shields.io/github/stars/bellard/quickjs?style=social&color=white)](https://github.com/bellard/quickjs/stargazers)  
  MIT-licensed small and embeddable JavaScript engine supporting ES2023 specifications, designed for instant microsecond startup in serverless functions, IoT, and plugin sandboxes.

- **[WasmEdge (`WasmEdge/WasmEdge`)](https://github.com/WasmEdge/WasmEdge)** [![GitHub stars](https://img.shields.io/github/stars/WasmEdge/WasmEdge?style=social&color=white)](https://github.com/WasmEdge/WasmEdge/stargazers)  
  CNCF sandbox Apache-2.0 lightweight, high-performance WebAssembly runtime written in C++ optimized for cloud-native microservices, edge AI inference, and Docker/Kubernetes integration.

- **[LLRT (`awslabs/llrt`)](https://github.com/awslabs/llrt)** [![GitHub stars](https://img.shields.io/github/stars/awslabs/llrt?style=social&color=white)](https://github.com/awslabs/llrt/stargazers)  
  Apache-2.0 AWS Labs Low Latency Runtime built on QuickJS and Rust, offering up to 10x faster startup and 2x lower cost for serverless JavaScript workloads.

- **[Fermyon Spin (`fermyon/spin`)](https://github.com/fermyon/spin)** [![GitHub stars](https://img.shields.io/github/stars/fermyon/spin?style=social&color=white)](https://github.com/fermyon/spin/stargazers)  
  CNCF sandbox Apache-2.0 open-source developer tool and runtime for building and running event-driven WebAssembly microservices with sub-millisecond cold starts.

- **[wazero (`tetratelabs/wazero`)](https://github.com/tetratelabs/wazero)** [![GitHub stars](https://img.shields.io/github/stars/tetratelabs/wazero?style=social&color=white)](https://github.com/tetratelabs/wazero/stargazers)  
  Apache-2.0 zero-dependency WebAssembly runtime written in pure Go allowing Go applications to embed and execute Wasm modules without CGo overhead.

- **[LuaJIT (`LuaJIT/LuaJIT`)](https://github.com/LuaJIT/LuaJIT)** [![GitHub stars](https://img.shields.io/github/stars/LuaJIT/LuaJIT?style=social&color=white)](https://github.com/LuaJIT/LuaJIT/stargazers)  
  MIT-licensed legendary tracing Just-In-Time compiler for Lua renowned for nanosecond C FFI calls and powering OpenResty, Kong Gateway, and high-frequency network proxies.

- **[Eclipse OpenJ9 (`eclipse-openj9/openj9`)](https://github.com/eclipse-openj9/openj9)** [![GitHub stars](https://img.shields.io/github/stars/eclipse-openj9/openj9?style=social&color=white)](https://github.com/eclipse-openj9/openj9/stargazers)  
  EPL-2.0 / Apache-2.0 high-performance enterprise JVM engineered for low memory footprint, fast startup via Shared Classes Cache (SCC), and balanced throughput in containerized cloud environments.

- **[Codon (`exaloop/codon`)](https://github.com/exaloop/codon)** [![GitHub stars](https://img.shields.io/github/stars/exaloop/codon?style=social&color=white)](https://github.com/exaloop/codon/stargazers)  
  BSL-1.1 high-performance, zero-overhead Python compiler compiling Python code ahead-of-time to native machine code via LLVM without the Global Interpreter Lock (GIL).

- **[Eclipse Temurin (`adoptium/temurin-build`)](https://github.com/adoptium/temurin-build)** [![GitHub stars](https://img.shields.io/github/stars/adoptium/temurin-build?style=social&color=white)](https://github.com/adoptium/temurin-build/stargazers)  
  GPL-2.0 with Classpath Exception vendor-neutral, TCK-certified OpenJDK binaries maintained by the Eclipse Adoptium Working Group across Linux, Windows, macOS, x64, and ARM64.

- **[JetBrains Runtime (`JetBrains/JetBrainsRuntime`)](https://github.com/JetBrains/JetBrainsRuntime)** [![GitHub stars](https://img.shields.io/github/stars/JetBrains/JetBrainsRuntime?style=social&color=white)](https://github.com/JetBrains/JetBrainsRuntime/stargazers)  
  JetBrains' open-source OpenJDK fork featuring enhanced JCEF browser embedding, DCEVM hot-swap, and HiDPI font rendering.

- **[Amazon Corretto OpenJDK (`corretto/corretto-21`)](https://github.com/corretto/corretto-21)** [![GitHub stars](https://img.shields.io/github/stars/corretto/corretto-21?style=social&color=white)](https://github.com/corretto/corretto-21/stargazers)  
  AWS's open-source OpenJDK patches backporting cryptographic, garbage-collection, and ARM64 performance improvements.

- **[PyPy (`pypy/pypy`)](https://github.com/pypy/pypy)** [![GitHub stars](https://img.shields.io/github/stars/pypy/pypy?style=social&color=white)](https://github.com/pypy/pypy/stargazers)  
  MIT-licensed fast, compliant alternative implementation of Python featuring a Tracing Just-In-Time (JIT) compiler that accelerates long-running CPU-bound Python workloads by 4x–10x.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-High-Performance-Runtime-Compiler&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-High-Performance-Runtime-Compiler&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated list! If you found these resources helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new runtimes or compilers
- 📢 **Sharing** it with your developer community

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ff69b4?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub" /></a>
