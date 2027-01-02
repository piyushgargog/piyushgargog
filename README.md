# Piyush Garg

I build AI systems that show their evidence, and developer tools that run on your own machine. First-year B.Tech student in AI and ML, based in Delhi.

I founded [Ekido](https://ekido.xyz), lead the backend of [Vyana](https://vyanahealth.app) and [Tekmerion](https://tekmerion.vercel.app), and make [Silt](https://github.com/piyushgargog/silt) and [Ember](https://github.com/piyushgargog/Ember) on my own.

**Open to 2027 internships** in LLM reliability, retrieval, backend and developer tools: hi@piyushgargdev.xyz

| Project | What it is | Built with | Status |
| --- | --- | --- | --- |
| [Ekido](https://github.com/ekido-ai) | Small AI models trained on spare GPUs, checked before anyone is paid | Python, Rust, Solidity | Prototype, test payments only |
| [Vyana](https://github.com/piyushgargog/vyana) | Prescriptions, lab reports and hospital visits in one app | TypeScript, Next.js, Expo, Postgres | [Live](https://vyanahealth.app), Android preview |
| [Silt](https://github.com/piyushgargog/silt) | Project manager and version control in one command-line tool | Go, SQLite | v0.1.4 on npm, PyPI, Homebrew and Scoop |
| [Ember](https://github.com/piyushgargog/Ember) | Private life organizer with an offline AI agent | Rust, TypeScript, Kotlin | Released for Android, desktop and web |
| [Tekmerion](https://github.com/PrateekSharma8800/tekmerion) | Shows which claims fall when a source is retracted | Rust, TypeScript | [Hackathon prototype](https://tekmerion.vercel.app) |
| [DocuLens](https://github.com/piyushgargog/DocuLens) | Answers from your documents, with the exact page | Python | [Live](https://doculens.duckdns.org) |

## Selected work

### Ekido: train on spare GPUs, pay only for what works

A business brings examples of one job and gets its own small model. If a GPU drops out, training continues from the last checked checkpoint. If the finished model misses the agreed score, the customer's money goes back.

What we have measured, with raw files in [ekido-core](https://github.com/ekido-ai/ekido-core/tree/main/experiments/results):

- **Recovery:** we killed a job on one Tesla T4, and a second T4 in the same machine was training again in 14.6 seconds.
- **Quality:** training took a 1.5B model from 95 to 129 correct out of 150 synthetic reviews it had not seen.
- **Refusal:** a replacement that returned junk (24.8% accuracy against 89.2%) was rejected and paid nothing.

I lead a team of four and work on architecture, backend and infrastructure. Top 8 at the InfraShift Hackathon. Payments are in test mode, contracts are unaudited, and our team runs the verifiers for now.

### Vyana: your health, in one calm place

Scan a prescription and get dose and refill reminders, see lab results explained in plain words, and book a hospital visit with a token number. The assistant answers in English, Hindi or Hinglish and shows its sources. Built by four developers; I lead the backend. It is a portfolio project, so please use made-up details.

### Silt: one tool for tasks, history and AI agent runs

Tasks with dependencies, whole-folder snapshots and separate lanes for AI agents, in one offline tool. It works without Git and can publish to GitHub when you want it to.

```sh
npm install -g siltpm
```

[Docs and interactive labs](https://piyushgargog.github.io/silt/)

### Ember: a private organizer that works offline

Type "kal shaam 6 baje mummy ko call karna" and it becomes a task with a reminder. An on-device Gemma agent can find and change your records, and every action has an Undo. Data is end-to-end encrypted, and you sync through a server you host yourself.

### Agentic DermaGuard: skin lesion triage

Six agents decide whether an image can be triaged, needs a doctor or must be retaken. They cut wrong automatic decisions from 49 to 22 in our tests and scored 169 of 200 on the organisers' hidden set. **1st Runner Up, JAI Agentic Hackathon.** [Code](https://github.com/piyushgargog/agentic-dermaguard). Research prototype, not a medical device.

## More

- [Takumi](https://github.com/ekido-ai/takumi): an AI coding tool for the terminal, in Go, that uses local models by default.
- [Free GPU LLM Lab](https://github.com/piyushgargog/free-gpu-llm-lab): measured experiments running open-weight models on free Colab and Kaggle GPUs.
- [Sponsor Scout](https://github.com/piyushgargog/sponsor-scout): finds event sponsors and drafts outreach that a person approves before it is sent.

## Contact

[Portfolio](https://piyushgargdev.xyz) · [LinkedIn](https://www.linkedin.com/in/piyushgargog/) · hi@piyushgargdev.xyz
