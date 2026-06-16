# operations-research — an Agent Skill for OR & optimization

A [Claude Agent Skill](https://docs.claude.com) that helps Claude work like a trained
operations-research practitioner across three modes:

- **Solve** (primary) — turn a real-world decision problem into a precise mathematical
  model, solve it in Python, and interpret the result (including sensitivity/duality).
- **Explain** — answer questions about OR theory and algorithms.
- **Tutor** — teach OR concepts step by step.

It covers linear and integer programming, network flows, scheduling/combinatorial
models, nonlinear programming, and the stochastic side (queueing, simulation, inventory,
Markov chains/MDPs, decision analysis), and solves with PuLP, Pyomo, SciPy, OR-Tools, or
NetworkX — picking the right tool per problem and falling back gracefully when a solver
isn't installed.

## What's inside

```
operations-research/
├── SKILL.md                        # orchestrator: mode detection + the solve workflow
├── references/
│   ├── problem-taxonomy.md         # classify a problem → model class → tool → source
│   ├── formulation-patterns.md     # the modeling toolkit (logic, big-M, linearization)
│   ├── solver-guide.md             # PuLP/Pyomo/SciPy/OR-Tools/NetworkX code + fallback
│   ├── network-models.md           # transport/assignment/shortest-path/flow
│   ├── duality-sensitivity.md      # shadow prices, reduced costs, ranging
│   ├── beyond-lp.md                # IP, dynamic programming, NLP, game theory
│   ├── stochastic-models.md        # queueing, simulation, inventory, Markov/MDP, decisions
│   ├── worked-examples.md          # end-to-end solved problems (the output template)
│   └── book-map.md                 # topic → textbook → chapter navigation
└── scripts/
    └── pulp_report.py              # clean status/objective/duals report for PuLP solves
```

## Install

This is a standard Agent Skill. You can either:

- distribute the packaged **`operations-research.skill`** file (it's a zip of the
  folder), or
- place the **`operations-research/`** directory where your Claude surface loads skills.

See Anthropic's Agent Skills documentation for the current install path on your surface
(Claude Code, the API, or the Claude apps).

## Solver dependencies

`scipy` and `networkx` are all you strictly need — the skill always falls back to these.
For the full toolset:

```bash
pip install pulp pyomo ortools          # optional; scipy + networkx cover the basics
```

## Bring your own books

This repo intentionally **does not include any textbooks.** The references distill
concepts in original wording, and `references/book-map.md` points to chapters so you can
read the authoritative treatment in **your own copies**. Please don't add copyrighted
PDFs to the repo.

The skill draws on these texts (credited as further reading, not reproduced):

- H. P. Williams — *Model Building in Mathematical Programming*
- Bertsimas & Tsitsiklis — *Introduction to Linear Optimization*
- Bazaraa, Jarvis & Sherali — *Linear Programming and Network Flows*
- Hillier & Lieberman — *Introduction to Operations Research*
- Taha — *Operations Research: An Introduction*
- Winston — *Operations Research: Applications and Algorithms*
- Vajda — *Practical Python AI Projects* (Google OR-Tools)
- Bynum et al. — *Pyomo: Optimization Modeling in Python*

## License

The skill content in this repo is released under the MIT License (see `LICENSE`). The
textbooks above are the property of their respective authors and publishers and are not
included or redistributed here.
