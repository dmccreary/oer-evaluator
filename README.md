# OER Evaluator

[![MkDocs](https://img.shields.io/badge/Made%20with-MkDocs-526CFE?logo=materialformkdocs)](https://www.mkdocs.org/)
[![Material for MkDocs](https://img.shields.io/badge/Material%20for%20MkDocs-526CFE?logo=materialformkdocs)](https://squidfunk.github.io/mkdocs-material/)
[![Zensical](https://img.shields.io/badge/Also%20builds%20with-Zensical-1a1a2e)](https://zensical.org)
[![GitHub Pages](https://img.shields.io/badge/View%20on-GitHub%20Pages-blue?logo=github)](https://dmccreary.github.io/oer-evaluator/)
[![Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-DA7857?logo=anthropic)](https://claude.ai/code)
[![Claude Skills](https://img.shields.io/badge/Uses-Claude%20Skills-DA7857?logo=anthropic)](https://github.com/dmccreary/ibook-skills)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## View the Live Site

Visit the interactive textbook at: [https://dmccreary.github.io/oer-evaluator/](https://dmccreary.github.io/oer-evaluator/)

## Overview

Objective steps for evaluating open educational resources (OER).  A focus on manual A/B testing with students as AI skills for automated assessments of OER textbooks.

This is an interactive, AI-assisted intelligent textbook built with MkDocs and the Material theme, which also builds with [Zensical](https://zensical.org/), the Rust-based successor to MkDocs from the same team. It is organized around a learning graph of **351 concepts** with explicit prerequisite dependencies, so that no chapter relies on a concept that has not yet been introduced. Content is organized into **19 chapters** and uses Bloom's Taxonomy (2001 revision) to target learning outcomes from remembering through creating.

The book includes **52 interactive MicroSims**, **7 illustrated stories**, a glossary of 365 terms, 103 FAQ entries and 190 quiz questions. Chapters average a Flesch-Kincaid reading level of grade 7.8. Whether you are a student, an educator, or a self-learner, everything runs directly in your browser.

## Site Status and Metrics

| Metric | Count |
|--------|-------|
| Concepts in Learning Graph | 351 |
| Chapters | 19 |
| MicroSims | 52 |
| Stories | 7 |
| Glossary Terms | 365 |
| FAQ Questions | 103 |
| Quiz Questions | 190 |
| References | 191 |
| Diagrams | 150 |
| Equations | 1 |
| Total Words | 427,027 |
| Links | 1,466 |
| Equivalent Pages | 1,771 |
| Average Reading Level (Flesch-Kincaid) | Grade 7.8 |

**Development Stage:** Not specified

Per-chapter counts and reading levels are in [Chapter Metrics](https://dmccreary.github.io/oer-evaluator/learning-graph/chapter-metrics/).

Metrics are generated from `docs/learning-graph/book-metrics.json`.

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/dmccreary/oer-evaluator.git
cd oer-evaluator
```

### Install Dependencies

```bash
pip install mkdocs mkdocs-material   # the established builder
pip install zensical                 # the new one
```

### Build and Serve Locally

```bash
mkdocs build
mkdocs serve

# or, with Zensical:
zensical build -s
zensical serve
```

Open your browser to `http://localhost:8000`.

### Deploy to GitHub Pages

This site deploys automatically via GitHub Actions
(`.github/workflows/docs.yml`), which builds with
[Zensical](https://github.com/zensical/zensical) and publishes to GitHub
Pages on every push to `main`. `mkdocs gh-deploy` is no longer used.

## Repository Structure

```
oer-evaluator/
├── docs/                          # MkDocs documentation source
│   ├── chapters/                  # Chapter content (index.md per chapter)
│   ├── sims/                      # Interactive MicroSims (main.html, script.js, index.md)
│   ├── stories/                   # Illustrated graphic-novel stories
│   ├── workshops/                 # Workshop agendas and templates
│   ├── learning-graph/            # Learning graph CSV/JSON and quality reports
│   │   ├── learning-graph.csv     # Concept dependencies
│   │   ├── learning-graph.json    # vis-network format
│   │   ├── book-metrics.json      # Canonical book metrics
│   │   └── chapter-metrics.md     # Per-chapter counts and reading level
│   ├── glossary.md                # ISO 11179-style definitions
│   └── faq.md                     # Frequently asked questions
├── mkdocs.yml                     # MkDocs configuration
└── README.md                      # This file
```

## Reporting Issues

Found a bug, typo, or have a suggestion? Please report it at [GitHub Issues](https://github.com/dmccreary/oer-evaluator/issues).

Include a description of the problem, steps to reproduce, expected vs. actual behavior, and browser details for MicroSim problems.

## License

This work is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

- **Attribution** — Give appropriate credit with a link to the original
- **NonCommercial** — No commercial use without permission
- **ShareAlike** — Distribute contributions under the same license

## Acknowledgements

- **[MkDocs](https://www.mkdocs.org/)** and **[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)** - Static site generator and theme
- **[Zensical](https://zensical.org)** — the Rust-based successor to MkDocs, built by the Material for MkDocs team, which this project also builds with
- **[vis-network](https://visjs.org/)** - Learning graph visualization
- **[Claude AI](https://claude.ai)** by Anthropic - AI-assisted content generation
- **[GitHub Pages](https://pages.github.com/)** - Free hosting

## Contact

**Dan McCreary**

- LinkedIn: [linkedin.com/in/danmccreary](https://www.linkedin.com/in/danmccreary/)
- GitHub: [@dmccreary](https://github.com/dmccreary)

Questions or suggestions? Connect on LinkedIn or open an issue on [GitHub](https://github.com/dmccreary/oer-evaluator/issues).
