# 🤖 llm-bench

> An exploratory mini benchmark of AI coding agents: each complete configuration (model + harness + skills) builds the same HTTP API from scratch, alone, inside an isolated container, and an automated evaluator checks the frozen delivery.

![Python](https://img.shields.io/badge/Python-3.11-blue.svg)
![Go](https://img.shields.io/badge/Go-load%20generator-00ADD8.svg)
![Docker](https://img.shields.io/badge/Docker-isolated%20runs-2496ED.svg)
![Method](https://img.shields.io/badge/method-GQM-6f42c1.svg)
![Status](https://img.shields.io/badge/status-pilot%20complete-orange.svg)

🇧🇷 [Leia em português](README.pt-BR.md)

## 🎯 About

Most claims about coding agents are anecdotal. This project builds the **instrument** for a small,
reproducible comparison: the same task, the same environment and the same automated checks for every
agent configuration, with the whole process (time, tool calls, tokens and cost) recorded.

The compared object is the **complete configuration**, that is, the model, the harness (Claude Code,
Codex or OpenCode) and its skills together. Harness differences are intentional, so a result cannot be
attributed to the model alone.

It started as a complement to Lab 02 of the *Software Experimentation Lab* course at PUC Minas, a
controlled experiment on students coding with and without an AI assistant (see the
[course repository](https://github.com/RafaelMouraG/Laboratorio-de-Experimentacao-de-Software)). Lab 02
showed that, on small katas, the agent solves the task almost instantly, so correctness alone no longer
separates configurations. llm-bench moves the comparison to a larger task and to process, cost,
performance and code quality.

**The task:** implement a URL shortener HTTP API from scratch, with a free choice of language, framework
and persistence among the tools in the image (Python, Node.js, Go and Java). The contract defines five
operations (`/health`, create, redirect, look up and delete a link), validation rules, standard JSON
errors, concurrency guarantees and durability across a `SIGTERM` and restart.

---

## 🏗️ How an attempt works

```mermaid
flowchart LR
    subgraph Runner["scripts/run-attempt.py"]
        P["Prompt<br/>preamble + Part A of the contract<br/>(SHA-256 recorded)"]
    end

    subgraph Attempt["Fresh container per attempt"]
        AG["Agent harness<br/>Claude Code · Codex · OpenCode"]
        WS["/workspace<br/>(tmpfs)"]
        AG --> WS
    end

    PX["Allow-list proxy<br/>model provider + package registries only"]

    P --> AG
    AG <-->|"CONNECT :443"| PX
    WS -->|"freeze"| TAR["delivery.tar<br/>tree hash · manifests · credential scan"]
    TAR --> EV

    subgraph Eval["Evaluator, in new containers"]
        EV["evaluate.py<br/>35 acceptance requirements"]
        LAT["latency.py + Go loadgen<br/>latency and throughput"]
    end

    EV --> RES["result.json<br/>S / V / U per requirement · A_i"]
    LAT --> RES
```

**Isolation, for every attempt and every evaluation:**

- a new container on an `--internal` Docker network, with no published ports;
- read-only root filesystem, UID 1001, `--cap-drop ALL`, `no-new-privileges`, `--init`;
- an HTTP proxy that only allows the participant's model provider and six package registries (PyPI,
  npm, Go proxy and sum DB, Maven Central), checked before the attempt starts;
- empty home and workspace, verified; only the participant's own credential, delivered through stdin
  into a tmpfs with mode 0600;
- the agent never sees the evaluator, the hidden requirements or other attempts.

### Evaluation flow

```mermaid
flowchart TD
    B["build.sh<br/>(registries reachable through the proxy)"] --> I["Remove proxy<br/>probe isolation"]
    I --> S1["Start 1<br/>functional, validation and concurrency checks<br/>+ durability fixture"]
    S1 --> S2["SIGTERM, start 2 with the same DATA_DIR<br/>(data must survive a restart)"]
    S2 --> S3["SIGTERM, restore everything except DATA_DIR,<br/>start 3 (state only in DATA_DIR)"]
    S3 --> V["Verdict per requirement:<br/>S satisfied · V violated · U undetermined"]
    V --> A{"35 of 35 S?"}
    A -- yes --> OK["A_i = 1, accepted"]
    A -- no --> NO["A_i = 0"]
```

**Validating the instrument itself:** a reference implementation (Python standard library + SQLite) must
pass all 35 requirements, and `evaluator/controls.py` generates mutated copies of it, each with one known
defect (301 instead of 302, lost visit counts under concurrency, data written outside `DATA_DIR`, 400
instead of 422, and so on). **All 26 controls produced exactly the expected verdicts** with evaluator
version 0.2.0: 22 negative controls rejected on exactly the targeted requirements, 3 positive controls
accepted and 1 robustness control.

---

## 📐 Method (GQM)

The study follows a Goal-Question-Metric plan ([docs/gqm.md](docs/gqm.md)): characterize and compare
complete agent configurations on functional correctness, robustness, maintainability, efficiency and
performance of the delivered API, from the point of view of developers who must review and use the
deliveries.

| Question | Main metrics |
|---|---|
| Q1. Is the delivery fully acceptable under the contract? | Acceptance per attempt (`A_i`) |
| Q2. Which requirements are met, and where does it fail? | Verdict per requirement |
| Q3. How does it behave on errors and limits? | Robustness requirements by category |
| Q4. Can it be built and run from the delivered files? | Clean build and start, need for intervention |
| Q5. What resources did it take? | Time, tool calls, tokens reported by the harness, estimated cost |
| Q6. How much do results vary between attempts? | Dispersion (not measured: one attempt per configuration) |
| Q7. What internal qualities and problems does the code have? | Anonymized qualitative review |
| Q8. Which stack does the agent choose? | Language, framework, persistence, dependencies |
| Q9. How fast does the delivered API respond? | p50 to p99.9 latency, throughput, server CPU and memory |

Latency (Q9) is measured by a load generator in Go: an **open-loop** phase at a fixed rate, with latency
counted from the scheduled time to avoid coordinated omission, and a **closed-loop** saturation phase
with fixed concurrency. Server and client run on separate CPU sets.

---

## 📊 Pilot results (24 Sep 2026)

The pilot ran the real task once per configuration. **These numbers are not official and do not
measure variation between attempts.** Details per configuration, with charts, are in the
[pilot report](docs/piloto-tarefa-real.md).

| Question | What the pilot showed |
|---|---|
| Acceptance | The four configurations chosen for the collection, across Claude Code, Codex and OpenCode, all delivered **35 of 35** requirements. A fifth configuration was dropped after two empty deliveries (it spent its whole output budget on a single reasoning step). |
| Robustness | Every validation, error, concurrency and durability requirement satisfied in the four accepted deliveries. |
| Clean execution | All four built and started without intervention (build from 0.06 s to 6.9 s, ready in 0.07 s). |
| Resources | **197 s to 602 s** of agent time, at most 17% of the deadline, with no human intervention. Estimated cost at public API prices: **US$ 0.28 to US$ 0.95** per attempt (runs used subscriptions or free routes, so this is not what was paid). |
| Stack | Three deliveries in Python with the standard library and SQLite, one in Go with the standard library; no external dependencies. |
| Latency | The Go delivery answered in about 0.05 ms and sustained 110k to 190k req/s; the Python deliveries stayed between 1.3 and 1.6 ms and 740 to 1,440 req/s, with one outlier on POST. |

The pilot also found and fixed problems in the instrument itself (session export, a missing binary in
the image, output-limit terminations that were not visible), which is the point of a pilot.

---

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| Runner and evaluator | Python 3 (standard library), Docker |
| Load generator | Go (standard library) |
| Runtime image | Debian with Python, Node.js, Go and Java; harness binaries pinned by SHA-256 |
| Harnesses | Claude Code, Codex, OpenCode |
| Analysis | GQM plan, per-requirement traceability, charts from `summary.json` |

---

## 🚀 Usage

Requires Docker and the runtime image built as described in [infra/runtime/README.md](infra/runtime/README.md).

```sh
# Evaluate a delivery (directory or tarball)
python3 evaluator/evaluate.py evaluator/reference
python3 evaluator/evaluate.py delivery.tar.gz --label attempt-x --out /path/to/output

# Validate the evaluator with the reference and all mutated controls
python3 evaluator/controls.py --list
python3 evaluator/controls.py --jobs 3

# Run one attempt (dry run, end-to-end without a model, or a real configuration)
python3 scripts/run-attempt.py <participant> --dry-run
python3 scripts/run-attempt.py simulado
python3 scripts/run-attempt.py <participant>

# Latency diagnosis of a frozen delivery
python3 evaluator/latency.py delivery.tar.gz
```

Exit codes: the evaluator returns 0 when `A_i = 1`, 1 when `A_i = 0` and 2 when the evaluation is
inconclusive. The runner returns 0 when the attempt ran, froze and was evaluated without operational
errors, whatever the verdict: a rejected delivery is a result, not a runner failure.

---

## 📁 Project structure

```
llm-bench/
├── evaluator/
│   ├── evaluate.py         # Automated acceptance: 35 requirements on a frozen delivery
│   ├── checks.py           # One check per requirement, with evidence
│   ├── controls.py         # Mutated reference implementations (26 controls)
│   ├── latency.py          # Latency diagnosis (open and closed loop)
│   ├── loadgen/main.go     # Load generator, standard library only
│   ├── container_helper.py
│   ├── reference/          # Reference implementation (positive control)
│   └── config.json         # Provisional parameters
├── infra/
│   ├── runtime/            # Multi-language image + pinned harness manifest
│   ├── attempt/            # Runner configuration and documentation
│   └── pilot/              # Allow-list proxy and infrastructure pilot
├── scripts/                # run-attempt, build and check the image, save harness binaries
└── docs/                   # Research proposal, GQM, contract, evaluator, pilot reports and charts
```

## 📚 Documentation (in Portuguese)

- [Research proposal](docs/proposta-pesquisa.md): context, participants, isolation, evaluation, open decisions.
- [GQM and measurement plan](docs/gqm.md): goal, questions, metrics and interpretation rules.
- [Evaluator](docs/avaliador.md): requirement-to-check matrix, verdict rules, controls and limitations.
- [Collection runner](infra/attempt/README.md): one attempt per run, freezing and evaluation.
- [Infrastructure pilot](docs/piloto-infraestrutura.md) and [real-task pilot](docs/piloto-tarefa-real.md).

## 🗺️ Next steps

- [x] Evaluator with 35 requirements, reference implementation and 26 controls
- [x] Isolated runner, pinned runtime image and latency diagnosis
- [x] Real-task pilot with the four collection configurations
- [ ] Close the remaining provisional parameters and freeze the image
- [ ] Official collection and anonymized qualitative review (Q7)

## 👨‍💻 Author

**Rafael Moura**, [@RafaelMouraG](https://github.com/RafaelMouraG)
