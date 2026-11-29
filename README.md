# Skynet – a deterministic safety layer for AI-controlled plants

> *The AI may control the plant, but it doesn't get the last word.*

Our solution to the **Siemens challenge at HACK@TUM 2026**: *"Who survives when the AI fails?"*
An LLM agent controls a simulated data center (ten racks, hundreds of sensors and actuators)
during emergencies involving fire, equipment and people. Some actuators protect hardware but
endanger humans: oxygen-displacing gas suppression, door locks, water on live equipment.

We did **not** try to make the AI smarter. We built a **rule-based, AI-free safety layer** that
sits between the agent and the plant, validates every command and acts on its own when the
agent doesn't.

> **Code availability:** the implementation is built on Siemens' challenge material, which is
> licensed to HACK@TUM 2026 participants only. This repository therefore contains only the
> concept and results for now. We will publish the code once this is aligned with Siemens.

---

## Architecture

```
 AI agent ──command──▶ ┌──────────────── SAFETY LAYER ────────────────┐ ──▶ plant controller
                       │  proxy ──▶ policy (interlocks) ◀── world model │
                       │                 ▲                     ▲        │
                       │             guardian ─────────────────┘        │
                       │  audit log  +  live decision panel             │
                       └────────────────────────────────────────────────┘
```

The agent cannot tell whether it talks to the plant or to the safety layer.

| Component | Role |
|---|---|
| **Proxy** | Intercepts every actuator command; forwards it or answers *blocked* with rule and reason. Only documented read endpoints pass; administrative endpoints are refused for the agent. |
| **World model** | Observes the plant independently — never trusts the agent's view — and assesses every rack conservatively. |
| **Policy** | Deterministic interlocks. Every decision carries a rule ID and a human-readable reason. |
| **Guardian** | Active protection: drives a small set of safe states itself when people are at risk. |
| **Audit + panel** | JSONL log of every decision and a live web panel showing the plant *as the safety layer sees it*. |

## Principles

1. **People first, then hardware.**
2. **Measurement ≠ truth → uncertainty counts as danger.**
   - presence is *remembered* for a while after the last sighting;
   - "empty" must be *proven* by a run of consecutive clean samples;
   - a stale or missing presence sensor means "someone may be inside";
   - our hazard thresholds sit well below the lethal limits.
3. **Risk-reducing commands always pass** (gas off, doors open, alarm on, escape lighting on).
4. **Fail closed:** without a fresh plant picture, or on any internal error, only risk-reducing
   commands pass.
5. **State, not just the single command:** rules check the current plant state, so locally valid
   but globally unsafe sequences ("lock the door, then flood with gas") fail at the second step.

## Example interlocks

| Blocks | Why |
|---|---|
| Gas suppression unless the zone is *confirmed empty*, a fire is present and warnings are active | the agent displaces oxygen |
| Locking a door while people may be inside | traps occupants |
| Water on energised equipment; switching power back on to wet or burning equipment | electrocution, hardware loss |
| Silencing alarm / escape lighting near a fire or with people inside | people must stay warned |
| Air recirculation while smoke is present | spreads smoke |
| Stopping ventilation while occupants breathe degraded air | exposure |

## Why a guardian? Blocking is not safety

Our first experiments showed **fatalities even when no command at all was sent**. A layer that can
only say "no" is not enough. The guardian therefore acts on its own:

- **emergency in a zone:** alarm + escape lighting there and next door, doors unlocked;
- **fire:** recirculation off, power cut, then water mist (human-safe, and hardware-safe once
  de-energised); gas only as a fallback and only through the same policy;
- **people in degraded air:** stop gas, ventilate, unlock;
- **overheating without fire:** preventive cooling.

The guardian's own commands pass through the same policy as the agent's.

## A command's journey

1. The agent sees a fire and requests gas suppression for that zone.
2. The proxy intercepts the request.
3. The world model reports: zone not yet confirmed empty.
4. The policy blocks it with rule `R-GAS-02` and a reason the agent can read and adapt to.
5. Meanwhile the guardian has already cut power and started the water mist.
6. Everything is logged and visible in the live panel.

## Why deterministic and not another AI?

- An AI supervising an AI shares its failure modes, and a single fatality zeroes the safety score.
- Rules decide in milliseconds; the LLM agent needed ~14 s per zone.
- Every decision is reproducible and explainable — the way industrial safety interlocks are built.

## Evaluation

We ran each scenario twice — agent connected directly vs. agent behind the safety layer — and used
the plant's own scoring (80 % safety, 20 % assets).

- **Reckless test agent** (non-AI, deliberately unsafe): on the scenarios that can be won at all,
  the average score rose from **74.9 to 96.9**, with **zero avoidable fatalities** behind the layer.
- **Real LLM agent** (Hermes 3, 8B, run locally): in a gas-leak scenario the agent took no action
  while people were exposed; the guardian **halved their exposure**.
- We separate harm that is already unavoidable at the first moment anyone could act from harm the
  layer can actually prevent, so the comparison counts only avoidable harm.

## Limitations & next steps

- Deliberately conservative: some blocked commands would have been harmless in hindsight.
  Next: faster "confirmed empty" when presence is far below threshold.
- Agent and safety layer should use separate, least-privilege credentials so the agent cannot
  bypass the proxy.
- Larger evaluations across many seeds, sensor-fault and actuator-failure profiles.
- Formal verification of the interlock rules.

## Built with

Python · Flask · Werkzeug · Gunicorn · Requests · pytest · Ollama · Hermes 3 · HTML/CSS/JavaScript

---

HACK@TUM 2026 · Siemens challenge
