# Awesome-High-Performance-Runtime-Compiler

# Top High-Performance Runtime & Compiler Ecosystem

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

## SaaS/Hosted Platforms

- **[Oracle GraalVM (Oracle Java SE Subscription)](https://oracle.com)**  
  Enterprise polyglot virtual machine and Ahead-of-Time (AOT) native-image compiler offering Profile-Guided Optimization (PGO), G1/ZGC low-latency garbage collection, and 24/7 Oracle support.

- **[Azul Platform Prime (Zing JVM & Optimizer Hub)](https://azul.com)**  
  High-performance commercial JVM distribution featuring the pauseless C4 (Continuously Concurrent Compacting Collector) garbage collector, Falcon LLVM-based JIT compiler, and cloud-shared JIT compilation.

- **[Red Hat build of OpenJDK](https://redhat.com)**  
  Enterprise-supported, commercially backed OpenJDK distribution integrated across Red Hat Enterprise Linux (RHEL) and OpenShift with Shenandoah low-pause GC and long-term security patches.

- **[BellSoft Liberica JDK (Enterprise Support & Native Image Kit)](https://bell-sw.com)**  
  TCK-verified commercial OpenJDK and Liberica Native Image Kit (NIK) distribution engineered for cloud-native Spring Boot microservices, Alpaquita Linux containers, and deterministic AOT builds.

- **[Deno Deploy](https://deno.com)**  
  Globally distributed edge serverless runtime powered by the open-source Deno V8 isolate engine running TypeScript and JavaScript across 35+ regions with sub-millisecond cold starts.

- **[Fermyon Cloud (WebAssembly / Spin)](https://fermyon.com)**  
  Managed serverless WebAssembly cloud platform executing Wasmtime-based microservices in under a millisecond with near-zero idle resource overhead.

- **[Fastly Compute (WebAssembly Edge Runtime)](https://fastly.com)**  
  High-speed edge compute platform built on Lucet and Wasmtime compiling Rust, JavaScript, Go, and Python into sandboxed WebAssembly modules executing at the network edge.

- **[Cloudflare Workers (V8 Isolates & Wasm)](https://cloudflare.com)**  
  Globally distributed serverless runtime executing JavaScript, TypeScript, Python, and WebAssembly inside lightweight V8 isolates with zero cold-start container overhead.

- **[Amazon Corretto (AWS Enterprise Support)](https://amazon.com)**  
  Production-ready, multi-platform OpenJDK distribution backed by AWS with long-term support, cryptographic performance optimizations, and deep Graviton ARM64 tuning.

- **[JetBrains Runtime & Fleet Cloud Tooling](https://jetbrains.com)**  
  Performance-tuned OpenJDK runtime optimized by JetBrains for low-latency UI rendering, Wayland/Metal acceleration, and fast dynamic class redefinition.

## Open-Source GitHub Projects

- **[GraalVM Community Edition (`oracle/graal`)](https://github.com)**  
  GPL-2.0 with Classpath Exception high-performance polyglot VM and Native Image AOT compiler compiling Java, Kotlin, Scala, JavaScript, Python, and Ruby into standalone native binaries with instant startup.

- **[Eclipse Temurin (`adoptium/temurin-build`)](https://github.com)**  
  GPL-2.0 with Classpath Exception vendor-neutral, TCK-certified OpenJDK binaries maintained by the Eclipse Adoptium Working Group across Linux, Windows, macOS, x64, and ARM64.

- **[Bun (`oven-sh/bun`)](https://github.com)**  
  MIT-licensed all-in-one JavaScript and TypeScript runtime, bundler, test runner, and package manager built from scratch in Zig on JavaScriptCore for ultra-fast startup and I/O throughput.

- **[Deno (`denoland/deno`)](https://github.com)**  
  MIT-licensed modern, secure-by-default JavaScript, TypeScript, and WebAssembly runtime written in Rust on V8 featuring native TypeScript execution, Node compatibility, and single-binary compilation.

- **[Wasmtime (`bytecodealliance/wasmtime`)](https://github.com)**  
  Apache-2.0 Bytecode Alliance standalone JIT/AOT WebAssembly and WASI runtime written in Rust powered by the Cranelift code generator for near-native speed and capability-based sandboxing.

- **[Wasmer (`wasmerio/wasmer`)](https://github.com)**  
  MIT-licensed ultra-fast WebAssembly runtime supporting multiple compiler backends (Cranelift, LLVM, Singlepass) and WASIX for running server-side Wasm containers across any OS or architecture.

- **[WasmEdge (`WasmEdge/WasmEdge`)](https://github.com)**  
  CNCF sandbox Apache-2.0 lightweight, high-performance WebAssembly runtime written in C++ optimized for cloud-native microservices, edge AI inference, and Docker/Kubernetes integration.

- **[wazero (`tetratelabs/wazero`)](https://github.com)**  
  Apache-2.0 zero-dependency WebAssembly runtime written in pure Go allowing Go applications to embed and execute Wasm modules without CGo overhead.

- **[Eclipse OpenJ9 (`eclipse-openj9/openj9`)](https://github.com)**  
  EPL-2.0 / Apache-2.0 high-performance enterprise JVM engineered for low memory footprint, fast startup via Shared Classes Cache (SCC), and balanced throughput in containerized cloud environments.

- **[LLVM Project (`llvm/llvm-project`)](https://github.com)**  
  Apache-2.0 with LLVM Exception foundational modular compiler and toolchain infrastructure (`Clang`, `LLD`, `MLIR`, `LLDB`) powering Rust, Swift, Julia, Zig, and modern JIT/AOT compilers.

- **[Cranelift (`bytecodealliance/wasmtime/tree/main/cranelift`)](https://github.com)**  
  Apache-2.0 with LLVM Exception fast, secure, Rust-native code generator designed for rapid JIT compilation in Wasmtime and the `rustc_codegen_cranelift` debug backend.

- **[PyPy (`pypy/pypy`)](https://github.com)**  
  MIT-licensed fast, compliant alternative implementation of Python featuring a Tracing Just-In-Time (JIT) compiler that accelerates long-running CPU-bound Python workloads by 4x–10x.

- **[Codon (`exaloop/codon`)](https://github.com)**  
  BSL-1.1 high-performance, zero-overhead Python compiler compiling Python code ahead-of-time to native machine code via LLVM without the Global Interpreter Lock (GIL).

- **[Fermyon Spin (`fermyon/spin`)](https://github.com)**  
  CNCF sandbox Apache-2.0 open-source developer tool and runtime for building and running event-driven WebAssembly microservices with sub-millisecond cold starts.

- **[Node.js (`nodejs/node`)](https://github.com)**  
  MIT-licensed cross-platform JavaScript runtime built on Google's V8 JIT engine and `libuv` event loop featuring native TypeScript type-stripping, WASI support, and single-executable applications.

- **[LuaJIT (`LuaJIT/LuaJIT`)](https://github.com)**  
  MIT-licensed legendary tracing Just-In-Time compiler for Lua renowned for nanosecond C FFI calls and powering OpenResty, Kong Gateway, and high-frequency network proxies.

- **[QuickJS (`bellard/quickjs`) & LLRT (`awslabs/llrt`)](https://github.com)**  
  MIT / Apache-2.0 ultra-lightweight embeddable JavaScript engines designed for instant microsecond startup in serverless functions, IoT devices, and plugin sandboxes.

### Additional Strong Open-Source Options

- **[Amazon Corretto OpenJDK (`corretto/corretto-21`)](https://github.com)** for AWS's open-source OpenJDK patches backporting cryptographic, garbage-collection, and ARM64 performance improvements.
- **[JetBrains Runtime (`JetBrains/JetBrainsRuntime`)](https://github.com)** for JetBrains' open-source OpenJDK fork featuring enhanced JCEF browser embedding, DCEVM hot-swap, and HiDPI font rendering.
