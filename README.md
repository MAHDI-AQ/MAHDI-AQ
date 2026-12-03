# Mahdi Almiskin

AI systems operator and developer in the Eastern Province, Saudi Arabia.
I run bare-metal multi-GPU Linux servers for open-weight LLM serving, build automated verification harnesses, and ship private on-prem Arabic software.

## Featured Work

### [Strata-AGX](https://github.com/MAHDI-AQ/Strata-AGX)
Public opt-in fork of `Niko1221/Strata`, developed and benchmarked on a private Linux lab (`4x RTX 4090` server and `2x RTX 3090` test workstation) behind an OpenAI-compatible API gateway.
- Sub-second warm response times under multi-user bursts and over `75%` lower host RAM overhead via lazy KV staging.
- Over `4x` faster long-context loading and accelerated English + Arabic decode via draft-head speculative decoding tested for zero quality drift.
- Automated release gates: byte-identical default output, coding and tool-calling suites, 8-slot tenant isolation with zero leaks, and clean GPU stability logs.
- Live benchmarks, configs, and technical notes live in [MAHDI-AQ/Strata-AGX](https://github.com/MAHDI-AQ/Strata-AGX).

## Other Systems & Software

- **Continuous Sign Language Recognition Stack** (`Python`, `PyTorch`, `ONNX Runtime`, `OpenCV`): Pose data capture and manifest pipeline, reproducible CTC training with checkpoint resume, accuracy evaluation, and ONNX parity packaging.
- **Marsam** (`TypeScript`, `Node.js`, `SQLite`, `Docker`, `ComfyUI/SDXL`): Internal local AI asset generation and review pipeline with shared web/agent backend routes, reusable workflows, and run-history tracking.
- **Hudoor & Arabic Library Archive** (`Python`, `Next.js`, `TypeScript`, `SQLite`, `Docker`): Private on-prem Arabic applications combining local Arabic OCR, crash-safe local Arabic voice dictation, human-review queues, and printable A4/Excel exports.
- **The Cleaner's Contract** (`Unity`, `C#`): Steam MVP build with procedural multi-state cleaning simulation, run modifiers, and controller support delivered under the SGC-2 incubator program.

## Stack

- **AI Serving & Infra:** Linux, Multi-GPU NVIDIA / CUDA, OpenAI-compatible Local APIs, PyTorch, ONNX, Docker, GitHub Actions
- **Application & Data:** Python, TypeScript, Node.js, Next.js, SQLite, PostgreSQL, C# (Unity)
- **Local Modalities:** Speculative Decoding, Local Arabic OCR, Local Arabic Speech-to-Text

## Links

- Website & Lab Notes: [mahdialmiskin.sa](https://mahdialmiskin.sa)
- LinkedIn: [linkedin.com/in/mahdialmiskin](https://www.linkedin.com/in/mahdialmiskin/)
- Email: [mahdialmisken@gmail.com](mailto:mahdialmisken@gmail.com)
