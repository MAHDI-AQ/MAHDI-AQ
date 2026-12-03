# Mahdi Almiskin

AI systems operator and developer in the Eastern Province, Saudi Arabia.
I build and operate bare-metal multi-GPU Linux servers for local open-weight LLM serving, write automated verification harnesses, and ship private on-prem Arabic software.

## Featured Work

### [Strata-AGX](https://github.com/MAHDI-AQ/Strata-AGX)
Public opt-in fork of `Niko1221/Strata`, developed and benchmarked on a private Linux lab (`4x RTX 4090` server and `2x RTX 3090` test workstation) running an OpenAI-compatible serving stack (`strata --serve` behind a GPUStack gateway).
- Sub-second warm response times under 8-way concurrent bursts and `76%` lower idle boot host RAM (`52.57 GiB -> 12.53 GiB`) via lazy KV staging.
- `4.5x` to `6.4x` faster long-context cold hydration and ~`4x` faster 4-GPU parallel session parking compared against upstream `Niko1221/Strata` in matched lab tests.
- Pruned `49K` Q4_0 speculative draft head covering English and Arabic vocabulary while preserving the main model's output distribution.
- Automated verification gates: byte-identical default output (`KL = 0`), coding and tool-calling regression suites, 8-slot multi-session isolation with zero cross-session leaks, and CUDA sanitizer checks.
- Benchmarks, sanitized launch configs, and technical notes live in [MAHDI-AQ/Strata-AGX](https://github.com/MAHDI-AQ/Strata-AGX).

## Other Systems & Software

- **Marsam** (`TypeScript`, `Node.js`, `SQLite`, `Docker`, `ComfyUI/SDXL`): Internal local AI image-generation and asset-review pipeline with shared web UI and API automation routes, reusable workflows, and run-history tracking.
- **Hudoor & Arabic Library Archive** (`Python`, `Next.js`, `TypeScript`, `SQLite`, `Docker`): Private on-prem Arabic operational tools combining local Arabic OCR with mandatory row-by-row human review, crash-safe local Arabic voice dictation, and printable A4/Excel exports.
- **Continuous Sign Language Recognition Stack** (`Python`, `PyTorch`, `ONNX Runtime`, `OpenCV`): Focused AI/ML backend contribution covering Pose86 capture/manifest validation, reproducible CTC training with checkpoint resume, accuracy evaluation, and ONNX parity packaging.
- **The Cleaner's Contract** (`Unity`, `C#`): SGC-2 incubator Steam MVP featuring procedural multi-state simulation systems, state machines, economy/progression loops, and multi-controller input support.

## Stack

- **AI Serving & Infra:** Linux, C++ / CUDA (Multi-GPU NVIDIA), OpenAI-compatible Local APIs, PyTorch, ONNX, Docker, GitHub Actions
- **Application & Data:** Python, TypeScript, Node.js, Next.js, SQLite, PostgreSQL, C# (Unity)
- **Local Modalities:** Speculative Decoding, Local Arabic OCR, Local Arabic Speech-to-Text

## Links

- Website & Lab Notes: [mahdialmiskin.sa](https://mahdialmiskin.sa)
- LinkedIn: [linkedin.com/in/mahdialmiskin](https://www.linkedin.com/in/mahdialmiskin/)
- Email: [mahdialmisken@gmail.com](mailto:mahdialmisken@gmail.com)
