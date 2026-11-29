# Sourav Kumar Subudhi

Senior AI Engineer at **Sparrow RMS**, building production LLM systems for industrial SaaS used by Fortune 500 clients. I joined in 2022 as a full-stack engineer and moved to the AI side. Today I own agent orchestration, model serving and the tooling that makes agents cheaper and more reliable. Most of my recent work is about context: giving agents exactly what they need and nothing more.

Integrated M.Sc. in Applied Mathematics, IIT Roorkee (2022). ICPC Asia Amritapuri 2020: rank 285 of ~10k.

[Email](mailto:souravsubudhi36@gmail.com)

## What I work on at Sparrow RMS

- **Agents on DSPy:** rebuilt our agents as composable DSPy modules and Signatures, with GEPA optimizing prompts instead of hand-tuning them.
- **Code execution instead of tool definitions:** replaced 150+ static API tool definitions with sandboxed code execution, so the agent calls APIs directly and returns only what it needs. This cut token usage by 80–85%.
- **Self-hosted inference:** open-source LLMs on vLLM at 120 ms TTFT and 18 ms inter-token latency with 50 concurrent requests.
- **Predictive maintenance:** real-time vibration analysis pipeline using FFT features from machine sensors.
- **Multi-agent co-pilot:** LangGraph-orchestrated SaaS co-pilot, streaming tool execution to the frontend over AG-UI and SSE.
- **Internal context layer:** an index over our codebase and docs that engineers use to spin up new agents and get up to speed in unfamiliar code.

## Selected work

| Project | What it is |
|---|---|
| [tennis-tracker](https://github.com/souravsubudhi36/tennis-tracker) | Strava for tennis: an Apple Watch + iPhone app that counts forehands, backhands and serves from wrist motion. Records the accelerometer at 800 Hz through HealthKit workouts and syncs sessions to the phone. Swift, HealthKit, CoreMotion, Python tooling. |
| [harness-engineering-plugin](https://github.com/souravsubudhi36/harness-engineering-plugin) | Claude Code plugin (also works in Codex, Cursor and Gemini CLI) that makes a repo agent-ready: entry docs, feature lists, a completion gate that runs real checks, and progress and decision logs that carry context across sessions. |
| [vite-plugin-react-ai-bridge](https://github.com/souravsubudhi36/vite-plugin-react-ai-bridge) | Click a React element in the browser, type a prompt, and your AI CLI edits the exact source file and line. A Babel pass injects source locations so the agent gets only element-level context, using about 70% fewer tokens. |
| [inklayer-pid-viewer](https://github.com/souravsubudhi36/inklayer-pid-viewer) | P&ID review app for HAZOP studies. A FastAPI + LangGraph agent splits a drawing into HAZOP nodes painted as pipe runs, then drafts each node's worksheet: deviations, causes, safeguards and recommendations. React + Vite. |
| [Munshi](https://github.com/souravsubudhi36/Munshi) | Voice-first, offline-first assistant for Indian kirana stores. Hindi/Hinglish wake word, voice ledger, credit (udhar) tracking with fuzzy name matching, and inventory lookups. Runs on a Raspberry Pi 4. |
| [sayso](https://github.com/souravsubudhi36/sayso) | Voice copilot for elevator maintenance. FastAPI + LangGraph voice pipeline with a vendor-agnostic LLM layer, a React PWA for technicians and a manager dashboard. PostgreSQL + S3. |
| VibeShield | Multi-agent system on the Vercel AI SDK that turns prompts into full-stack apps, running and testing the code in E2B micro-VMs and fixing it from build logs and runtime errors. |

Also: [RL-fitness](https://github.com/souravsubudhi36/RL-fitness) (a Gymnasium environment for fitness planning against a simulated user) and [TensorTonic-Solutions](https://github.com/souravsubudhi36/TensorTonic-Solutions) (ML algorithms implemented from scratch).

## Stack

**AI:** LangGraph, LangChain, DSPy, Vercel AI SDK, vLLM, Transformers, Ollama, MCP, AG-UI<br>
**Backend:** Python, FastAPI, Flask, Node.js, PostgreSQL, C#/ASP.NET<br>
**Frontend:** React, TypeScript, Vite<br>
**Mobile:** Swift, SwiftUI, watchOS, HealthKit<br>
**Infra:** Docker, AWS, Hugging Face
