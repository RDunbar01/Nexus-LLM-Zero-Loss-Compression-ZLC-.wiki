# Welcome to the Nexus-LLM-Zero-Loss-Compression-ZLC- wiki!
### Smaller model files. Verifiable restoration. Evidence-led development.

**Created by Rich Dunbar through AI-assisted coding and hundreds of build–measure–learn iterations.**

NEXUS Zero Loss Compression explores how language-model files can be compressed, restored exactly and used through a compatible custom inference engine.

## 🌐 Available languages

The project documentation is available in:

- **English**
- **日本語 — Japanese**
- **한국어 — Korean**
- **Français — French**

Select your preferred language from the wiki’s page list. Each version includes the development story, technical approach, recorded results, limitations and academic references.

日本語版では、開発の背景、技術的なアプローチ、記録された結果、制約、参考文献をご覧いただけます。

한국어 페이지에서는 개발 배경, 기술적 접근 방식, 기록된 결과, 한계와 참고 문헌을 확인할 수 있습니다.

La version française présente le développement du projet, l’approche technique, les résultats enregistrés, les limites et les références scientifiques.

## 💡 The idea

Can a language model occupy less storage while preserving its original data, and can a compatible inference engine use that compressed representation?

NEXUS ZLC investigates two connected capabilities:

1. **Exact restoration:** compress a model and reconstruct its original bytes.
2. **Compressed-model inference:** resolve the required model data during execution through a compatible custom runtime.

## 🔁 Built through hundreds of iterations

This project developed through repeated implementation, testing, screenshots, diagnostic data and end-user feedback.

AI-assisted coding supports the development process. Measurements and reproducible tests determine whether a change works.

```mermaid
flowchart LR
    A["Build"] --> B["Measure"]
    B --> C["Learn"]
    C --> D["Refine"]
    D --> A
    E["Screenshots and diagnostics"] --> B
    F["End-user feedback"] --> C

    style A fill:#123456,stroke:#38bdf8,color:#ffffff
    style B fill:#164e63,stroke:#22d3ee,color:#ffffff
    style C fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style D fill:#14532d,stroke:#4ade80,color:#ffffff
```

A working minimum viable product makes the idea testable. Continued feedback and measurement guide improvements in reliability, usability and capability.

## 📊 Recorded results at a glance

| Tested input | Original bytes | Compressed bytes | File-size reduction |
|---|---:|---:|---:|
| F16 GGUF | 270,885,952 | 195,676,989 | **27.76%** |
| Q8 GGUF | 144,811,360 | 140,446,944 | **3.01%** |

Original and compressed execution paths produced matching perplexity values in the recorded controlled tests.

**Test scope:** 128 WikiText-2 prediction targets, context setting 128, and SwiftShader CPU/Vulkan execution.

These results apply to the tested files and configurations. They do not establish full-corpus quality, Radeon throughput, universal compression ratios or peak-memory savings.

## 🌐 Why HTML and a single-file structure?

I chose a browser-based application to bring model loading, controls, diagnostics and results into one customizable interface.

The monolithic HTML structure keeps the interface and processing logic together, supporting rapid AI-assisted editing, version comparison and distribution. Clear internal boundaries and regression tests remain important as the application grows.

## 📚 What the wiki covers

- Project motivation and development history
- AI-assisted coding and build–measure–learn iteration
- The importance of an MVP and end-user feedback
- HTML and monolithic design choices
- Lossless restoration and controlled inference parity
- Recorded compression and perplexity results
- Current limitations and future research
- Related academic work and the GGUF format

## 🔬 Research foundations

The detailed pages discuss GPTQ, AWQ, QuIP#, DFloat11 and ZipNN, distinguishing quantization from lossless compression and storage savings from runtime-memory savings.

Credit for existing methods and research remains with their authors. NEXUS contributes its own implementation and integration experiments; it does not claim to have originated the field of lossless model compression.

## 💬 Help improve the next iteration

Useful feedback includes the application version, browser, model identity, reproduction steps, expected behavior and relevant screenshots or diagnostics.

Remove private prompts, personal information and secrets before sharing diagnostic material.

---

**Build something testable. Measure what it actually does. Learn from the evidence. Repeat.**

*Rich Dunbar · NEXUS Emerging Technology*