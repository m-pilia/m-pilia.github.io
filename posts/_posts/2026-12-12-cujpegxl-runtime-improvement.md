---
layout: post
title: Optimizing a JPEG XL encoder
subtitle: And the evolution of AI-driven runtime optimization
image: /posts/img/cujpegxl_runtime_optimization/cujpegxl.svg
image-license:
  text: "Image: Own (CC-BY-SA 4.0)"
show-avatar: false
mathjax: true
tags: [JPEG XL, image processing, GPGPU, Jetson]
---

[cujpegxl](https://github.com/m-pilia/cujpegxl) is a GPU-accelerated JPEG XL
encoder I started developing a few months ago. The project has been a first of
its kind, at the time there was no option for a high-performance JPEG XL
encoder suitable for real-time applications.

The development of cujpegxl has been AI-heavy, and so has been a lot of the
optimization work that went into it. Earlier in May I published [a
post](/posts/2026/05/03/runtime-optimization-ai.html) on AI-driven runtime
optimization (describing work performed a bit more than one year ago), where I
observed how AI still struggled with performing pure runtime optimization tasks
autonomously. The AI landscape has improved a lot in the last year, and the
work on cujpegxl has been a new and fresh real-world case study, so I decided
to report the results here to showcase how AI-driven optimization has improved
compared to my previous post.

# Background

The project started as a challenge, motivated also by some concrete needs. I
had a client wanting to improve the compression rate on single-frame images
while running in real-time, but being unable to find anything better than plain
old JPEG. I was curious to see if I could solve such a problem.

The outcome has been successful, delivering an encoder that can compress a 4K @
15 fps image stream in real time on a constrained device: on a Jetson Orin Nano
it can do that while using only about 18% of the GPU, while keeping quality and
compression rate very close to libjxl, especially so at medium and high quality
settings.

My client happily integrated the encoder, which will reduce their storage costs
by over 25%. Interestingly, and unrelated to my client, a [fork of
cujpegxl](https://github.com/HoloCrop/cujpegxl) has already appeared, with the
encoder being integrated in another commercial product.[^1]

The approach I took in the development was to build the solution bottom-up,
starting from a minimal GPU-based subset of the JPEG XL algorithm, then
progressively extending the algorithm to fill the quality/compression gap vs
libjxl, and then focusing on code and algorithm optimization to reduce the
runtime as much as possible.

The enormous speed-up compared to libjxl and other libjxl-bit-identical GPU
implementations (like [jxl-gpu](https://github.com/imazen/jxl-gpu) or
[gjxl](https://github.com/yunho-c/gjxl)) is enabled by some approximations that
trade a small amount of quality or compression rate in exchange for speed, but
a lot of improvement is also due not just to algorithm optimization but to a
large amount of careful code micro-optimization.

# Steps

In the earlier stages of the project I targeted only a desktop GPU (a GTX
1080Ti, to be specific), and the whole work was primarily a proof-of-concept to
see if the idea was feasible and how far I could push.

A first iteration of the project, published at the beginning of September and
described in the [first related blog
post](/posts/2026/09/07/gpu-jpegxl-codec.html), achieved real-time numbers on
the large desktop GPU and compression rate still half-way between JPEG and JPEG
XL.

Shortly followed a new iteration focused on closing the libjxl compression rate
gaps at medium-high quality settings, described in the [next blog post in the
series](/posts/2026/10/24/cujpegxl-entropy-improvement.html). Later I did some
parameter tuning also closing the gap at low quality settings, leading to the
current figures.

<div class="center-block"
     style="width: 80%; text-align: center; font-size: 80%;">
    <img src="/posts/img/cujpegxl_runtime_optimization/2026-11-26_ssimulacra2.png" markdown="1"/>
</div>

Having achieved compression and quality, on the 25th of October I started
focusing on runtime and resource usage optimization on Tegra. Compared to the
more generic desktop GPU platform I used initially, Tegra (like other new
Nvidia GPU generations) adds performant half-precision float math, tensor cores
and, being an integrated device, offers true zero-copy memory.[^2]

This post elaborates on this last phase, having already the complete algorithm
in place and focusing solely on cutting down runtime. The optimizations have
been almost entirely AI-driven, while at the same time I still had to put in
quite a lot of guidance in orienting the direction of search, and judgement in
weighing trade-offs.

Note that all figures, unless otherwise specified, refer to encoding 4K inputs
at 15 fps.

# Optimizations

cujpegxl aims to perform well with real-time image streams on constrained
devices. For this reason, different performance aspects are relevant. The
encoder supports pipelining multiple inputs to improve throughput, therefore
latency can be measured on a saturated pipeline (maximum throughput) or on
individual frames (minimal latency).

GPU usage is a very important metric for this project, because I want cujpegxl
to be usable in real-time computer vision pipelines, where the encoder would
contend GPU usage with other consumers (algorithms, neural networks, etc.), and
therefore the lower the GPU usage the better.

Moreover, at optimal pipeline depth, throughput on Orin is GPU-bound and
therefore attacking GPU time is also the only way to reduce throughput.

|                                | Before       | After        | Change         |
|--------------------------------|-------------:|-------------:|---------------:|
| GPU usage per frame            | 26.7 ms      | 12.0 ms      | −55%           |
| Period at optimal throughput   | 27.1 ms      | 12.6 ms      | −53%           |
| CPU per frame at optimal depth | 78.2 core-ms | 35.9 core-ms | −54%           |
| Period at minimum latency      | 43.8 ms      | 23.1 ms      | −47%           |

Since each commit was benchmarked before acceptance, we can reconstruct a quite
detailed history of the runtime. The relative reduction looks as follows (click
to enlarge):

<div class="center-block"
     style="width: 100%; text-align: center; font-size: 80%;">
    <img src="/posts/img/cujpegxl_runtime_optimization/jetson_history.svg" markdown="1"/>
</div>

In absolute terms:

<div class="center-block"
     style="width: 100%; text-align: center; font-size: 80%;">
    <img src="/posts/img/cujpegxl_runtime_optimization/jetson_history_ms.svg" markdown="1"/>
</div>

## GPU

In this optimization phase, the overall GPU usage per frame went down from 26.7
ms to 12.0 ms (about −14.7 ms, i.e. −55%).

The main categories of optimization types have been the following:
* Fewer instructions: 32-bit integer math, divisions turned into shifts or
  multiplies, simpler bookkeeping, etc.
* Memory access and shared memory: data layout, shared-memory reuse, avoiding
  bank conflicts, wide stores, texture reads, aligned loads, etc.
* Launch configuration, occupancy tuning, register caps, grid sizing, load
  balancing, barriers, etc.
* Math hardware: running DCT candidates on tensor cores, running adaptive
  quantization, Gaborish, and pre-erosion in half precision.
* Fusion: merging kernels and removing repeated passes.
* Approximations: fast transcendental functions, flushing
  [denormals](https://en.wikipedia.org/wiki/Subnormal_number).

Each category has roughly the following share of runtime reduction:

| Optimization type                               | Share | ms   |
|-------------------------------------------------|------:|-----:|
| Reducing instruction count                      |  ~35% | −5.2 |
| Memory access and shared memory                 |  ~30% | −4.2 |
| Launch configuration, occupancy, load balancing |  ~10% | −1.4 |
| Tensor cores and FP16                           |   ~9% | −1.3 |
| Kernel fusion and removing repeated passes      |   ~9% | −1.3 |
| Approximations                                  |   ~7% | −1.0 |

## CPU

CPU runtime is dominated by entropy coding, which is more efficient on the CPU
compared to the GPU. Runtime reduction falls in a few different categories of
optimizations:
* More parallelism, branch-free bit writing, more cache- and
  instruction-efficient order of writes.
* Reduced spinlock time in ordered execution.[^3] Moreover, general
  optimization of the GPU side also reduces time wasted in both blocking and
  idle waits in CPU code.
* Replacing some spinlocks with event-based blocking waits.

| Optimization type | core-ms |
|-------------------|--------:|
| Scheduling        | −9.5    |
| ANS coding        | −7      |
| Blocking waits    | −2      |
| Other             | −2      |

The figures are less crisp because many changes are side-effects of optimizing
the GPU code or improving scheduling, rather than CPU code optimizations per
se.

## Scheduling

Being a pipelined CPU-GPU algorithm, cujpegxl is sensitive to scheduling. The
downside of this is that performance can vary across the potentially infinite
combinations of system parts across CPU and GPU, and the speed of memory and
buses in the system.

On an integrated system like a Tegra SoC, however, there is quite a bit of
control on these aspects, therefore it is possible to push quite a lot more
optimization.

A substantial impact on runtime (-12% latency) has been due to removing
pipeline bottlenecks that had different parts of the code waiting for each
other.

# Conclusions

Besides being an extremely fun project to work with, cujpegxl has been a good
showcase of how good AI has become at optimizing complex and
performance-sensitive code. Especially comparing with my analysis from last
year, the difference is staggering.

I think there are still some interesting avenues to pursue for future work on
the project. A big aspect is getting optimizations tailored for more GPU
families (e.g. modern discrete GPUs like RTX 40xx and 50xx), and also ensuring
there are no obvious bottlenecks when running on larger GPUs. This is slowed
down, as usual, by needing access to hardware for each platform that should be
optimized for.

Another unexplored avenue is compilation with nvcc. So far cujpegxl has been
built entirely with clang, and it relies on some LLVM-specific features and
optimizations. In the future I would like to explore what it would take to
enable building with nvcc, and what difference it would make on performance (if
any).

Another important direction of work would be to experiment with other non-CUDA
platforms, and see how much work it would take to get the project to support
different GPU vendors (Apple Silicon, ARM, Qualcomm, AMD, Intel, etc.). The
choice of Nvidia and CUDA has been driven in a non-negligible amount by
specific clients' use cases, and by the will to absolutely maximise performance
on those, but I am sure cross-platform support could open a larger share of
applications.

# Footnotes
{:footnotes}

[^1]: The fork trades latency and GPU occupancy for throughput on larger GPUs,
    moving entropy coding to the GPU (which is less efficient overall) in order
    to offload the CPU and increase throughput when encoding many image streams
    in parallel.

    This is a very different use case than what cujpegxl is tailored for. I
    am hoping to extend the design to be more versatile, but it might be hard
    to accommodate all possible use cases.

[^2]: With caveats: if you are used to working with Apple Silicon unified
    memory, you are gonna be disappointed.

[^3]: In some places, spinlocks are cheaper than other types of barriers.
