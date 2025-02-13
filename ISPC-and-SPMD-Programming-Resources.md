# ISPC and SPMD Programming Resources

## Papers
 * Original ISPC paper: [ispc: A SPMD Compiler for High-Performance CPU Programming](https://ieeexplore.ieee.org/document/6339601)

## Videos
 * [Advanced Single Instruction Multiple Data (SIMD) Programming with Intel® Implicit SPMD Program Compiler](https://www.intel.com/content/www/us/en/developer/videos/advanced-single-instruction-multiple-data-simd-programming-with-intel-implicit-spmd-program.html)
 * [Intel® ISPC in Unreal Engine 4: A Peek Behind the Curtain](https://devmesh.intel.com/projects/intel-ispc-in-unreal-engine-4-a-peek-behind-the-curtain)
 * [CppCon 2016: Nicolas Guillemot “SPMD Programming Using C++ and ISPC"](https://www.youtube.com/watch?v=UgaQCg-0ZoU).
 * [GDC Vault - Simple SIMD Using ISPC (Intel(r) SPMD Program Compiler) (Presented by Intel)](https://www.gdcvault.com/play/1026201/).

## Tutorials, Blog Posts, Notes
 * [Using Intel’s SPMD Compiler (ispc) with MATLAB on Linux](http://www.walkingrandomly.com/?p=3988).
 * Stanford CS149 Parallel Computing course is teaching ISPC: https://gfxcourses.stanford.edu/cs149/fall24
 * [Advanced Single Instruction Multiple Data (SIMD) Programming with Intel® Implicit SPMD Program Compiler](https://www.slideshare.net/slideshow/advanced-single-instruction-multiple-data-simd-programming-with-intel-implicit-spmd-program-compiler-siggraph-2019-technical-sessions/164884365#5)

## SIMD resources
 * [An evaluation of current SIMD
programming models for C++](https://api-depositonce.tu-berlin.de/server/api/core/bitstreams/7489a854-6557-496e-8b3e-30b47e67b0bf/content)
 * [Evaluation of C++ libraries](https://www.mnm-team.org/pub/Fopras/rock23/PDF-Version/rock23.pdf)
 * [awesome-simd](https://github.com/awesome-simd/awesome-simd)

## Examples
We observe that ISPC is referenced in the following open source projects on Github. If you would like to add your project or link to it directly, feel free to raise an issue.
 * [DreamWorks MoonRay Production Renderer](https://github.com/dreamworksanimation/moonray)
 * [Intel® OSPRay](https://github.com/RenderKit/ospray)
 * [Intel® Open Volume Kernel Library](https://github.com/RenderKit/openvkl)
 * [Intel® Open Image Denoise](https://github.com/RenderKit/oidn)
 * [Blue Brain BioExplorer](https://github.com/BlueBrain/BioExplorer)
 * [Rust library for build scripts to compile ISPC code into a Rust library](https://github.com/Twinklebear/ispc-rs)

## Recent Research Highlights

 * SIMD Programming Integration with Parsimony
   Kandiah et al. (2023) utilized ISPC compiler version 1.18.0 in their project, Parsimony, which integrates SIMD/vector programming into standard 
   compiler flows. Their benchmarks demonstrated ISPC’s capability to handle a variety of computational kernels such as dense matrix multiplications and 
   vectorized reductions. Parsimony’s reliance on ISPC allowed for high portability and performance consistency across multiple hardware platforms, 
   highlighting its flexibility. The full implementation, including benchmarks, can be explored in the paper’s supplementary materials 
   ([DOI:10.1145/3579990.3580019](https://app.scholarai.io/paper?paper_id=DOI:10.1145/3579990.3580019&original_url=https%3A%2F%2Fdl.acm.org%2Fdoi%2Fabs%2F10.1145%2F3579990.3580019)).

 * Extending Futhark's Backend with ISPC
   Malling and Normann (2022) incorporated ISPC as the target language for extending Futhark’s multicore C backend. They demonstrated ISPC’s ease of 
   integration into existing compiler toolchains, achieving impressive results in parallel workloads such as multi-dimensional array computations and 
   numerical linear algebra routines. The project details and related examples, including sample source code and benchmarks, are available on the 
   authors' GitHub repository ([PDF](https://www.futhark-lang.org/student-projects/ispc-bsc-thesis.pdf)).

 * Kernel Slicer for High-Level GPU Programming
   Frolov and Sanzharov (2022) introduced a kernel slicer framework designed to translate high-level GPU code into efficient ISPC-based SIMD 
   implementations. This research focused on generating human-readable ISPC code for common GPU operations such as stencil computations and memory 
   coalescing. The kernel slicer tool’s potential in making ISPC accessible for GPU developers was highlighted, along with practical examples available 
   in the project documentation ([IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/10076850/)).

 * Neuroscience Simulations with ISPC
   Criado et al. (2023) leveraged ISPC to enhance performance in neuroscience simulations, focusing on neuron modeling and synaptic computations. ISPC’s 
   ability to optimize SIMD parallelism played a key role in significantly reducing computation time while maintaining high accuracy in simulation 
   results. The authors shared their implementation on GitHub, offering a complete pipeline for reproducing their findings ([PDF] 
  (https://upcommons.upc.edu/bitstream/handle/2117/339488/PID6558293.pdf?sequence=1)).

 * Efficient Execution of Graph Algorithms
   Zheng and Pai (2021) presented a framework utilizing ISPC for efficient execution of graph algorithms on CPUs with SIMD extensions ([PDF] 
  (https://www.cs.rochester.edu/~sree/papers/zheng-cgo21.pdf)). Key highlights include:
   1.    SIMD-Optimized Graph Algorithms: ISPC was integral in developing SIMD graph algorithms, effectively leveraging CPU vector instructions for performance gains.
   2.    Performance Improvements: The framework demonstrated substantial speedups in graph traversal and computation tasks compared to scalar implementations.
   3.    GPU-Inspired Programming: By adopting GPU programming paradigms for CPUs, ISPC allowed seamless development of graph algorithms optimized for SIMD.

 * Insights from Cross-Platform Programming Technologies
   In "Cross RT," ISPC is highlighted for its ability to efficiently utilize CPU vector instructions, directly accessing host memory pointers. This 
   capability makes ISPC a valuable alternative when data transfer to GPUs is impractical. ([PDF](https://arxiv.org/pdf/2409.12617)). 

 * Applications in Online Inference Optimization
   The "NEO" paper emphasizes ISPC’s portability and memory optimization features, particularly its support for diverse vectorized instruction sets 
   (e.g., AVX2, AVX512, ARM Neon). ISPC's efficient SIMD memory operations are leveraged to reduce memory overhead and improve throughput in CPU-based 
   inference workloads, such as large language models ([PDF](https://arxiv.org/pdf/2411.01142)).

## Comparisons with Other SIMD Compilers and Libraries

Several studies have compared ISPC to other SIMD compilers and languages. Notably, Hofmann et al. compared the performance of ISPC with that of compiler-generated SIMD code using OpenMP and GCC autovectorization. They found that ISPC often outperformed autovectorized code in terms of execution efficiency and portability for medical imaging applications ([DOI:10.1145/2568058.2568068](https://app.scholarai.io/paper?paper_id=DOI:10.1145/2568058.2568068&original_url=https%3A%2F%2Fdl.acm.org%2Fdoi%2Fabs%2F10.1145%2F2568058.2568068)).

Similarly, Pohl et al. evaluated ISPC alongside C++ intrinsics and SIMD programming models such as Intel’s ICC. Their findings emphasized ISPC’s user-friendliness and competitive performance, particularly for applications involving complex data-parallel workloads ([DOI:10.1145/2870650.2870653](https://app.scholarai.io/paper?paper_id=DOI:10.1145/2870650.2870653&original_url=https%3A%2F%2Fdl.acm.org%2Fdoi%2Fabs%2F10.1145%2F2870650.2870653)).

In Kandiah et al.’s study on Parsimony, ISPC was also benchmarked against the Simd Library, demonstrating superior performance in certain vectorized operations due to its tailored approach to SIMD execution ([DOI:10.1145/3579990.3580019](https://app.scholarai.io/paper?paper_id=DOI:10.1145/3579990.3580019&original_url=https%3A%2F%2Fdl.acm.org%2Fdoi%2Fabs%2F10.1145%2F3579990.3580019)).

### ISPC vs [Google Highway](https://github.com/google/highway)
**Google Highway: Portable Vector Intrinsics**
* C++ library
* Low-level Control: The code resembles low-level SIMD programming. You explicitly handle loading/storing data, constructing masks, and managing control flow.
* Masking and Predication: Highway requires you to manually create masks and propagate them through operations. This allows for fine-grained control but adds complexity.

Example:

```
template <class D>
HWY_ATTR void ConditionalAdd(D d, const float* a, const float* b, const float* c, float* result, size_t count) {
  for (size_t i = 0; i < count; i += Lanes(d)) {
    const auto va = hn::Load(d, a + i);
    const auto vb = hn::Load(d, b + i);
    const auto vc = hn::Load(d, c + i);
    
    // Create a mask where a > b
    const auto mask = hn::Gt(va, vb);
    
    // If a > b, add c; otherwise, keep a
    const auto conditional_sum = hn::IfThenElse(mask, hn::Add(va, vc), va);
    
    hn::Store(conditional_sum, d, result + i);
  }
}  
```

**ISPC: High-Level SIMD Programming**
* C-based programming language with SIMD extension and some C++ features like function templates.
* Higher-Level Abstraction: ISPC integrates vectorization into the language itself. Developers work with uniform (scalar) and varying (vectorized) types without needing explicit intrinsics.
* Varying Control Flow: Control flow in ISPC, such as if, automatically handles masks under the hood. You don’t need to manage masks explicitly.
* Simplified SIMD Programming: ISPC abstracts many low-level SIMD details, allowing developers to focus on the logic rather than architecture-specific nuances.
* Task Parallelism: ISPC also supports task-level parallelism for multi-threaded execution.

Example:

```
export void ConditionalAdd(const float* a, const float* b, const float* c, float* result, int count) {
    foreach (i = 0 ... count) {
        if (a[i] > b[i]) {
            result[i] = a[i] + c[i];  // If a > b, add c to a
        } else {
            result[i] = a[i];        // Otherwise, keep a
        }
    }
}
```

### ISPC vs [SimSIMD](https://github.com/ashvardanian/SimSIMD)
SimSIMD is more similar to Google Highway then to ISPC.
SimSIMD simplifies low-level SIMD programming but still exposes vectorization constructs explicitly.
Offers a straightforward wrapper around SIMD intrinsics with utilities like loading, storing, blending, and applying masks. It's easier to use than raw intrinsics but still requires manual handling of control flow and masks. The API is minimal and primarily focuses on the most common SIMD operations.

Example:
```
#include "simd.hpp"
using namespace simsimd;

void ConditionalAdd(const float* a, const float* b, const float* c, float* result, size_t count) {
    for (size_t i = 0; i < count; i += simd<float>::size) {
        simd<float> va = load<simd<float>>(a + i);
        simd<float> vb = load<simd<float>>(b + i);
        simd<float> vc = load<simd<float>>(c + i);

        // Create mask where a > b
        auto mask = va > vb;

        // Conditional addition using mask
        store(mask.blend(va + vc, va), result + i);
    }
}
```

Another SIMD library to compare:
[SIMDe](https://github.com/simd-everywhere/simde)