# Welcome to NEXUS Zero Loss Compression
### Smaller model files. Verifiable restoration. Evidence-led development.

**Developed by Rich Dunbar using AI-assisted coding and hundreds of build–measure–learn iterations.**

NEXUS Zero Loss Compression is an experimental browser-based project exploring how language-model files can be compressed, restored exactly and used through a compatible custom inference engine.

## 🚀 Start here

### [Explore the development story and research →](Development-and-Research)

Learn how the project evolved through repeated testing, screenshots, diagnostic evidence and end-user feedback. Discover why I chose HTML, how the single-file architecture supports my workflow, and how a working MVP becomes the foundation for continued improvement.

## 📊 Results at a glance

| Recorded experiment | Result |
|---|---:|
| Tested F16 GGUF file-size reduction | **27.76%** |
| Tested Q8 GGUF file-size reduction | **3.01%** |
| Original vs compressed-path perplexity | **Matched in the controlled tests** |

These results apply to the tested files and configurations. The paired inference checks used 128 WikiText-2 prediction targets on a CPU/Vulkan backend. They do not establish general performance, GPU speed or peak-memory savings.

## 🔁 How this project develops

```mermaid
flowchart LR
    A[Build] --> B[Measure]
    B --> C[Learn]
    C --> A
    D[User feedback] --> C
    E[Screenshots and diagnostics] --> B
```

A working minimum viable product makes the idea testable. Continued feedback and measurement help improve its reliability, usability and capability.

## 🧭 What you will find

- The motivation behind NEXUS Zero Loss Compression
- AI-assisted development and the build–measure–learn process
- HTML and monolithic application design decisions
- Recorded compression and numerical-parity results
- Academic references and the GGUF format specification
- Current limitations and future research directions

## 💬 Contribute useful feedback

When reporting an issue, include the application version, browser, model identity, reproduction steps and relevant screenshots or diagnostics. Remove private information before sharing.

**Build something testable. Measure what it does. Learn from the evidence. Repeat.**

*Rich Dunbar · NEXUS Emerging Technology*