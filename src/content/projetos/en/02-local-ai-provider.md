---
categoria: Systems and local AI
card: A local AI platform for Windows, combining a Go inference server and a Rust desktop app for chat, coding agents, and consent-gated memory.
tags: Local AI · Go · Rust · ACP · MCP
papel: Personal project · architecture, integration and development
periodo: 2026
status: App 1.2.0 · server v2 canary
---

A local platform for Windows that brings AI models, chat, and coding agents into one application. The Go inference server manages access, resources, and model execution; the Rust and Tauri desktop app provides the user experience, integrates agents, and keeps personal memory under the user's control.

## The challenge

Using a local model with coding tools involves more than changing an API URL. Credentials, memory consumption, protocol adaptation, cancellation, and failures all need to be managed. At the same time, chat and agents must share the GPU without competing for it, and access to personal information must be explicit.

## The solution

- **Inference server.** A Go layer in front of llama.cpp and llama-swap, with authentication, request validation, streaming, a FIFO queue, and admission control based on RAM, virtual memory, and VRAM.
- **Desktop application.** Chat integrated with Llama Chat and coding agents (OpenCode, Claude Agent, and Codex) through the Agent Client Protocol. Model, context, and permission selection in one consistent interface, with a telemetry panel and Windows tray controls.
- **One GPU, one slot.** Chat and agent share a first-come, first-served queue. If resources cannot accommodate a request, the server refuses it before loading the model or offers a smaller context.
- **Consent-gated personal memory.** SQLite and FTS5 search store profiles, projects, and memories locally. A read-only MCP bridge requires permission for each read and keeps an audit log.
- **Privacy by default.** Connections are restricted to loopback, with no cloud fallback: code, conversations, and credentials stay on the machine. Web search in the chat is optional and off by default.
- **Contract-based compatibility.** OpenAI Chat Completions, Responses, and Anthropic Messages APIs; model capabilities such as tools, images, and structured output are made available only according to qualification evidence.

## Key figures

- **18.2 ms** p95 edge overhead, against a 50 ms limit
- **12/12** planted facts retrieved at up to one million tokens on an experimental Qwen 4 profile, with a 16 GB GPU
- **35 tok/s** Qwen 4 UD-IQ1_M generation at 128k context, with CPU offload
- **915** documented Go tests and subtests on December 12, 2026
- **592** Rust tests, including engines and permissions with a mock LLM
- **22/28** successful checks in the December 8 live round (6 inconclusive, no observed failures)

## Technical overview

I separated inference and resource management from the application and agents, which remain responsible for context, tool execution, and conversation flow. The server supervises local processes and exposes telemetry; the app shares a single GPU slot and controls each session's permissions.

- **Security by design.** Separate credentials in Windows Credential Manager, client credential stripping before the runtime, metadata-only logs, payload bounds, and fail-closed behavior. Models pass through a promotion process with hashes, provenance, contracts, and resource measurements.
- **Modular architecture.** Go components for edge, supervision, monitoring, and MCP; a Rust workspace for arbitration, the server client, memory, ACP engines, and the Tauri interface.
- **Quality and distribution.** Automated tests, the race detector, static analysis, CodeQL, dependency and secret scanning. Server releases include an SBOM and SHA-256 checksums; the app installer includes checksums and a build provenance attestation.
- **Documented lessons.** The early prototype recorded a credential in local logs; I published an [incident report](https://github.com/Sitr3n01/Local_AI/blob/main/server/incident-reports/2026-07-20-panel-zstd-credential-exposure.md) and turned the protection into a tested invariant. Decisions and residual risks are recorded in the [threat model](https://github.com/Sitr3n01/Local_AI/blob/main/server/docs/THREAT_MODEL.md).

## Evidence and status

The [application's 1.2.0 release](https://github.com/Sitr3n01/Local_AI/releases/tag/app-v1.2.0) is published. The v2 server works in the reference machine's canary environment (Ryzen 7 7700X, RX 9070 XT with 16 GB, and 32 GB RAM), but formal production qualification is still pending. The full live round needs to be repeated on the runtime adopted in December; the one-million-token context is experimental, not a guarantee of quality on every task.

The presentation shows the 1.2.0 app running in demo mode, with sample data: the answers come from a test server, without loading a model on the GPU. Benchmark and test methodologies, dates, and limitations are documented in the [evidence index](https://github.com/Sitr3n01/Local_AI/blob/main/docs/EVIDENCE.md). Development is AI-assisted, with architecture decisions and requirements defined by me, changes reviewed, and validation through tests and evidence.
