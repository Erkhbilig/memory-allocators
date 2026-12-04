# memory-allocators

A benchmark suite comparing custom memory allocators against glibc malloc,
measuring latency, throughput, and fragmentation under controlled conditions.

## Hardware

via the lscpu command in the terminal

Model: MacBook Pro 16" (2019)
CPU: Intel Core i9-9880H @ 2.30GHz (8 cores, 16 threads)
Architecture: x86_64 (32/64-bit)
OS: Ubuntu (dual-boot)
Turbo Boost: Disabled during benchmarks
CPU Governor: performance

## Allocators

- Baseline: glibc malloc (std::malloc)
- v0: implicit free list with boundary tags (in progress)
