<div align="center">

<img src="./assets/header.svg" width="100%" alt="Sajid Hossain — practical security tooling, OSINT and automation" />

<br/>

<a href="https://sazid63.netlify.app">Portfolio</a> &nbsp;·&nbsp;
<a href="https://www.linkedin.com/in/sajid-hossain-386149236/">LinkedIn</a> &nbsp;·&nbsp;
<a href="https://medium.com/@sajidhossain04">Medium</a> &nbsp;·&nbsp;
<a href="https://huggingface.co/sazid63">Hugging Face</a> &nbsp;&middot;&nbsp;
<a href="https://www.kaggle.com/sajidhossain004">Kaggle</a>

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Based%20in-Dhaka%2C%20Bangladesh-30363D?style=flat-square&amp;logo=googlemaps&amp;logoColor=58A6FF" alt="Based in Dhaka, Bangladesh" />
  <img src="https://img.shields.io/badge/Focus-AI%20Security%20%26%20Automation-1F6FEB?style=flat-square" alt="AI security and automation" />
</p>

<h3 align="center">Featured repositories</h3>
<p align="center">
  <a href="https://github.com/sazid63/ViLok"><img width="49%" src="./assets/featured-vilok.svg" alt="ViLok programming language repository card" /></a>
  <a href="https://github.com/sazid63/ai-security-models"><img width="49%" src="./assets/featured-ai-security-models.svg" alt="Defensive AI security models repository card" /></a>
  <a href="https://github.com/sazid63/model-intake-scanner"><img width="49%" src="./assets/featured-model-intake-scanner.svg" alt="Model Intake Scanner repository card" /></a>
  <a href="https://github.com/sazid63/restricted-task-agent"><img width="49%" src="./assets/featured-restricted-task-agent.svg" alt="Restricted Task Agent repository card" /></a>
  <a href="https://github.com/sazid63/chatbot-policy-lab"><img width="49%" src="./assets/featured-chatbot-policy-lab.svg" alt="Chatbot Policy Lab repository card" /></a>
  <a href="https://github.com/sazid63/HomeSIEM"><img width="49%" src="./assets/featured-homesiem.svg" alt="HomeSIEM demo repository card" /></a>
</p>

## About

Sajid Hossain builds defensive AI and security tools and makes the results easy for others to reproduce. His recent work focuses on model intake, permissions for AI agents, and keeping verification checks alongside the code. ViLok, KaliDesk and ArchResidenceBD are his flagship projects.

**Currently building:** ViLok, an English-first programming language in Rust for beginners and vibe coders, alongside defensive AI classifiers and reproducible checks for AI agents. He documents what the tests cover, what passed, and what remains untested.

<img src="./assets/terminal.svg" width="100%" alt="Animated terminal showing a short introduction and selected public projects" />

## Proof of work

**94 automated tests passed on GitHub Actions** across three AI security projects: 34 for Chatbot Policy Lab, 28 for Model Intake Scanner, and 32 for Restricted Task Agent. See the individual runs below. See [merged and proposed upstream contributions](#upstream-contributions) for work across Meta, Intel, Docker, Microsoft, Posit and others.

| Project | What I built | What you can verify |
| --- | --- | --- |
| **[ViLok](https://github.com/sazid63/ViLok)** | An English-first, security-minded programming language written in Rust, with a terminal interpreter, checker, examples, WASM playground and experimental editor integration. | [Main snapshot (365 commits)](https://github.com/sazid63/ViLok/commit/1f69977ed31c9bb9c17cc0849c9821dad6e3e4c2); [115 merged PRs across the project](https://github.com/sazid63/ViLok/pulls?q=is%3Apr+is%3Amerged), [Windows, macOS and Linux CI passed](https://github.com/sazid63/ViLok/actions/runs/52360674937). Bounded lists and exact decimals integrated; [six additional experimental syntax PRs](https://github.com/sazid63/ViLok/pulls?q=is%3Apr+is%3Amerged+draft) merged, but syntax decisions and a stable release are still pending. No real file, network or shell access enabled. |
| **[AI Security Models](https://github.com/sazid63/ai-security-models)** | Two defensive classifiers, model cards, reproducible evaluations and Rust tools for AI text triage and network-flow risk scoring. | [Prompt Injection Detector v3](https://huggingface.co/sazid63/prompt-injection-detector): 87.2% recall on held-out attack emails (text-hash split), 8.9% benign NotInject false positives. [FlowRisk v2](https://huggingface.co/sazid63/flowrisk-ids): 68.3% recall / 1.40% false positives on novel UNSW-NB15 flows in its Argus profile; weak transfer to unseen networks disclosed. [Illustrated research report](https://huggingface.co/sazid63/prompt-injection-detector/blob/main/reports/2026-12-26/research-report.md) separates released models from new experimental results. |
| **[Chatbot Policy Lab](https://github.com/sazid63/chatbot-policy-lab)** | A FAQ router proposes a public topic; a separate policy decides whether evidence can be read. | [34 tests passed](https://github.com/sazid63/chatbot-policy-lab/actions/runs/50579175990). On [13 held-out synthetic questions](https://github.com/sazid63/chatbot-policy-lab/blob/4049887b78bcae7e3752e28477131afa950c1da3/results/router_evaluation.json), 6 routed correctly and 7 abstained, including 3 valid questions. |
| **[Model Intake Scanner](https://github.com/sazid63/model-intake-scanner)** | Inspects model artifacts without loading weights or executing model code. | [28 tests passed](https://github.com/sazid63/model-intake-scanner/actions/runs/50579232080). [29 files across 3 pinned Hugging Face revisions](https://github.com/sazid63/model-intake-scanner/blob/e1a6e9348c5065efa0bc8ebb7830bbdbd9c26603/results/hf-artifact-scan-kaggle-v4.json) matched their published hashes in a separate Kaggle run. |
| **[Restricted Task Agent](https://github.com/sazid63/restricted-task-agent)** | A fixed set of permitted actions with an independent audit checker. | [32 tests passed](https://github.com/sazid63/restricted-task-agent/actions/runs/50579317883). Of [16 typed policy cases](https://github.com/sazid63/restricted-task-agent/blob/81e402e2c2cde60e82944270e979f03319f68e56/evidence/summary.json), 12 were denied and none of those reached the task adapter. |
| **[NIDS Mini](https://aibuildproject.vercel.app/)** | A teaching project that walks through building a small network intrusion detector in Python. | [6 guided sections](https://github.com/sazid63/NIDS-Mini-Create-Your-Own-AI#what-the-guide-teaches), from preparing the data to exporting the model to ONNX. |
| **[HomeSIEM demo](https://github.com/sazid63/HomeSIEM/tree/e05ea1d134c5f285d9dfb8b814e7b174113b7ae8)** | A terminal dashboard for security triage, using synthetic network data. | Reran all [4 privacy tests](https://github.com/sazid63/HomeSIEM/blob/e05ea1d134c5f285d9dfb8b814e7b174113b7ae8/tests/test_public_export.py) on the pinned 14-file demo export. All passed; this is not a live deployment. |
| **[GGA development benchmark](https://github.com/sazid63/gga-benchmark-backup/tree/8bc0040959e2dd5932211f64b98dec4744115362)** | Saved raw traces from early gameplay-agent experiments. | [26 recorded trials across 5 synthetic games](https://github.com/sazid63/gga-benchmark-backup/tree/8bc0040959e2dd5932211f64b98dec4744115362), with seeds, scores, and action latencies. Not Kaggle leaderboard results. |
| **[Symcalc](https://github.com/sazid63/Symcalc)** | A symbolic calculus solver with web and desktop interfaces. | [21 selectable operations across 4 groups](https://github.com/sazid63/Symcalc/blob/f53bc3424a7f95c651f48a86f000342e609bca1e/main.py#L50-L344), including integration, ODEs, and Laplace transforms. |

## Selected projects

| Project | What it does |
| --- | --- |
| **[OSINT Workstation](https://github.com/sazid63/OSINT-Workstation)** | A local-first Windows investigation toolkit that combines SearXNG, SpiderFoot, and a workflow for turning collection results into graphs and reports. |
| **[Honeypot](https://github.com/sazid63/Honeypot)** | A Rust project for collecting and monitoring activity in a deception environment. |
| **[KaliDesk](https://github.com/sazid63/KaliDesk)** | A Windows desktop workbench that runs selected Linux security tools in WSL2. |
| **[OpenCode Shield](https://github.com/sazid63/Opencode-Shield)** | A curated set of MCP integrations, guardrail plugins, and review skills for security-minded AI development, with attribution to upstream projects. |

Also built: a [Copiale cipher CLI](https://github.com/sazid63/Copiale-Translator), and [HandOfGOD](https://handofgod.vercel.app/), a short pixel-art game.

## Defensive security labs

- **What does a home security dashboard actually show?** [See the HomeSIEM demo screen](https://github.com/sazid63/HomeSIEM/blob/e05ea1d134c5f285d9dfb8b814e7b174113b7ae8/docs/homesiem-demo.png). The events are synthetic; the [privacy tests](https://github.com/sazid63/HomeSIEM/blob/e05ea1d134c5f285d9dfb8b814e7b174113b7ae8/tests/test_public_export.py) show what stays out of the public demo.
- **What does a decoy service record?** [Honeypot](https://github.com/sazid63/Honeypot) is a low-interaction Rust sensor that writes connection attempts to JSONL. The [threat model](https://github.com/sazid63/Honeypot/blob/105608891007d8200af3b072e517f64e70317f8b/docs/THREAT-MODEL.md) explains its limits.

## Upstream contributions

### Merged upstream

- **Docker — Docker Agent:** Merged [a runtime fix that prevents duplicate prompts on retry](https://github.com/docker/docker-agent/pull/5171).
- **Intel · dokimi:** Two merged fixes for [repository task symlink handling](https://github.com/intel/dokimi/pull/1610) and [task JSON path handling](https://github.com/intel/dokimi/pull/1611).
- **Meta · React · Yoga:** Two merged C++ fixes to [preserve shared child ownership](https://github.com/react/yoga/pull/2202) and [reset only owned children](https://github.com/react/yoga/pull/2203).
- **Posit · Pointblank:** Merged [paired numeric change summaries for matched table rows](https://github.com/posit-dev/pointblank/pull/690).
- **Aegis:** Merged [a correction to the policy templates](https://github.com/Acacian/aegis/pull/41).
- **pkgxray:** Merged [a first-run guide for Cursor users](https://github.com/adamsjack711-ux/pkgxray/pull/137).

### Proposed upstream changes (open)

- **Microsoft · Windows Terminal and WinGet:** [fix stale scrollback rendering](https://github.com/microsoft/terminal/pull/21055) and [add a timeout for stalled downloads](https://github.com/microsoft/winget-cli/pull/6731).
- **Meta Research · MeshFlow:** [fix topology padding for small meshes](https://github.com/facebookresearch/meshflow/pull/23).

### Hugging Face contributions (open proposals)

Six independently measured or tested changes submitted on Dec 26, 2026:

- **Sentence Transformers:** [revision-pinned SHA-256 integrity manifest for MiniLM](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/discussions/170) (10 public files verified).
- **OpenAI Whisper:** [correct Turbo translation guidance](https://huggingface.co/openai/whisper-large-v3-turbo/discussions/94).
- **Qwen:** [align Qwen3 Embedding tokenizer truncation with its documented context](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B/discussions/67) (synthetic tokenizer regression check).
- **Center for AI Safety / MMLU:** [document auxiliary training schema and answer encoding](https://huggingface.co/datasets/cais/mmlu/discussions/37).
- **Hugging Face H4:** [UltraChat split documentation and 515,311-row prompt-ID overlap audit](https://huggingface.co/datasets/HuggingFaceH4/ultrachat_200k/discussions/9).
- **Hugging Face TB:** [fix Smol Training Playbook stale export selection](https://huggingface.co/spaces/HuggingFaceTB/smol-training-playbook/discussions/17) (4 subprocess tests passed).

## Forks and work in progress

I use forks to develop and test proposed upstream changes. My [Ansible Lint](https://github.com/sazid63/ansible-lint), [Windows Terminal](https://github.com/sazid63/terminal), and [Docker Agent](https://github.com/sazid63/docker-agent) forks are working copies, not original projects or evidence that a change has shipped upstream.

## Selected coursework

- **Kaggle:** [Pandas](https://www.kaggle.com/learn/certification/sajidhossain004/pandas), [Time Series](https://www.kaggle.com/learn/certification/sajidhossain004/time-series), and [Geospatial Analysis](https://www.kaggle.com/learn/certification/sajidhossain004/geospatial-analysis).
- **DataCamp:** Course completion in [Working with the OpenAI API](https://www.datacamp.com/completed/statement-of-accomplishment/course/55bedee85dfcbfa714c39a9183a9bd36982c894e) and [Introduction to Data Security](https://www.datacamp.com/completed/statement-of-accomplishment/course/601e762e209a1eb18648f4eb3475f0a3930b2455).

**Professional development:** OPSWAT Academy [Introduction to Critical Infrastructure Protection](https://learn.opswatacademy.com/certificate/IyG2CqICMw/credential) badge.

## What I work with

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Rust-003000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/WSL2-4D4D4D?style=flat-square&logo=windows-terminal&logoColor=white" alt="WSL2" />
<img src="https://img.shields.io/badge/MCP-555555?style=flat-square&logo=protocols.io&logoColor=white" alt="Model Context Protocol" />
</p>

## GitHub activity

<div align="center">

<table>
  <tr>
    <td valign="top" width="50%" align="center"><a href="https://github.com/sazid63?tab=repositories"><img src="./assets/github-verified-stats.svg" width="415" alt="GitHub statistics: 91 stars, 23 public non-fork repos, 170 public PRs, 130 merged public PRs, 102 public issues" /></a></td>
    <td valign="top" width="50%" align="center">
      <strong>Merged upstream</strong><br/>
      <a href="https://github.com/docker/docker-agent/pull/5171">Docker Agent</a> &middot;
      <a href="https://github.com/react/yoga/pulls?q=is%3Apr+is%3Amerged+author%3Asazid63">React Yoga</a> &middot;
      <a href="https://github.com/intel/dokimi/pulls?q=is%3Apr+is%3Amerged+author%3Asazid63">Intel dokimi</a> &middot;
      <a href="https://github.com/posit-dev/pointblank/pull/690">Pointblank</a>
      <br/><br/>
      <a href="https://github.com/sazid63#year-link-2026"><img src="./assets/github-verified-streak.svg" width="415" alt="GitHub calendar: 2,164 recorded contributions in the past year; current streak 10 days; longest streak 16 days" /></a>
    </td>
  </tr>
</table>

<sub>Verified Dec 29, 2026 · <a href="https://github.com/search?q=is%3Apr+is%3Apublic+author%3Asazid63&amp;type=pullrequests">Public PRs</a> · <a href="https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Asazid63&amp;type=pullrequests">Merged public PRs</a> include personal and upstream repositories.</sub>

<h3>Repository languages</h3>
<p align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sazid63&amp;theme=github_dark&amp;v=20261229" alt="Languages by repository count" />
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=sazid63&amp;theme=github_dark&amp;v=20261229" alt="Languages by commit count" />
</p>

<h3>Contribution activity</h3>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sazid63/sazid63/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sazid63/sazid63/output/github-snake.svg" />
  <img src="https://raw.githubusercontent.com/sazid63/sazid63/output/github-snake-dark.svg" width="100%" alt="Animated snake moving through the GitHub contribution calendar" />
</picture>

</div>

## Writing

A few recent publications on Medium, *Towards AI*, Substack and Hugging Face:

- [When security classifiers leave the lab: two models, two hard lessons](https://huggingface.co/sazid63/prompt-injection-detector/blob/main/reports/2026-12-26/research-report.md) (illustrated research report)
- [My prompt injection detector scored 97%. Then I gave it data it had never seen.](https://sazid63.substack.com/p/my-prompt-injection-detector-scored)
- [Help me build ViLok: a programming language for people who don't know how to code](https://sazid63.substack.com/p/help-me-build-vilok-a-programming)
- [Your AI Coding Agent Needs a Security Harness](https://pub.towardsai.net/your-ai-coding-agent-needs-a-security-harness-5d8a6ebf7fad)
- [October 2026: The Month AI Went Wild](https://pub.towardsai.net/october-2026-the-month-ai-went-wild-and-the-internet-became-the-new-wild-west-304cb7f71383)
- [Inside Moltbook: What a Social Network for AI Agents Really Tells Us](https://pub.towardsai.net/inside-moltbook-what-a-social-network-for-ai-agents-really-tells-us-00beea633946)

## Find me

- **Professional:** [LinkedIn](https://www.linkedin.com/in/sajid-hossain-386149236/)
- **Writing:** [Medium](https://medium.com/@sajidhossain04), [Substack](https://substack.com/@sazid63)
- **Portfolio:** [sazid63.netlify.app](https://sazid63.netlify.app)
- **AI work:** [Hugging Face](https://huggingface.co/sazid63), [Kaggle](https://www.kaggle.com/sajidhossain004)

<sub>Security work is intended for authorized testing, research and education.</sub>
