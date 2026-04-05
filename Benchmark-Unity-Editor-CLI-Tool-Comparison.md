# Benchmark: Unity Editor CLI Tool Comparison

We compared three different approaches to controlling the Unity Editor from an AI agent, running the same end-to-end scenario on each.

This page documents the raw results and analysis. The goal is not "which tool is best" — each approach makes different trade-offs. We hope this helps anyone evaluating options for AI-driven Unity workflows.

## Tools Tested

| | **kinkeep-unity-cli** — Declarative CLI | **Tool B** — MCP Mega-Tools | **Tool C** — Dynamic Code Execution |
|---|---|---|---|
| Design | Dedicated commands per operation | Large tools with many internal actions | General-purpose C# code execution |
| Communication | CLI → local IPC (Named Pipe / Unix socket) | AI → Python MCP server → HTTP → Unity plugin | CLI → TCP → Unity plugin |
| Tool count | ~40 focused commands | ~38 mega-tools (many sub-actions) | 16 tools (1 core: `execute-dynamic-code`) |
| Intermediate server | None | Python server required | None (Node.js CLI only) |
| Version tested | v0.1.0 (bridge), commit `68b7679` | Latest as of 2026-04-05 | CLI v1.6.3, server v1.6.4 |

**Unity version:** 6000.3.10f1 (Unity 6)  
**Platform:** macOS arm64  
**Project:** Empty URP sample project

## Test Scenario

A 7-phase end-to-end workflow building a simple interactive scene from scratch:

1. **Project status** — query editor state, packages, scenes
2. **Asset creation** — folders, materials, scene file
3. **Scene assembly** — open scene, add GameObjects with primitives, assign materials *(core comparison)*
4. **Prefab workflow** — create, inspect, patch scale
5. **Material editing** — inspect properties, change color
6. **Play mode** — enter play, screenshot, check console, exit
7. **Cleanup** — delete all created assets

## Results Summary

| Metric | kinkeep-unity-cli | Tool B (MCP) | Tool C (Dynamic Code) |
|--------|---------------------|-------------|----------------------|
| Total calls | **37** | ~34 | 42 |
| Total time | **9,798 ms** | ~40,700 ms | 31,047 ms |
| Total response bytes | **26,336** | ~41,140 | 31,708 |
| Est. response tokens | **~7,500** | ~11,800 | ~9,100 |
| Failures | **0** | 4 | 1 |
| Success rate | **100%** | ~88% | 97.6% |
| Avg response time | **265 ms** | ~1,200 ms | 739 ms |

> **Token estimation:** Estimated using Claude Opus 4.6 tokenizer at ~3.5 bytes per token for JSON-heavy responses. Actual counts may vary slightly by content structure.

## Phase-by-Phase Comparison

### Call Count

| Phase | kinkeep-unity-cli | Tool B | Tool C |
|-------|--------|--------|--------|
| 1. Project status | 3 | 4 | 5 |
| 2. Asset creation | 6 | 4+manual | 5 |
| **3. Scene assembly** | **10** | **9** | **7** |
| 4. Prefab workflow | 5 | 4 | 7 |
| 5. Material editing | 4 | 3 | 5 |
| 6. Play mode | 5 | 4 | 5 |
| 7. Cleanup | 4 | 6 | 8 |

### Time (ms)

| Phase | kinkeep-unity-cli | Tool B | Tool C |
|-------|--------|--------|--------|
| 1. Project status | 1,096 | ~12,900 | 4,050 |
| 2. Asset creation | 1,970 | ~4,000 | 4,891 |
| **3. Scene assembly** | **4,045** | **~7,200** | **6,173** |
| 4. Prefab workflow | 1,707 | ~5,100 | 5,958 |
| 5. Material editing | 888 | ~2,200 | 3,564 |
| 6. Play mode | 979 | ~3,600 | 863 |
| 7. Cleanup | 1,113 | ~5,700 | 5,548 |

## Phase 3 Deep Dive — Scene Assembly

This is the core comparison phase. All three tools produce the same result: a scene with Environment (parent), Cube at (0,0,0) with red material, Sphere at (3,0,0) with blue material, and a GameManager.

| Task | kinkeep-unity-cli | Tool B | Tool C |
|------|--------|--------|--------|
| Open scene | 1 call | 1 call | 1 call (dynamic code) |
| Inspect hierarchy | 1 call | 1 call | 1 call (get-hierarchy) |
| Create Environment | 1 call | 1 call | 1 call (batched with below) |
| Create Cube + mesh + position | **1 call** (`--primitive --position`) | **1 call** (primitive_type + position) | ↑ batched |
| Create Sphere + position | **1 call** | **1 call** | ↑ batched |
| Assign material to Cube | **1 call** (`assign-material`) | **1 call** (assign_material) | 1 call (dynamic code) |
| Assign material to Sphere | **1 call** | **1 call** | ↑ batched |
| Add GameManager | 1 call | 1 call | 1 call |
| Final hierarchy check | 2 calls | 1 call | 2 calls (save + hierarchy) |
| **Total** | **10** | **9** | **7** |

**Key insight:** Tool C has the fewest calls (7) because C# code can batch multiple operations into one `execute-dynamic-code` call. However, each call has ~1 second overhead, so **fewer calls ≠ faster**. kinkeep-unity-cli completes Phase 3 in 4,045 ms despite 10 calls.

## Design Trade-off Analysis

### kinkeep-unity-cli — Declarative CLI

**Strengths:**
- Fastest response time (265 ms avg) — direct IPC with no intermediate server
- Token optimization built-in (`--omit-defaults` cuts material info by 71%, scene inspect by 41%)
- Results returned as structured JSON in stdout — no extra call needed
- Clear error messages for invalid options
- Zero failures in tested scenario

**Weaknesses:**
- Limited to supported commands — unsupported operations require workarounds
- One operation per call (no batching)
- ~40 commands to learn

### Tool B — MCP Mega-Tools

**Strengths:**
- Broadest built-in action set with many sub-actions per tool
- Primitive creation with mesh + collider in one call
- Material assignment by name (no SerializedProperty knowledge needed)
- Prefab creation + save in one call

**Weaknesses:**
- Slowest overall (40,700 ms total) — Python MCP server adds significant latency
- Highest failure rate (4 failures, 88% success)
- Tool schema must be loaded per-phase (deferred tools overhead)
- Console log filtering issues
- Failed search can return entire project assets (~14 KB)
- Cannot be called from sub-agents (main session only)

### Tool C — Dynamic Code Execution

**Strengths:**
- **Unlimited flexibility** — any Unity Editor API callable via C# code
- Batching: multiple operations in a single code block
- Fewest calls in complex phases (7 vs 9-10 in Phase 3)
- PlayMode input simulation (mouse, keyboard, record/replay) — unique capability

**Weaknesses:**
- ~1 second fixed overhead per code execution call
- 2-call pattern: code output goes to Debug.Log, requiring a separate `get-logs` call to read results
- LLM must generate correct C# code every time (namespaces, API accuracy)
- Unpredictable security restrictions (some APIs blocked as "Dangerous")
- No token optimization options (fixed response structure)

## Token Efficiency

| Metric | kinkeep-unity-cli | Tool B | Tool C |
|--------|--------|--------|--------|
| Scene inspect (full) | 4,202 B (~1,200 tok) | ~700 B (~200 tok) | N/A (code + get-logs) |
| Scene inspect (optimized) | **2,468 B (~705 tok)** (`--omit-defaults`) | N/A | N/A |
| Material info (full) | 2,888 B (~825 tok) | ~3,600 B (~1,030 tok) | ~5,730 B (~1,637 tok) |
| Material info (optimized) | **826 B (~236 tok)** (`--omit-defaults`) | N/A | N/A |
| Screenshot response | 85 B (~24 tok) | ~250 B (~71 tok) | 599 B (~171 tok) |
| Play/stop response | 19–37 B (~5–11 tok) | ~50 B (~14 tok) | 303–304 B (~87 tok) |

kinkeep-unity-cli's `--omit-defaults` reduces material responses by **71%** and scene responses by **41%**, significantly lowering token consumption in AI agent loops.

## Methodology

- All tests ran on the same machine, same Unity project, same scenario
- kinkeep-unity-cli and Tool C tests were executed by sub-agents using shell commands
- Tool B tests were executed from the main session (MCP tools only available there)
- Timing: shell `date +%s%3N` before/after each command (Tool B: approximate from conversation timestamps)
- Response bytes: `wc -c` on stdout
- Each tool ran the scenario independently with cleanup between runs

## Conclusion

Each approach serves different needs:

- **Speed and token efficiency** (autonomous AI loops) → Declarative CLI approach has the edge — 3× faster than MCP, 71% smaller material responses with `--omit-defaults`.
- **Maximum flexibility** (one-off custom operations) → Dynamic code execution can do anything the Unity API supports, at the cost of higher latency and LLM code-generation burden.
- **Broadest built-in coverage** → MCP mega-tools cover the most operations out of the box, but with higher latency and lower reliability in this test.

The ideal setup may combine approaches: declarative commands for common operations (speed) and dynamic code execution as a fallback for edge cases (flexibility).

---

*Benchmark conducted on 2026-04-05. Results may vary with different Unity versions, project sizes, and network conditions. Tool B and C names are anonymized — this comparison focuses on design approaches, not specific projects.*
