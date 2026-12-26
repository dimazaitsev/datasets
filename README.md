# Datasets of Dmitry Zaitsev

I. `ConcMulBenchmarkGreedySem_h_files.tar.xz` - Concurrent Multiplications Benchmark for kPVZ machine that runs on greedy System V semaphores with wait-for-all semantics

- File type: C file header .h
- Number of files: 65
- Parameters: `M` - matrix size; `bits` - number of bits of source data
- Parameter range: `M` from 8 to 32, step 2; `bits` from 3 to 7, step 1 
- Code: PVZ machine with initial benchmarls https://github.com/dimazaitsev/SNCtools/tree/main/bm5000x
- Code: Greedy semaphores Linux kernel pathch https://github.com/dimazaitsev/SNCtools/tree/main/GreedySVSinLinuxKernel
- References:
Zaitsev, Dmitry and Naluba, Richard, PVZ Machine as a Formal System Based on Unix-Linux fork() and semop() System Calls (July 08, 2026). Available at SSRN:  http://dx.doi.org/10.2139/ssrn.7606379
