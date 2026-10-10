# NEXUS Zero Loss Compression
### AI-assisted engineering. Hundreds of iterations. Measured progress.

> **Created by Rich Dunbar through AI-assisted coding and hundreds of build–measure–learn cycles.**  
> This project grew through repeated implementation, screenshots, diagnostic evidence, testing and end-user feedback. A working minimum viable product was a milestone in that process. Continuous refinement continues beyond it.

**Focus:** lossless model compression · custom browser inference · GGUF experiments  
**Status:** experimental research implementation

---

## 🧭 The idea behind NEXUS ZLC

I wanted to explore a practical question:

**Can I reduce the space occupied by a language model while preserving its original data, then use that compressed representation through my own inference engine?**

The idea began with an ultra-small office assistant embedded in a custom HTML dashboard. I wanted the assistant and dashboard to remain practical to distribute and open. Exploring repeated patterns in model data led me to experiment with representing repeated byte sequences using compact references and a dictionary that explains how to reconstruct them.

I then extended that work toward GGUF model files and my custom web-based inference engine.

The resulting NEXUS Zero Loss Compression project investigates two connected capabilities:

1. **Exact reconstruction:** compress a model and restore its original bytes.
2. **Compressed-model inference:** keep a compressed representation and resolve the required data during inference through a compatible execution path.

The central question is measurable: **what becomes smaller, what remains identical, and what does execution cost?**

---

## 🔁 Build → Measure → Learn is the development method

### AI-assisted coding still requires engineering

I used AI to assist with writing, reviewing, debugging and revising the code. I supplied the objectives, design decisions, observed failures, screenshots, diagnostic information and feedback that guided each iteration.

A generated implementation is the beginning of a testable idea. It still needs to be exercised against real files, checked for correctness and revised when the evidence shows a problem.

For this project, that process involved **hundreds of iterations**.

Some iterations improved the interface. Others exposed a broken import, an incorrect assumption, a memory problem or a mismatch between the expected and observed output. Each finding helped shape the next revision.

```mermaid
flowchart LR
    A["BUILD<br/>Implement a focused change"] --> B["MEASURE<br/>Run tests and capture evidence"]
    B --> C["LEARN<br/>Explain the result"]
    C --> D["REFINE<br/>Choose the next change"]
    D --> A
    B --> E["Screenshots<br/>Logs and diagnostics<br/>Hashes and evaluation"]
    E --> C
    U["End-user feedback"] --> C

    style A fill:#123456,stroke:#38bdf8,color:#ffffff
    style B fill:#164e63,stroke:#22d3ee,color:#ffffff
    style C fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style D fill:#14532d,stroke:#4ade80,color:#ffffff
    style E fill:#1e293b,stroke:#94a3b8,color:#ffffff
    style U fill:#4a235a,stroke:#d8b4fe,color:#ffffff
```

### The cycle is not instant

A single prompt cannot establish that a compression system is correct, usable or reliable.

My workflow repeatedly returns to the same questions:

- What was this change intended to improve?
- Can I reproduce the failure or result?
- What do the screenshot and diagnostic output actually show?
- Did the change preserve previously working behavior?
- Can an end user understand the controls and complete the task?
- What should the next iteration test?

**Screenshots and diagnostic data are part of the learning process.** Screenshots reveal layout problems, unreadable status information and confusing workflows. Logs and numerical checks help identify what the program actually did.

For compression, those observations need additional evidence: byte counts, restoration checks, hashes and controlled inference comparisons.

### An evidence-driven iteration

| Step | What I do | What it contributes |
|---|---|---|
| Define | Identify one problem or testable improvement | A clear objective |
| Build | Implement or revise the relevant code with AI assistance | A candidate solution |
| Exercise | Run the affected workflow with a known input | Reproducible behavior |
| Capture | Collect screenshots, errors, logs and diagnostic data | Evidence of the outcome |
| Compare | Check against the previous version and expected result | A basis for accepting or rejecting the change |
| Learn | Identify the cause, limitation or new requirement | Direction for the next cycle |
| Refine | Apply the next change and repeat regression checks | Incremental improvement |

A screenshot alone cannot establish numerical correctness. A successful hash check cannot establish that the interface is usable. Different evidence answers different questions.

---

## 🚀 Why the MVP matters

A **minimum viable product** creates the first usable version of the core idea. It makes the concept concrete enough to test, demonstrate and improve.

For NEXUS ZLC, a meaningful MVP needs a complete core workflow:

- Load a supported model.
- Compress it.
- Report the original and compressed sizes accurately.
- Restore the model.
- Verify restoration.
- Make errors and progress understandable.

Compressed-inference experiments add another acceptance gate: compare the original and compressed execution paths under controlled conditions.

The MVP gives users something real to try. Their experience reveals issues that are difficult to discover from code inspection alone: unclear buttons, misleading progress, confusing file selection, missing recovery options and workflows that technically succeed but are difficult to use.

### The MVP begins the next learning loop

```mermaid
flowchart TD
    A["Working core workflow"] --> B["MVP"]
    B --> C["Real use and end-user feedback"]
    C --> D["Prioritize reliability and usability"]
    D --> E["Build and test the next revision"]
    E --> F["Regression checks and evidence review"]
    F --> G["Improved release"]
    G --> C

    style B fill:#075985,stroke:#38bdf8,color:#ffffff
    style C fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style F fill:#14532d,stroke:#4ade80,color:#ffffff
    style G fill:#164e63,stroke:#22d3ee,color:#ffffff
```

**Continuous learning means continuing to test assumptions after the first working version.**

Features, interface changes and optimizations should earn their place through evidence and user needs. A working MVP is valuable precisely because it makes that feedback loop possible.

---

## 🌐 Why I chose HTML

I chose a browser-based application because I wanted a direct, customizable interface that could bring model loading, controls, diagnostics and results together in one place.

In this context, “HTML application” includes several layers:

| Layer | Role |
|---|---|
| HTML | Page structure, controls and accessible content |
| CSS | Layout, visual hierarchy and interface styling |
| JavaScript | Application behavior, file handling and model-processing logic |
| WebGPU, where supported | GPU compute through a compatible browser and implementation |

HTML gives me a flexible foundation for building a custom GUI. I can revise the interface and its behavior together, then inspect the result in a browser without rebuilding a traditional desktop executable for every interface change.

For my workflow, that reduces friction between an idea, a testable implementation and the next revision.

### Practical advantages

- **Fast interface iteration:** change controls, explanations and diagnostics alongside the processing logic.
- **Browser-based distribution:** deliver an application that users can open in a compatible environment.
- **Visible diagnostics:** expose progress, errors and measurements directly in the interface.
- **Custom presentation:** build an interface around the task rather than a fixed desktop UI toolkit.
- **Local-file workflows:** design processing around user-selected files and local computation.

Browser applications still have constraints. GPU support, memory limits, security restrictions and file APIs vary by environment. Offline operation requires the necessary dependencies and assets to be available locally.

**HTML is a deliberate fit for my development workflow.** Native applications remain useful for other deployment and hardware requirements.

---

## 🧩 Why a monolithic file structure?

NEXUS ZLC uses a single-file application approach to keep the interface, styling and core application logic close together.

For AI-assisted editing, this can make it easier to present the relevant implementation as a complete unit. A change to a button, its event handler and the diagnostic output it triggers can be reviewed in the same file.

### What this supports

- A single distributable application artifact.
- Fewer application-file coordination problems during rapid revisions.
- Easier comparison and rollback of complete versions.
- Shared context between interface behavior and processing logic.
- A straightforward artifact for users to test and report against.

A single file can still contain clearly separated logical components.

```mermaid
flowchart TB
    A["Single HTML application"] --> B["Interface and styling"]
    A --> C["File parsing and validation"]
    A --> D["Compression and reconstruction"]
    A --> E["Inference integration"]
    A --> F["Diagnostics and verification"]

    style A fill:#0f172a,stroke:#38bdf8,color:#ffffff
    style D fill:#164e63,stroke:#22d3ee,color:#ffffff
    style F fill:#14532d,stroke:#4ade80,color:#ffffff
```

### The trade-off

As the file grows, navigation, dependency management and regression testing become more demanding. A single file also does not eliminate an AI tool's context limits.

My preference for this structure is practical and project-specific. Its usefulness depends on maintaining clear boundaries, versioned backups and repeatable tests.

---

## ⚙️ What “zero loss” means here

### 1. Exact file restoration

A lossless codec must restore the original file exactly.

For a GGUF round trip, compare the original and restored byte streams and record their cryptographic hashes. Matching file size alone is insufficient.

### 2. Controlled inference parity

An inference comparison asks a different question: does the compressed execution path produce the same numerical results as the original path under the tested conditions?

That requires matching the model, tokenizer, input tokens, context, backend and scoring settings.

### 3. Memory and performance

A smaller file does not automatically establish lower peak RAM, lower VRAM use or faster inference. Those require separate measurements.

The compressed execution path must resolve encoded data into the numerical operands needed by the computation. NEXUS explores doing that as needed rather than requiring the entire model to be expanded into a second full-size weight representation.

The exact temporary buffers and runtime costs still need to be measured.

---

## 📊 Recorded proof-of-concept results

The following figures come from the project's previously recorded paired compression experiments.

| GGUF input | Original bytes | Compressed bytes | File-size reduction |
|---|---:|---:|---:|
| F16 | 270,885,952 | 195,676,989 | **27.76%** |
| Q8 | 144,811,360 | 140,446,944 | **3.01%** |

**Reduction = 100 × (1 − compressed bytes ÷ original bytes).**

The two inputs produced different savings. These measurements are specific to the tested files and codec configuration.

### Controlled perplexity comparison

| Input | Original-path perplexity | Compressed-path perplexity |
|---|---:|---:|
| F16 | 22.035450548743963 | 22.035450548743963 |
| Q8 | 22.32640069870509 | 22.32640069870509 |

**Recorded test scope**

- 128 WikiText-2 prediction targets.
- Context setting of 128.
- SwiftShader CPU/Vulkan execution.
- 6,291,456 compared logits per paired model test, with exact agreement in the recorded results.

These are bounded numerical-parity results. They do not establish full-corpus quality, production reliability, Radeon throughput, peak VRAM savings or a universal compression ratio.

Saved round-trip records also report exact restoration. That restoration evidence is separate from the paired inference run.

### Keep the evidence categories distinct

| Claim | Evidence required |
|---|---|
| Smaller stored model | Original and compressed byte counts |
| Exact restoration | Byte comparison and original/restored hashes |
| Same tested numerical output | Matched-input tensor or logit comparison |
| Same evaluated language-model score | Identical evaluation data and scoring protocol |
| Reduced runtime memory | Measured peak RAM and VRAM |
| Faster execution | Controlled loading and inference benchmarks |

---

## 📚 Related academic research

These papers provide context for quantization and lossless model compression. They are **not all GGUF-specific**, and their results do not independently validate NEXUS ZLC.

### 1. GPTQ
**Frantar et al. · ICLR 2023**  
[GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers](https://arxiv.org/abs/2210.17323)

GPTQ studies low-bit, weight-only quantization using approximate second-order information. It provides an important comparison for reducing model size while accepting quantization error.

**Connection to NEXUS:** helps distinguish low-bit approximation from exact restoration of an existing model file.

### 2. AWQ
**Lin et al. · MLSys 2024**  
[AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration](https://arxiv.org/abs/2306.00978)

AWQ uses activation statistics to guide weight scaling and reduce low-bit quantization error.

**Connection to NEXUS:** provides context for the size, accuracy and execution trade-offs involved in quantized model deployment.

### 3. QuIP#
**Tseng et al. · ICML 2024**  
[QuIP#: Even Better LLM Quantization with Hadamard Incoherence and Lattice Codebooks](https://arxiv.org/abs/2402.04396)

QuIP# combines randomized Hadamard transforms, lattice codebooks and fine-tuning for low-bit model quantization.

**Connection to NEXUS:** demonstrates that codebook-based representations can serve different objectives. A codebook does not, by itself, establish losslessness.

### 4. DFloat11
**Zhang et al. · NeurIPS 2025**  
[70% Size, 100% Accuracy: Lossless LLM Compression for Efficient GPU Inference via Dynamic-Length Float](https://arxiv.org/abs/2504.11651)

DFloat11 investigates lossless compression of BF16 representations with custom GPU decompression support during inference.

**Connection to NEXUS:** directly relevant prior work on lossless runtime compression and the engineering needed to use compressed weights efficiently. Its BF16 results should not be assumed to apply unchanged to quantized GGUF inputs.

### 5. ZipNN
**Hershcovitch et al. · preprint, 2024; revised 2025**  
[ZipNN: Lossless Compression for AI Models](https://arxiv.org/abs/2411.05239)

ZipNN investigates neural-network-aware lossless compression for model storage and transfer, with exact restoration after decompression.

**Connection to NEXUS:** relevant prior work for reducing distribution size while preserving model data. Storage savings and inference-memory savings remain separate measurements.

### GGUF format reference

[Official GGUF specification](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)

GGUF is a container format with metadata, tensor descriptions and tensor data. It can contain floating-point or quantized tensors.

**GGUF is not itself a single quantization method.** Losslessly compressing a Q8 GGUF preserves that Q8 file; it does not recover the original floating-point weights that existed before quantization.

---

## 🔬 Contribution and continuing research

To my knowledge, the particular NEXUS implementation and its integration with my browser-based inference workflow represent my own contribution. This is a statement about the work I developed, rather than a claim that lossless model compression originated with this project.

The research above is important context. Meaningful progress requires understanding existing methods, documenting differences and testing claims carefully.

Areas for continued investigation include:

- Wider evaluation across models and tensor representations.
- Larger held-out inference-parity tests.
- Peak RAM and VRAM measurements.
- Loading-time and token-throughput comparisons.
- Corrupt-input handling and recovery behavior.
- Shared-pattern dictionaries across multiple models, including dictionary-storage overhead.
- Clearer controls, progress reporting and user-guided workflow improvements.

---

## 💬 Help improve the next iteration

Useful feedback includes:

1. Application version and browser.
2. Model identity and file size.
3. Steps needed to reproduce the issue.
4. Expected and observed behavior.
5. A screenshot and relevant diagnostic output.
6. Whether the same workflow worked in an earlier version.

Remove private prompts, personal information and secrets before sharing diagnostic material.

**Every reproducible report gives the next build–measure–learn cycle a stronger starting point.**

---

### The development principle

**Build something testable. Measure what it actually does. Learn from the evidence. Repeat.**

Hundreds of iterations create the path to a working MVP. End-user feedback and continued measurement shape the work that follows.

*Rich Dunbar · NEXUS Emerging Technology*