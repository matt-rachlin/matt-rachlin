<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.png">
  <img alt="Matt Rachlin" src="banner.png">
</picture>

Building agentic AI systems, eval infrastructure, computer-vision pipelines, and developer tools.

Most of my work centers on multi-agent orchestration, observability and evaluation for LLM systems, and the tooling around them — Python and Rust mostly, with PostgreSQL/pgvector or DuckDB for state and a strong bias toward local-first, daemon-shaped architectures.

Before software I spent about seven years as a manufacturing engineer in medical devices. It shows in how I work: written specifications, decisions with reasons attached, and tests before claims.

## AI systems

| Repository | What it is |
|---|---|
| [**agent-lab**](https://github.com/matt-rachlin/agent-lab) | Local agentic-AI research lab: model serving on a 12GB GPU, sandboxed tool-use agents, hard benchmark suites, MLflow/OTel observability. Headline finding: [a 12B model beats a 70B at agentic coding — the gating factor is tool-calling](https://github.com/matt-rachlin/agent-lab/blob/main/docs/writeups/local-coding-agent-benchmark.md). |
| [**agent-eval-harness**](https://github.com/matt-rachlin/agent-eval-harness) | Open-source, self-hostable, OpenTelemetry-native eval harness. Runs online evaluators on live agent traces, detects regressions with Welch's t-test. |
| [agent-platforms](https://github.com/matt-rachlin/agent-platforms) | Three attempts at a local multi-agent platform, side by side: a router-and-tools system, an event-sourced spine, and a full operating environment. |
| [mcp-tools](https://github.com/matt-rachlin/mcp-tools) | Model Context Protocol tools: a generator that writes MCP servers from PostgreSQL schemas, and a server that lets an agent drive a Hyprland desktop. |

## Media and tools

| Repository | What it is |
|---|---|
| [media-lab](https://github.com/matt-rachlin/media-lab) | Image, vision and speech work: a 9-stage multi-frame fusion pipeline, an image CLI, an evaluation harness for expressive speech, and local speech daemons. |
| [desk](https://github.com/matt-rachlin/desk) | Small tools for a Linux desk: a terminal environment, a terminal image viewer, sticky notes, dashboards. |

## Hardware and regulated work

| Repository | What it is |
|---|---|
| [hardware](https://github.com/matt-rachlin/hardware) | Boards, firmware and tooling: a distributed AVR and FPGA control platform, a home-made PCB flow in KiCad, and a board project skeleton. |
| [chipsim](https://github.com/matt-rachlin/chipsim) | Rust `no_std` drivers for the ENC28J60 Ethernet controller and the DS3231 clock, each tested against a register-level simulator written from the datasheet. Simulator-only; not tested on hardware. |
| [qms-as-code](https://github.com/matt-rachlin/qms-as-code) | Medical-device design controls as code: requirements, hazards, risk controls and tests as YAML in git, with a CLI that fails CI when traceability breaks. A fictional example; not regulatory advice. |
| [procval](https://github.com/matt-rachlin/procval) | The statistics behind manufacturing process validation: capability indices, control charts with run rules, gauge R&R, acceptance sampling and validation reports. Checked against closed forms and independent implementations; a method that could not be verified is withheld, and the README says so. Not regulatory advice. |

## Stack

Python · Rust · C++ · TypeScript · PostgreSQL · DuckDB · pgvector · OpenTelemetry · FastAPI · React · Ollama · MCP · systemd · Linux

## Contact

Open an issue on the relevant repository.
