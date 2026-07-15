# whoami

ML + Go, junior. SE student at VSU (Voronezh).

Almost all my working time goes into building alongside a local model on my own GPU rig — and I like it that way. Vibecoding isn't a buzzword for me, it's the daily process: I write most of my code together with the model.

I want to grow in ML first — training, inference, everything around LLMs. In parallel I like designing backend systems; Go is my main backend language and I'm happy staying with it. I like engineering work and building things with my hands: rigs, benches, soldering.

## Projects

### Home LLM rig + qwen-dev-toolkit — main focus
Built my own GPU rig — 2× Tesla V100 carrying the model locally — and tuned `qwen 3.6-27B` inference to a comfortable speed and quality for daily work. The idea: an independent dev assistant like Claude Code — no token limits, no external dependencies. Build writeup on Habr: [habr.com/ru/articles/1049052](https://habr.com/ru/articles/1049052).

Hardware is only half the job. A local model has ~100k context: on a big project it overflows, history gets compressed with losses, the model loses the plan, and the build falls apart halfway. So I wrote **[qwen-dev-toolkit](https://github.com/milka713/qwen-dev-toolkit)** — an open extension for qwen-code: skills, subagents and hooks. The model works as an architect and hands tasks to one-shot subagents, so its own context stays small while the plan and progress live in a file and survive any compaction. Plus safety rails: block committing secrets, protect `main` from accidental pushes, cap parallel agents for weak hardware. Cross-platform installer, tests, docs in two languages.

Result: my home qwen got noticeably more capable — it used to handle only small edits, now it finishes big multi-step builds.

### News aggregator with personal topic branches
A service that sorts an incoming news stream into feeds you define yourself. Building it now.

### ML for a cucumber-sorting delta robot
Estimating cucumber weight and rough size on a conveyor from depth images. Trained a model on ResNet, prepared it for deployment.

### Site deploy & ops
Deploy and administration of a small site on a rented VPS: server setup, updates, incident handling. Still maintaining it.

### Hardware pet projects
- Snore detector on raspberry pi — a net recognizes snoring by sound and clicks a power relay.
- Soda-can cooler on Peltier elements.

## Stack
- **Go** — main language. **Python** — for ML; Java and C++ when needed.
- **ML:** PyTorch, computer vision (ResNet), depth images, data prep.
- **LLM:** local inference (llama.cpp), setting up coding agents and the harness around them — skills, subagents, hooks. RAG and vector DBs.
- **DevOps:** administering Linux servers — my GPU rig and rented VPS: ssh, environment setup, deploy, monitoring and crash triage, git.

## Education
VSU, Faculty of Computer Sciences, Software Engineering — 3rd year, 2023–present.

---
Voronezh · [Русская версия](README.ru.md) · milka.work@icloud.com
