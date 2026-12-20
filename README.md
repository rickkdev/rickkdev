# Riccardo Lamanna

**Fractional Head of AI & Forward Deployed Engineer** in Berlin. I build applied AI:
local-first and privacy-preserving AI, agentic systems and efficient LLM inference.
On the side, I research world models.

Currently also at the [Ethereum Foundation](https://ethereum.foundation/), working where AI meets
open, decentralized infrastructure.

## Consulting

I help companies in Germany's Mittelstand take AI from process to production in 4 to 6 weeks,
working directly with business teams, IT and compliance.

- **AI coding agents:** setting up repositories for coding agents, pair-coding with teams and making results verifiable with Playwright.
- **Legacy modernization:** using agents to refactor, document and migrate legacy codebases.
- **Enterprise integrations:** connecting AI to CRM and ERP platforms such as SAP and Salesforce.
- **Sovereign AI:** running capable models on your own servers or EU hosting, without sending data to US AI providers.

Results from client work: 30 to 40% faster resolution of customer issues, and projects finished
2 to 3 months earlier with AI-assisted development. Read the
[Junikom case study](https://www.riccardolamanna.de/blog/case-study-junikom).

I also speak at AI conferences (Agentic Summit Tokyo, AI Agents Summit Berlin) and host
meetups for Berlin's largest AI community. More at [riccardolamanna.de](https://www.riccardolamanna.de/en).

## Focus

- **Local AI:** models and apps that run on your own device.
- **Private AI:** ML on data the server never sees, including encrypted inference (FHE).
- **Agentic systems:** autonomous coding agents, tool use and multi-step workflows.
- **Efficient inference:** lower cost and latency per task through context engineering and smaller models.
- **Research:** world models, JEPA and planning.

## Selected work

**Hugging Face**

I recently started publishing models, evaluations and interactive demos on [Hugging Face](https://huggingface.co/rickkdev).

- [german-mittelstand-erp-eval](https://huggingface.co/datasets/rickkdev/german-mittelstand-erp-eval) ([leaderboard Space](https://huggingface.co/spaces/rickkdev/german-mittelstand-erp-eval)): benchmarks small open-weight models on German invoice parsing, ERP/CRM ticket triage and GDPR-safe drafting.
- [sap-odata-tooluse-7b](https://huggingface.co/rickkdev/sap-odata-tooluse-7b) ([GitHub repo](https://github.com/rickkdev/sap-odata-tooluse-7b)): model that plans SAP S/4HANA reads and proposes supported sales order writes for human approval. The repo contains the training, evaluation and GGUF export pipeline.
- [eu-pii-redactor-de](https://huggingface.co/rickkdev/eu-pii-redactor-de) ([browser demo Space](https://huggingface.co/spaces/rickkdev/eu-pii-redactor-de)): detects personal information in German and English, with an interactive demo that runs locally in the browser.
- [wm-plan-demo](https://huggingface.co/spaces/rickkdev/wm-plan-demo): interactive world-model planning lab that compares imagined and executed trajectories and lets you test planners against custom obstacles.

**Private AI**

- [belfort-blindfold](https://github.com/rickkdev/belfort-blindfold): spam and phishing scoring API on fully homomorphic encryption. Clients send encrypted embeddings, so the server never sees message text. Ships Python and TypeScript SDKs and a retraining pipeline with poisoning defenses.
- [belfort-eml-checker](https://github.com/rickkdev/belfort-eml-checker): CLI and Python API that checks, layer by layer, whether a PyTorch model compiles to encrypted inference, and suggests fixes.
- [geist](https://github.com/rickkdev/geist): privacy-first LLM platform with on-device inference in React Native (llama.rn) and an end-to-end encrypted (HPKE) llama.cpp backend.
- [everything-proxy](https://github.com/rickkdev/everything-proxy): local gateway between Gmail and AI assistants. It extracts task facts on-device, aliases people, and exposes only human-approved facts over MCP.

**AI in production**

- [sap-odata-mcp](https://github.com/rickkdev/sap-odata-mcp): MCP server for SAP S/4HANA OData reads and approval-gated sales order writes, with a local mock sandbox.
- [handyman-phone-agent](https://github.com/rickkdev/handyman-phone-agent): German AI phone reception for small businesses, live at [buerohelfer.ai](https://www.buerohelfer.ai), with operator and owner dashboards and end-to-end UI verification.

**Agent tooling**

- [legacy-migrator](https://github.com/rickkdev/legacy-migrator): maps undocumented Python codebases, records their current behavior as tests, and verifies coding-agent migrations one module at a time.
- [token-budget-bench](https://github.com/rickkdev/token-budget-bench): reproducible benchmarks for context pruning, prompt compression and model routing, comparing token use, latency, estimated cost and task pass rate.
- [ethereum-mcp](https://github.com/rickkdev/ethereum-mcp): knowledge MCP server that gives agents curated, dated Ethereum documentation over stdio or HTTP.
- [awesome-ethereum-ai-skills](https://github.com/rickkdev/awesome-ethereum-ai-skills): curated skills that teach AI agents to build on Ethereum.

**Ethereum ecosystem**

- [efds-outcomes](https://github.com/rickkdev/efds-outcomes): archive of Ethereum Forward Defense Summit discussions, presentation recordings and outcomes.
- [solidity-studio](https://github.com/rickkdev/solidity-studio): visual Solidity editor that converts contracts into editable node graphs and compiles changes in the browser.
- [ethereum-oss-eco-dashboard](https://github.com/rickkdev/ethereum-oss-eco-dashboard): catalog of Ethereum developer tools with repository activity metrics that show how recently projects using each tool have been active.

**Open source intelligence tools**

- [OpenQDev](https://github.com/OpenQDev): GitHub scraper and developer fingerprinting tools for dev tooling companies to measure developer growth and engagement. 

**Research on the side**

- [wmcp](https://github.com/rickkdev/wmcp): open protocol that lets planners query world models without depending on their architecture, with a Python reference implementation.
- [sciml-julia-from-scratch](https://github.com/rickkdev/sciml-julia-from-scratch): hands-on Julia project that recovers missing physics from noisy pendulum trajectories using a universal differential equation and SINDy.
- [jepa-neural-ode-world-model](https://github.com/rickkdev/jepa-neural-ode-world-model): PyTorch notebook series in progress; the first notebook trains a JEPA video encoder and tests whether its embeddings capture pendulum angle and velocity.
- [wm-plan-bench](https://github.com/rickkdev/wm-plan-bench): benchmark for world-model planning, comparing exact, biased and learned JEPA models across CEM, MPPI and gradient planners.
- [jepa-from-scratch](https://github.com/rickkdev/jepa-from-scratch): JEPA in 10 PyTorch notebooks, from collapse prevention to latent-space planning.
- [neural-odes-from-scratch](https://github.com/rickkdev/neural-odes-from-scratch): PyTorch notebooks that build neural ODEs from scratch, covering hand-written solvers, the adjoint method, and latent and action-conditioned ODEs.
- [microgpt-lab](https://github.com/rickkdev/microgpt-lab): interactive explainer for Karpathy's MicroGPT that trains a real model in the browser.

## Stack

Python · PyTorch · TypeScript · React Native · FHE (Belfort eML) · Claude Code / Codex

## Elsewhere

- Website: [riccardolamanna.de](https://www.riccardolamanna.de/en)
- Book a call: [Calendly](https://calendly.com/mail-rick/30min)
- X: [@rickkdev](https://x.com/rickkdev)
