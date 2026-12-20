<div align="center">

<img src="./assets/header.svg" width="100%" alt="Sajid Hossain — practical security tooling, OSINT and automation" />

<br/>

<a href="https://sazid63.netlify.app">Portfolio</a> &nbsp;·&nbsp;
<a href="https://www.linkedin.com/in/sajid-hossain-386149236/">LinkedIn</a> &nbsp;·&nbsp;
<a href="https://medium.com/@sajidhossain04">Medium</a> &nbsp;·&nbsp;
<a href="https://huggingface.co/sazid63">Hugging Face</a>

</div>

## About

Sajid Hossain builds defensive AI and security tools and makes the results easy for others to reproduce. His recent work focuses on model intake, permissions for AI agents, and keeping verification checks alongside the code. Kalidesk and ArchResidenceBD are his Flagship products.

**Currently building:** Developing reproducible checks for AI tools that read documents, load model artifacts, or take actions. He documents what the tests cover, what passed, and what remains untested.

<img src="./assets/terminal.svg" width="100%" alt="Animated terminal showing a short introduction and selected public projects" />

## Proof of work

**[60 tests passed](https://github.com/sazid63/chatbot-policy-lab/blob/main/PORTFOLIO.md)** across three defensive AI security projects. The same test suite ran on Windows, GitHub Actions, and Kaggle. **[Outstanding Pr merges](#upstream-contributions)** across Meta, Intel, Docker, Microsoft and many Reputed Repositories.

| Project | What I built | What you can verify |
| --- | --- | --- |
| **[Chatbot Policy Lab](https://github.com/sazid63/chatbot-policy-lab)** | A small FAQ router that suggests a public topic. A separate policy decides whether the chatbot may read the source. | [21 tests and 13 held-out synthetic questions](https://github.com/sazid63/chatbot-policy-lab/blob/c6a8b54dca0dc814e4add1d506ae4fc2ace94539/results/router_evaluation.json): 6 correctly routed, 7 abstentions, including 3 missed valid questions. |
| **[Model Intake Scanner](https://github.com/sazid63/model-intake-scanner)** | A review tool that compares two Hugging Face inventories for a pinned revision without loading weights. | [56 file listings across 3 public model revisions](https://github.com/sazid63/model-intake-scanner/blob/1ad869dce10bcdcea6c675c4280f71f656728979/results/public-hf-benchmark.json). All went to manual review. |
| **[Restricted Task Agent](https://github.com/sazid63/restricted-task-agent)** | A fixed set of actions with an independent checker for the resulting audit records. | [16 synthetic cases](https://github.com/sazid63/restricted-task-agent/blob/227a66d03bd1878f77442527291a3fb3ea641aee/evidence/summary.json): 4 allowed, 12 denied, and zero task calls from the denied cases. |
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

## Upstream contributions

### Merged upstream

- **Docker — Docker Agent:** Merged [a runtime fix that prevents duplicate prompts on retry](https://github.com/docker/docker-agent/pull/5171).
- **Intel · dokimi:** Two merged fixes for [repository task symlink handling](https://github.com/intel/dokimi/pull/1610) and [task JSON path handling](https://github.com/intel/dokimi/pull/1611).
- **Meta · React · Yoga:** Two merged C++ fixes to [preserve shared child ownership](https://github.com/react/yoga/pull/2202) and [reset only owned children](https://github.com/react/yoga/pull/2203).
- **Aegis:** Merged [a correction to the policy templates](https://github.com/Acacian/aegis/pull/41).
- **pkgxray:** Merged [a first-run guide for Cursor users](https://github.com/adamsjack711-ux/pkgxray/pull/137).

### Proposed upstream changes (open)

- **Microsoft · Windows Terminal and WinGet:** [fix stale scrollback rendering](https://github.com/microsoft/terminal/pull/21055) and [add a timeout for stalled downloads](https://github.com/microsoft/winget-cli/pull/6731).
- **Meta Research · MeshFlow:** [fix topology padding for small meshes](https://github.com/facebookresearch/meshflow/pull/23).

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
    <td valign="top" width="50%" align="center"><img src="https://github-stats-extended.vercel.app/api?username=sazid63&show_icons=true&hide_rank=true&bg_color=0D1117&title_color=E6EDF3&text_color=9CA3AF&icon_color=58A6FF&border_color=30363D" width="415" alt="GitHub statistics: commits, stars, pull requests and issues" /></td>
    <td valign="top" width="50%" align="center">
      <strong>Merged upstream</strong><br/>
      <a href="https://github.com/docker/docker-agent/pull/5171">Docker Agent</a> &middot;
      <a href="https://github.com/react/yoga/pulls?q=is%3Apr+is%3Amerged+author%3Asazid63">React Yoga</a> &middot;
      <a href="https://github.com/intel/dokimi/pulls?q=is%3Apr+is%3Amerged+author%3Asazid63">Intel dokimi</a>
      <br/><br/>
      <img src="https://streak-stats.demolab.com?user=sazid63&background=0D1117&border=30363D&stroke=30363D&ring=58A6FF&fire=58A6FF&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=58A6FF&sideLabels=9CA3AF&dates=9CA3AF" width="415" alt="GitHub contribution streak" />
    </td>
  </tr>
</table>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sazid63/sazid63/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sazid63/sazid63/output/github-snake.svg" />
  <img src="https://raw.githubusercontent.com/sazid63/sazid63/output/github-snake-dark.svg" width="100%" alt="Animated snake moving through the GitHub contribution calendar" />
</picture>

</div>

## Writing

A few recent articles published on Medium and *Towards AI*:

- [Your AI Coding Agent Needs a Security Harness](https://pub.towardsai.net/your-ai-coding-agent-needs-a-security-harness-5d8a6ebf7fad)
- [October 2026: The Month AI Went Wild](https://pub.towardsai.net/october-2026-the-month-ai-went-wild-and-the-internet-became-the-new-wild-west-304cb7f71383)
- [Inside Moltbook: What a Social Network for AI Agents Really Tells Us](https://pub.towardsai.net/inside-moltbook-what-a-social-network-for-ai-agents-really-tells-us-00beea633946)

## Find me

<table>\n<tbody>\n  <tr>\n    <td><a href="https://www.linkedin.com/in/sajid-hossain-386149236/">LinkedIn</a></td>\n    <td><a href="https://sazid63.netlify.app">sazid63.netlify.app</a></td>\n  </tr>\n  <tr>\n    <td><a href="https://medium.com/@sajidhossain04">Medium</a></td>\n    <td><a href="https://huggingface.co/sazid63">Hugging Face</a></td>\n  </tr>\n  <tr>\n    <td><a href="https://substack.com/@sazid63">Substack</a></td>\n    <td><a href="https://www.kaggle.com/sajidhossain004">Kaggle</a></td>\n  </tr>\n</tbody>\n</table>\n
<sub>Security work is intended for authorized testing, research and education.</sub>
