# Piyush Garg

I build AI systems, retrieval pipelines, and developer tools. My focus: LLM reliability, retrieval, and efficient inference.

Currently leading [Ekido](https://github.com/ekido-ai), a network that trains small AI models on spare GPUs, and the backend of [Vyana](https://vyanahealth.app), a live healthcare platform. Also maintaining [Silt](https://github.com/piyushgargog/silt) and building a compact code-repair model.

## Featured

### 1. [Ekido](https://github.com/ekido-ai) · train on spare GPUs, pay only for what works
*Formerly GPUChain. Top 8 at the InfraShift Hackathon. [Live testnet](https://ekido.xyz) (test USDC only, contracts unaudited).*

A prototype GPU network for model training with three guarantees:

- **Survives:** if a provider's GPU dies mid-run, the job moves to another GPU from its last trusted checkpoint, adapting micro-batch, gradient accumulation and precision to the new card while keeping every logical training step the same.
- **Refuses:** a statistical quality test, fixed by hash before training starts, rejects bad work before anyone is paid. Two of three verifiers must sign.
- **Settles:** the client's USDC budget waits in an escrow contract on Base Sepolia. Providers are paid per accepted step, and anyone can recompute every payout from the chain.

What has actually run (every number traces to a raw result file in [ekido-core](https://github.com/ekido-ai/ekido-core)):

- A provider was killed mid-run: noticed in 0.6 s, training resumed on another GPU 65 s later, 8 of 400 steps lost, final accuracy 90.7% on 2,000 test examples.
- A replacement returned junk (24.8% against 89.2%). It was refused and paid 0.
- One run was handed Tesla T4 → RTX 3060 → T4 and finished at 90.5%.

It is split into one public repo per part: [coordinator](https://github.com/ekido-ai/ekido-coordinator) (scheduling, recovery, settlement), [platform](https://github.com/ekido-ai/ekido-platform) (accounts, API keys, payments), [workers](https://github.com/ekido-ai/ekido-workers) (device agent, training runtime, verifier), [inference](https://github.com/ekido-ai/ekido-inference) (Rust), [contracts](https://github.com/ekido-ai/ekido-contracts) (Solidity), [web](https://github.com/ekido-ai/ekido-web), [infra](https://github.com/ekido-ai/ekido-infra) and [core](https://github.com/ekido-ai/ekido-core).

### 2. [Vyana](https://github.com/piyushgargog/vyana) · healthcare in one calm place
*Live at [vyanahealth.app](https://vyanahealth.app). A four-person project; I lead the backend. Web app and Android app, with CI and CodeQL workflows.*

Prescriptions with dose reminders and refill warnings, lab reports explained in plain words, hospital appointments with a token number, verified doctors writing e-prescriptions, care plans approved by the doctor, drug-interaction checks, caregiver alerts for missed doses, and one-tap emergency help. The AI assistant answers in English, Hindi or Hinglish and cites trusted sources. Patients can share a time-limited health timeline with only the parts they pick, download all their data and delete their account any time.

### 3. [Ember](https://github.com/piyushgargog/Ember) · a private life organizer that runs offline
*Android app and web app. Local-first, end-to-end encrypted, and you host your own server on a free Cloudflare account, so nothing goes through me.*

Type or say one line in Hinglish, English or Hindi and Ember files it: "kal shaam 6 baje mummy ko call karna" becomes a task with a reminder, "250 lunch pe kharch hue" becomes an expense, "rahul ko 500 udhaar diye" becomes money lent with a follow-up. It also holds bills, notes, birthdays, document expiry dates and medicines.

An on-device Gemma agent reads your records and acts on them offline, with one Undo: "bill paid kar do" asks which bill when two are due instead of guessing. On the phone the engine forces Gemma to follow Ember's answer format while it writes (constrained decoding), so even a small model cannot return a broken answer. It can also read bank SMS the parser missed and check the entries it made against the message.

### 4. [Agentic DermaGuard](https://github.com/piyushgargog/agentic-dermaguard) · six-agent skin lesion triage
*1st Runner Up, JAI Agentic Hackathon (Track 2, Healthcare). Research prototype, not a clinical device.*

Six agents (image quality, diagnosis, lesion analysis, context, safety, coordinator) give every dermoscopy image a 7-class prediction and exactly one disposition: auto-triage, refer, or re-image, with the reason and a tamper-evident audit trail. On HAM10000 the classifier reaches 0.885 accuracy, 0.847 macro F1 and 0.978 macro AUC on 1,942 images. The six agents cut wrongly auto-triaged cases from 49 to 22 in out-of-fold testing, and scored 0.845 (169 of 200) on the organisers' hidden set.

### 5. [Silt](https://github.com/piyushgargog/silt) · local-first project manager and snapshot VCS
*v0.1.4. Docs and interactive labs at [piyushgargog.github.io/silt](https://piyushgargog.github.io/silt/). Available via [npm](https://www.npmjs.com/package/siltpm), [PyPI](https://pypi.org/project/siltpm/), Homebrew, Scoop, GHCR Docker, and a Windows installer.*

Keeps tasks, dependencies, sprints, memory, handoffs, releases, and file history in one Go CLI (`siltpm`). Its built-in snapshot VCS stores full 64-hex SHA-256 Merkle commits with delta+solid packs (`SLPK3`), lanes, 3-way merges, built-in Ed25519 signing, pure-Go patch apply (`snap am`), native rules (`.siltpmignore` and `.siltpmattributes`), pinned subprojects, sparse clones, and journaled checkout recovery.

Works standalone without Git (self-hosted and tested with `.git`, `.gitignore`, `.gitattributes`, and `git` removed from `PATH`), while keeping optional Git and GitHub bridges (`snap publish`, `siltpm gh`, webhooks) for public repos. Includes an MCP stdio bridge, a fail-closed Docker sandbox, encrypted portable backups, and an optional self-hosted HTTPS sync server (`siltpmd`) with PostgreSQL 17, OIDC/RBAC, SSE updates, name-based clones, and batched `SLBLDL01` blob transfers.

## Also built

- **[DocuLens](https://github.com/piyushgargog/DocuLens)** ([live](https://doculens.duckdns.org), v4.0.0) — Ask questions about PDF, Word, text and Markdown files, with OCR for scanned pages. Answers come only from your documents and show the exact page and passage, and it says so when the answer is not there. BM25 fused with MiniLM embeddings, and it fails over between LLM providers.
- **[Takumi](https://github.com/piyushgargog/takumi)** — A local-first AI coding CLI in Go. Works with Anthropic, OpenAI, OpenRouter, DeepSeek and local Ollama. ReAct agent loop, terminal UI, approval modes, dangerous-command screening, and a path jail that keeps file tools inside the project.
- **[Free GPU LLM Lab](https://github.com/piyushgargog/free-gpu-llm-lab)** — How far can open-weight LLM inference go on free GPUs? Measured experiments on Colab and Kaggle: quantization (NF4, GPTQ, GGUF), llama.cpp on 2× T4, speculative decoding and a reusable benchmark recorder. Every result is marked observed, in progress or not verified.
- **[Sponsor Scout](https://github.com/piyushgargog/sponsor-scout)** — Finds and scores sponsors for college events, drafts source-linked outreach emails, and sends only after a human approves.
- **Veris-2B** — A compact ~2B-parameter model for automated Python bug fixing, aimed at execution-verified repair. Under development: the dataset pipeline and evaluation harness are being built, and the model is not trained yet.

## Contact

[Portfolio](https://piyushgargdev.xyz) · [LinkedIn](https://linkedin.com/in/piyushgargog) · hi@piyushgargdev.xyz
