# cofiswarm-mode-cascade

Go HTTP mode plugin that runs Cofiswarm’s **cascade** orchestration: broadcast a prompt to agents in parallel, then reduce their answers through a synthesizer into one final result.

## What it does

This repository is a thin process wrapper around [`cofiswarm-mode-sdk`](https://github.com/keepdevops/cofiswarm-mode-sdk). The binary loads YAML config, optionally announces presence on the observer bus, and serves the shared mode HTTP API with the cascade algorithm selected.

### Cascade behavior (via `cofiswarm-mode-sdk`)

1. Load the agent roster from `swarm_config_path` / `COFISWARM_SWARM_CONFIG`, or the XDG default `~/.config/cofiswarm/config/swarm-config.json`.
2. Call eligible agents (llama / mlx / vllm backends) with the user prompt — in parallel on `/v1/execute`, sequentially on `/v1/execute/stream`.
3. Ask a synthesizer agent (default name `synthesis`, overridable via `mode_config.synthesizer`) to merge outputs into one deliverable.
4. Return an envelope `{ mode, agents, final, meta }` (non-stream) or SSE events (stream).

Non-stream execute runs the broadcast through the SDK’s flat runner, then synthesizes. Stream execute walks non-synthesizer agents, then streams the synthesizer. Without a readable swarm config, `/v1/execute` returns a **stub** envelope (`meta.stub: true`); `/v1/execute/stream` emits an SSE `error` event instead.

### HTTP endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/healthz` | Liveness; body `ok` |
| `GET` | `/v1/info` | JSON: `mode`, `dispatch_url`, `slot_manager_url` |
| `POST` | `/v1/execute` | JSON body `{"prompt":"...","mode_config":{...}}` → cascade envelope |
| `POST` | `/v1/execute/stream` | Same body; SSE token / agent / synthesis / done events |

Optional observer presence (default off):

- `COFISWARM_NATS_URL` — NATS announce plus request handlers on `swarm.observer.mode.cascade.info` and `swarm.observer.mode.cascade.health`
- `COFISWARM_BRIDGE_URL` — broker-free presence via the zmq-bridge carrier

`legacy/cpp/` holds the older C++ cascade registration (parallel broadcast + synthesizer). It is reference material only; this Go binary does not compile or link it.

## How it fits in Cofiswarm

[Part of Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/). Cofiswarm Go repos are self-supporting modules of a larger Go application. This module is the cascade **mode plugin** that `cofiswarm-dispatch` (and peers) call over HTTP on the configured listen address (default `:8023`). Config must point at dispatch and slot-manager so the plugin can participate in the stack; inference uses the shared swarm roster and agent backends from the mode SDK.

Author: Bret Kuhne, Coficube LLC.

## Requirements

- Go **1.25** (see `go.mod`)
- Network access to fetch module dependencies on first build (`cofiswarm-mode-sdk`, `cofiswarm-observer-sdk`, and their transitive backends)
- A YAML config with at least `dispatch_url` and `slot_manager_url`
- For real (non-stub) inference: a swarm roster JSON and reachable agent inference servers

## Install / build

```bash
git clone https://github.com/keepdevops/cofiswarm-mode-cascade.git
cd cofiswarm-mode-cascade
make build
```

Equivalent:

```bash
go build -o bin/cofiswarm-mode-cascade ./cmd/cofiswarm-mode-cascade
```

Tests (layout fixture + config gate scripts, plus Go unit tests for bus routes):

```bash
make test
go test ./...
```

A multi-stage `Dockerfile` builds a static binary and exposes port `8023`; it was not exercised in this documentation pass (Docker was unavailable in the environment).

## Usage

Start with the standalone test config (listen override optional; YAML already sets `:8023`):

```bash
./bin/cofiswarm-mode-cascade \
  -config test/standalone/config/cofiswarm/mode-cascade/mode-cascade.yaml
```

Flags:

- `-config` — path to mode YAML (else `COFISWARM_MODE_CONFIG`, else `~/.config/cofiswarm/mode-cascade/mode-cascade.yaml`)
- `-listen` — override the YAML `listen` address

Verified against a local build:

```bash
curl -sS http://127.0.0.1:8023/healthz
# ok

curl -sS http://127.0.0.1:8023/v1/info
# {"dispatch_url":"http://127.0.0.1:8010","mode":"mode-cascade","slot_manager_url":"http://127.0.0.1:8013"}

curl -sS -X POST http://127.0.0.1:8023/v1/execute \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"hello cascade","mode_config":{"synthesizer":"synthesis"}}'
# stub envelope when swarm-config.json is missing (meta.stub=true, infer_error set)

curl -sS -X POST http://127.0.0.1:8023/v1/execute \
  -H 'Content-Type: application/json' \
  -d '{"prompt":""}'
# {"error":"empty prompt"}  (HTTP 400)

curl -sS -N -X POST http://127.0.0.1:8023/v1/execute/stream \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"hello stream"}'
# SSE error when the swarm roster file cannot be opened
```

SIGINT / SIGTERM drains HTTP (5s shutdown timeout) after optional presence goodbye.

## Configuration

Example: `configs/mode-cascade.yaml.example` and `test/standalone/config/cofiswarm/mode-cascade/mode-cascade.yaml`.

| Field | Role |
|-------|------|
| `mode` | Mode id (e.g. `mode-cascade`) |
| `listen` | HTTP listen address (default in SDK if empty: `:8020`; this repo’s examples use `:8023`) |
| `dispatch_url` | **Required** — peer dispatch base URL |
| `slot_manager_url` | **Required** — peer slot-manager base URL (probed on `/healthz` before execute; failure is ignored) |
| `kvpool_url` | Optional peer URL (carried in config / env) |
| `agent_registry_url` | Optional peer URL |
| `swarm_config_path` | Path to swarm roster JSON (`agents` array) |
| `infer_host` | Host for agent inference |
| `default_max_tokens` | Default generation budget |

Environment overrides (SDK / process):

| Variable | Effect |
|----------|--------|
| `COFISWARM_MODE_CONFIG` | Default config path when `-config` is omitted |
| `COFISWARM_DISPATCH_URL` | Overrides `dispatch_url` |
| `COFISWARM_SLOT_MANAGER_URL` | Overrides `slot_manager_url` |
| `COFISWARM_KVPOOL_URL` | Overrides `kvpool_url` |
| `COFISWARM_AGENT_REGISTRY_URL` | Overrides `agent_registry_url` |
| `COFISWARM_SWARM_CONFIG` | Swarm roster path |
| `COFISWARM_AGENT_HOST` | Inference host (`infer_host`) |
| `COFISWARM_NATS_URL` | Enable NATS observer presence + `.info` / `.health` handlers |
| `COFISWARM_BRIDGE_URL` | Enable zmq-bridge presence |
| `XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_STATE_HOME` | Roots for config/state/log under `…/cofiswarm` |

Request `mode_config` (JSON on execute):

- `synthesizer` — agent name used for reduction (default `synthesis`)
- `agents` — optional name list to subset the roster
- `max_tokens` — per-request budget
- `rag` — optional nested object (context + agent names) that the mode SDK injects into selected prompts

## Status / limitations

- **Thin binary**: cascade algorithm, roster loading, inference, and HTTP handlers live in `cofiswarm-mode-sdk` v1.3.0; this repo wires `mode-cascade` and optional presence.
- **Stub execute without roster**: missing `swarm-config.json` yields HTTP 200 with `meta.stub: true` and echo-style agents/final — not a real cascade.
- **Stream needs agents + synthesizer**: stream path errors if the roster is missing, no worker produces output, or the synthesizer is absent/unhealthy.
- **Non-stream vs stream**: non-stream broadcast can include the synthesizer agent in the flat fan-out before the synthesis call; stream skips the synthesizer during the worker pass.
- **Slot-manager probe is best-effort**: a failed `GET {slot_manager_url}/healthz` does not block execute.
- **Legacy C++** under `legacy/cpp/` is not built by `Makefile` / `Dockerfile`.
- **NATS / bridge presence** are optional and skipped (with a log line) if connect/start fails.
- **Standalone tests** check XDG-shaped fixture dirs and that YAML contains `dispatch_url` + `slot_manager_url`; they do not run an end-to-end multi-agent cascade.
- Go unit tests cover bus `info` / `health` reply shape and `schema_version` only.

## License

Apache License 2.0. See [LICENSE](LICENSE). Copyright 2026 Bret Kuhne, Coficube LLC.
