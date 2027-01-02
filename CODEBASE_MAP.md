# CODEBASE MAP — OPS Website
*Generated: 2027-01-02 02:35*

> AI navigation index. Run `python ~/.claude/tools/map_project.py` to regenerate.

## Overview
The official company website for **Optimal Pipeline Solutions** — a static, single-page site hosted on GitHub Pages.

## Entry Points
- `scripts\disable_golf.py` — Close out the golf/putting contest: set enabled=false in golf-config.json and push.
- `scripts\sync_golf.py`

## Directory Structure
```
OPS Website/
├── .agents
│   └── skills
├── .claude
│   ├── skills
│   └── launch.json
├── .github
│   └── workflows
│       └── golf-sync.yml
├── css
│   └── styles.css
├── graphify-out
│   ├── 2026-07-25
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-07-26
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-07-27
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-07-28
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-07-29
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-07-30
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-07-31
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-01
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-02
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-03
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-04
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-05
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-06
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-07
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-09
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-10
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-11
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-12
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-13
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-14
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-15
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-16
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-17
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-18
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-19
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-21
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-22
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-23
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-25
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-26
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-27
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-28
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-29
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-30
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-08-31
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-01
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-03
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-04
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-05
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-06
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-07
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-08
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-09
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-10
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-11
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-12
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-13
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-14
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-15
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-16
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-17
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-18
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-19
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-20
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-21
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-22
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-23
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-24
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-25
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-26
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-27
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-28
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-29
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-09-30
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-01
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-02
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-03
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-04
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-05
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-06
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-07
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-08
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-09
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-10
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-11
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-12
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-13
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-14
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-15
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-16
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-17
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-18
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-19
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-20
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-22
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-23
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-24
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-25
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-26
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-27
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-28
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-29
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-30
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-10-31
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-01
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-02
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-04
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-05
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-06
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-07
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-08
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-09
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-11
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-12
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-13
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-14
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-15
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-16
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-17
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-18
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-19
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-20
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-21
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-22
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-23
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-25
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-26
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-27
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-28
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-29
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-11-30
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-01
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-02
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-03
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-04
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-06
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-07
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-09
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-10
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-11
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-12
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-13
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-14
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-15
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-17
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-18
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-19
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-20
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-21
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-22
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-23
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-24
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-25
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-26
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-27
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-28
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-29
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-30
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2026-12-31
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2027-01-01
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── 2027-01-02
│   │   ├── .graphify_labels.json
│   │   ├── graph.json
│   │   ├── GRAPH_REPORT.md
│   │   └── manifest.json
│   ├── cache
│   │   ├── ast
│   │   │   └── v0.9.92-s17-g97e5a2916848
│   │   │       ├── 00a2440f26b0a358411c9c89abfaa293a8c8eea5bf4004542f0c1ee2a4b7ab1f.json
│   │   │       ├── 0159334a3729f3727aec45516fa25d007c3b4257a5a8dafb1f7f342e62e19a89.json
│   │   │       ├── 01cd11e1fa9c5801f076e815e44a60a102cbbc0699e7d8535389059e2293237c.json
│   │   │       ├── 03d2287c420648aaa4d0b2c25a2c7daadf89c0538553a540633d03f6ad547c81.json
│   │   │       ├── 05d62e572dad1c0df398f26ded74a0dfd4fdc89acf005ab3e3dd12f536439c2a.json
│   │   │       ├── 0d59165cee441df4bc035b32aef86b095e5422c62b37dac59825b06f58eee4de.json
│   │   │       ├── 0d68243e72288c6a398875e282c618778a3152468c723800feff46c153410337.json
│   │   │       ├── 0f9cef5005b7516cf525e109c4a44741d0122c1b134602bbfcbcb0ed7b419da5.json
│   │   │       ├── 1288ecdc843bf3fffbe0bab22d0023426460c902fcf0a473eca982a28615c576.json
│   │   │       ├── 13974f33ed9667398644ad6b9e4127f6729551fe6705074af99d6f2a99922506.json
│   │   │       ├── 153f7507646b3c6e02fdc6e045a5245efe581a067017c28438ff34c7929ebdfc.json
│   │   │       ├── 16e75554dd98cedcce7c5910e2ac0ca901b12c46f0345607d03920e01f621464.json
│   │   │       ├── 1a18f49573a5fb831b86ad1f8ac5e728827a5924bfdecabdb385016fa6202fce.json
│   │   │       ├── 1a2a8a7ea07fff85da65b10f8d90376612b38ad4f98996ea1cb0c6d2b71c5dee.json
│   │   │       ├── 1a66e65c4b95ed41bb374ad04fda7c9ea9cb7f86d41c8cfbe2361732c0af8cf2.json
│   │   │       ├── 1b30138b7d74ddb918b66842ecf4ee1fa3156ef5765e74551a5efa1d017aa35f.json
│   │   │       ├── 1b84b69aa3397902e505dbe2ac7b0394e33ae50a5ec759140831f1946fc33842.json
│   │   │       ├── 1da8a499dc0886988ab31f0d65915c531e3847e7e089d0c47395e2c1323b7904.json
│   │   │       ├── 1eff2bac189f92845bea42579fce36faadd4cacb5b4596061ad159ca60614f0c.json
│   │   │       ├── 1f25024f00d65a603458914d50000492defc6ff5fd847afeb2006545d09d95bf.json
│   │   │       ├── 1fb29ebb868a655a64a141b8c0964ab0c3c0c82fa8bd987794245da9dc3f761e.json
│   │   │       ├── 1fc56e3587b075d62f01a99cfa542deb93690b7ce70548c426fa08285591d881.json
│   │   │       ├── 222d00e31af0da90a4bef61bc6b7c04a7704963c7a39a099ab54cfc09f74389b.json
│   │   │       ├── 2479a4dc48a0d274bdcf1322ef5b0af39ce473623f2be2161cae7e0f2d45b3ee.json
│   │   │       ├── 24a5e1ed16f44c5a5e404a80754a74dc57d8a1c00fdbe96c28f8127df2a3320a.json
│   │   │       ├── 27bc955c1b7742f1c9295398cedb614b06c7fd166d962ad7ffe177a68df9f1ea.json
│   │   │       ├── 2834e479c7de626431414d239b1a536c649465c03cde0d3840003e1d8d2dc37b.json
│   │   │       ├── 28412aff820aa05808ae429e30a210fed76b111682905ea5a4ed1711ad59e115.json
│   │   │       ├── 2996b8d2be2093c1cb5005b8ef8977ed805e78c83db105035914335abbe19d32.json
│   │   │       ├── 29f8090ea4c157e4b3f0937c1557d2f3ded79a7cff952cf435a126d0b69139ad.json
│   │   │       ├── 2a24273a5532383bcce06393f67c32ad7233a55d577a79e609338f8f534fd777.json
│   │   │       ├── 2b5c4bf2b790410a8c88ef4d8f68ef50d8f15f7e39855fe4c38d780021b1ba52.json
│   │   │       ├── 2c911b4ad175900360737323072dc1d8498b64b94614cda2bb9ea78c21c27404.json
│   │   │       ├── 2e89d8a200b95c73c65d61e67e7f813bb3271dd882a878137e69ce543b19e7f4.json
│   │   │       ├── 2ec7f0c62ddea253dcf3944668e1de491311c8cc9eb576967fce0cffc21d3848.json
│   │   │       ├── 2f2649b14b2913dba2840c87e397b21201ce2bd4da28833da8e81aa4745c5aef.json
│   │   │       ├── 2f6a2b945efe4609cc42a707c1a54bae04920e497d647592837ecb998fac1fad.json
│   │   │       ├── 31cb6bb64453673fdeb13f7136ea3efc733a5cff36c55798d10cb2076f98c108.json
│   │   │       ├── 3438e5bdb61b136f9290afa78ad2011e51914e20be953d28f616273879184fcb.json
│   │   │       ├── 39863969f29f71cec7fdd73e75fae1437e3ace899c29a719d0e2f76892da1f34.json
│   │   │       ├── 3b06db66f61be2e59564c5ea81b2024939712906bf6d14937daa3364de42eea3.json
│   │   │       ├── 3edc723a953c6ed565a50065c89379777cf11825fdd2b08805d98e701d6a21ed.json
│   │   │       ├── 40c6ead53cdf81d802c20cd0d54e212acdd8c9927819dba1d1442f40d38f61a6.json
│   │   │       ├── 42abce383eb3636b025a4a7361a856aad04e2dd67dc51e79f1a6ec2d3d19be03.json
│   │   │       ├── 42d87f3f8f523391232811981920c4e2fc375c0bfa1c26c9e65c0be3cffebd71.json
│   │   │       ├── 478a51d51847440bb712e1e865bcf2caf1d9ac3537ae1823bba89010d84d73e2.json
│   │   │       ├── 51d3d61b08b6769cd6781942cf4fe84ff5e796313e074dc44b11e0ac9fdc77d6.json
│   │   │       ├── 57f067decc2e44681efd47f0e75daba31190d9339c027ae642f2017a7d042915.json
│   │   │       ├── 58c1f0a5a31af0ae4700f6cb0cedca27648bfe9c6d9cead73e381ac56d868606.json
│   │   │       ├── 58d92d88672399bc80915aeeb2eabc7911de22d9c77dbae0eed85dd098457d91.json
│   │   │       ├── 60bc1555f1e306b46576dce848c5900bb05c8c2513a337aeda0c97842b9c6139.json
│   │   │       ├── 664b5f0f8c3939443eff55db1fb0b45a731584f3b08d83fb66e47c5a783eb52b.json
│   │   │       ├── 67c8b00a6d7105beab53823b24716fb7bda49c7905f8afcbb5c56e84c9c9f84a.json
│   │   │       ├── 6988243a01d2bc3048e55865068fd8415eaca1a3f2608430583501ffbb464981.json
│   │   │       ├── 69b73f57df7ef5d5654b9a48779907a6158a1f585af6ffbf284aa462f624098a.json
│   │   │       ├── 6aa728f23d5272b5d6debffdea5ceac178b15d32662badc2a80cfa3533a80734.json
│   │   │       ├── 7ac270ba4bf00c894efd15771342461862d4e53ee88674098c97577f52086e5e.json
│   │   │       ├── 7ae96e6204a1fda35b241286ecf2fce22e5dae91ee4b03f5c193350d81cc246c.json
│   │   │       ├── 7b64c155d633b45ecac7f1d0e0751bdf440007ea69c06f43ca3780fe5bee0183.json
│   │   │       ├── 7cde0e0a6c9217bac2fbd841bda98409a296633423a1d0b49e4e0222978729a2.json
│   │   │       ├── 7dd5f0bae9f898a307afb7dbe4fa13a7b8248a70fd7d95a5be33fd5ca8077fb7.json
│   │   │       ├── 7e4b6c6e5db43e75975aab6c2928c9c256105a1f58a2d4d8fe3be2ed48cbc33a.json
│   │   │       ├── 82f8ce8a5201346d1428b3d29d0f976414b588a72109e48be0db940880c02406.json
│   │   │       ├── 88d688e9aca099b1afc5dd15c937cc67e25f013f84d7ca5a9b41d4244f399def.json
│   │   │       ├── 898a135751e59dc27f3ad3c38cce8ea85e21d7ac5b24b6921ccce277e8bbb8eb.json
│   │   │       ├── 8c50313074899256cbae85e846e22dce795cea9cbadce23877a503becdb40866.json
│   │   │       ├── 8c9007c630a099bc6bfaf0bcd58d34a507966c5b6fa4b6d876e2a753d8007712.json
│   │   │       ├── 8e8a0d050b0a13f5d1be87163a547c3e67bf1a62d24c9203819d010a026b1f74.json
│   │   │       ├── 91d06066ad2fb5fee4e669038f8d2bed1ed9d93fe1b02582914f680ca187a5ce.json
│   │   │       ├── 9485e81350293a615a995ad45e3a86119a6e97321d832e88da6a5972ae8b1a5e.json
│   │   │       ├── 94ac5ddba739a713f04864f1089aa21cbfd704e36185d2b9879c4649652fca5a.json
│   │   │       ├── 964b21a618485da784987afb2da303cf4368bb82b3019a0ac845fc16fda761a5.json
│   │   │       ├── 96c3657dc3bf3e02894bbb52b64eec06e85cde12fb00b33e5484728a023a6f17.json
│   │   │       ├── 98e72834d22ff79f00e1bce8f1b061b6729fc879ced8ccd615ec79764bef0d89.json
│   │   │       ├── 9e018896580f80e97f67a8750d199146419025ac57aee1f7c80f1742675bd792.json
│   │   │       ├── 9f4d7989c45943908981026dd96b3472d2f7c73a98fd8ea1e9cd7c6ed5d8c7b3.json
│   │   │       ├── a06624b94e943195b3f637cd3d0440e5d788e4fb0d0eaeb5450ff142f67372be.json
│   │   │       ├── a08cf8f30f02aa177256cacdeff798d2e1f8cd107e1a72848db412519ba86d19.json
│   │   │       ├── a0f2a576ab1da51a0db61bac59a50e0db1b18227760c21a7453225424f10b19e.json
│   │   │       ├── a166ce20ff9fba79c8b63b77aef9a3994f28cffd86927954651470c57f74fdf0.json
│   │   │       ├── a22ddbefc4db462d67174294ac7343140678a98e280f61de3c08be2f0d44d374.json
│   │   │       ├── a2b358730b5532844dc50faa380ee4ddc355fb9c0478241fdc89aeb4966bfa9f.json
│   │   │       ├── a31e0e42422823103db37bdc590d090ea2f447a0c79c0293297b16898130998f.json
│   │   │       ├── a4360a371664f456012474a98fe29d58e29023d0dd2551fd6dbd7f82ffd33a49.json
│   │   │       ├── a89bb2406dd9a7ba0041f037458afb047c7eed95773e01c0ec4971f3d3b27dea.json
│   │   │       ├── aa1701663f0b547bec72c7f7495d4b7528abe2ae08fadc6bc6799bca6aa27c9c.json
│   │   │       ├── aa65db92ab9fdcb1073c8119427bbe42e1703207bec58edd9ba6d34ac3d18687.json
│   │   │       ├── aa7949dfe71fe010f67d6c0916e50395e8953a34b4efbf8de7e1d36359167c86.json
│   │   │       ├── ac6b164655563c20aff8026fd1c36c156341703c58b268edd42d880dda4d0d2e.json
│   │   │       ├── b0ae7c65553e92d0f1490e43d03deffa693aa3d8e792058b3cc3ab33ff257352.json
│   │   │       ├── b1b4c21028e8aecb004926916873ab97ce25a8620835561b16794f5a43245a0b.json
│   │   │       ├── b428fa3a1cebd40be9b225c977be0dfbadcd1ad2af82f30d94e461c8c8d0156a.json
│   │   │       ├── b49661a080766bddb21756f5cbfd378ff5103b4170369708a62854819841d64f.json
│   │   │       ├── bb1d207935119f5181743816ba818e8b915611081ac45349c40a3d37e8839497.json
│   │   │       ├── bbdee175350e0cb8ee8e9a449e8708a8439ddd9391c0947bba5c0d9c79dff6c3.json
│   │   │       ├── bc2e5cc0568de1739283d6bb2c43cc857f7b6b133771d83be78b2b0ac72402f9.json
│   │   │       ├── bd1f40384a601f306f1a09347442edfd12ffcdb317595c209b31572ddb1c90bb.json
│   │   │       ├── be5700c8def8de2742d8b4145bd0b2906c9389611bd7855433767697fab0e090.json
│   │   │       ├── be9c7604ed2b3412e48363f6f0c94e9f6833c147b88281498aff90e7ccfee58d.json
│   │   │       ├── be9cf1d947f515a7bb1f96b4c62f8133c3e6ce26c284edde30ffddbae8dd5202.json
│   │   │       ├── bffd068cb3ea9a971f2dfbdcae8346a88d1d60361ad16bf0b2367cb2954d9990.json
│   │   │       ├── c190356d10b97b1e08014e6f060ade5bc39f9176af12f8edfec62676897dcdec.json
│   │   │       ├── c4c40ad5d272bb8d2b999ba62156d318befc739bb8cb4d711d992eec88472788.json
│   │   │       ├── c6eea30f52b839adf0912ba21b60a5f705c32cb8d93b13ce245bde833cb08c31.json
│   │   │       ├── c72ae59c4482ba80ba59ab31e15a830266b3ca016d2678b83f6961ca28fd1a51.json
│   │   │       ├── ca440c62eb3b416da690e4a6516703b0f7a2488d13f6449104bb268cd6f71040.json
│   │   │       ├── cab57ca57fa066e2a529de7b6123bbed6b36cd977d93d79dce208f0f43ae2253.json
│   │   │       ├── cb747252f29173da19a2c36fa9d655a4399f03ce62a92b4698b79b1cfed0777f.json
│   │   │       ├── cbdbec8d34170b5d4ea1c4b6897f4ab6fa1bbf635796d45b50d1f0a8233dbe4f.json
│   │   │       ├── ce82d817683fdabb0e136219f61c7534611e5f680d376232fd3e2a2eaed394f3.json
│   │   │       ├── cf01b7c96a966213271ab573e62ba98252efdc22e1fe12ed7723f94108f1c1ba.json
│   │   │       ├── cfebb50d995f1066825c5fc9752e221d180329bc03406e85c40a734126a3b88c.json
│   │   │       ├── d014dcc57d525e7d385f0756bd064a8a425c103a8ab8dc16ddee74ecc575b90a.json
│   │   │       ├── d0afcf94d601e7180ecd8fc3fc9f2141fdc132859402f396615b0e06e477ff6c.json
│   │   │       ├── d0f2403dae5a56ffe3b1dd060a0e88460ab41d419098b69f76792bd4c3c7395e.json
│   │   │       ├── d268cb0d620e88b5f9c54097bc6a395f8639a5a40423f237714e2b04f78c1efb.json
│   │   │       ├── d3f4a92826f9010d472e98f79c8a17e8d7b05f28fa59fdea10f51a6c9d70d8a2.json
│   │   │       ├── d5744f8499ba05d0753563bd26ffd6dc4292a5127bc084969a1c1ad3a82534e9.json
│   │   │       ├── d5e31105d8295695a2d0e7efb0d4503bd4bd0bbbec6c84ef7833c97051e64ab9.json
│   │   │       ├── d8c22a833638d1db95bd40e0a6c9e25c0f53dbf71764cf84c4dfe221f3bf093d.json
│   │   │       ├── dcbd289b34b8dfe1d0a9c3a3120b9a3bd5f0fd9bea8dcddcb6c3d0c8e3588b0b.json
│   │   │       ├── ded25f0682ade868ceb2b16e60c4d92bcc90345e9ede8ff26361059b26cf3e29.json
│   │   │       ├── e1b65fc28cf6cf5b60779ec3f6bc621226b5d988f26cb8bc5bb9f716514c7693.json
│   │   │       ├── e2adbc9ad0468349d7e07f36ac1a8d16ef3d8b3aaf3e1660c5db8ef881b67518.json
│   │   │       ├── e8042324c8680546fc144d1476726f3d7565f6fa45ab44a0c3768f0b7b62b6e9.json
│   │   │       ├── e9e697a21bf01694dce16074fcb16d92c33e63d3368b086669306b3525af690f.json
│   │   │       ├── e9ed806cc34b2644de53695c2e13adf697ddfd4b52a09d884c7d7c229e9297b0.json
│   │   │       ├── eaa74ef2500527bd7c9bbeb69462324eb20ac1016ce631e184e1c7c21d5103a0.json
│   │   │       ├── ed50cd1e439a07fb3e3dfb8aaa63a06b075dfdba6e21335454a52afad0f7a781.json
│   │   │       ├── ef391e2a493d42ba0cdc93be246a938b950b1c4723eb70f3dd6e5c8fad1ec3d8.json
│   │   │       ├── ef6ac6a5b8d533509e601f297dc41e594387224c7d7d5b36997de4493bf3b8ec.json
│   │   │       ├── efe5d9098ccf390fc5f43e5b6e16f48408ce82cdf1f6aebbcedad27a52ada4e1.json
│   │   │       ├── f4a559174808d014d374f237ca1b83cffd3fdf97395b8ab253eb7f99f0b9eb10.json
│   │   │       ├── f537e37a984d0d06e5df8c50a971d2ab8064c3a724baedc4afc398a2ab6f7bcf.json
│   │   │       ├── f56bf93ae2df2cb71ccee6f86c4919f14d4524b6c20437d6c7fe99b5813b8f79.json
│   │   │       ├── f7641cd6f268cc6dc9bb93ea26f41f32ad5d601c27ebfdbe147c4f8dd0d110a1.json
│   │   │       ├── f7aa7c8992f8bd86909cf0104e7133af73b7effee194c21afc04d1cf505a46e2.json
│   │   │       ├── f8a04343c5af8532144610f2e335b3a92cd38ed08dcc19b2e3d38744fe5879a6.json
│   │   │       ├── f932e5e65769a119ef275df8dd53156398f6cfd8bbe5bb0be63dd1bdd90528b6.json
│   │   │       ├── fabef3d4525e30cd88220abd6c2f9382526e203fcad111775fde9ff93e766ff8.json
│   │   │       ├── fd322fa6c333ce070aac7611ccfb0e060837b9314fc20e32be857cab9f1e474d.json
│   │   │       ├── fd8ec2d79b7d4c83ae12f7c291ec8158df6d823c2a2ecd3e8f69aa6eff584e8a.json
│   │   │       ├── fdb7c0b7a8ac6c21691c7c240476cf61b0baecdbb45b653498bb6563cef2aaa8.json
│   │   │       ├── fe092ad72cd4ca9907b09bd4fa5217a4fb792c5ae1372fbe3b7b5f4cb9c2988d.json
│   │   │       └── fff65aa0653cf0cda0c9a0bf06fd4fc8cf9cc37af596af08cac0b16437995944.json
│   │   ├── 2e5231ff223fff64f413a5de1b4b766a615b55dcce42249ed873d8ad39a5b884.json
│   │   ├── 8aea07ce9b90221548afa07e0b310d41fc1fc2924448e43282942e02bcfb8e20.json
│   │   └── stat-index.json
│   ├── .graphify_labels.json
│   ├── .graphify_labels.json.sig
│   ├── .graphify_root
│   ├── graph.html
│   ├── graph.json
│   ├── GRAPH_REPORT.md
│   └── manifest.json
├── hero-concepts
│   ├── hero-01-living-scada.html
│   ├── hero-02-boot-sequence.html
│   ├── hero-03-field-vs-control.html
│   ├── hero-04-kinetic-type.html
│   ├── hero-05-constellation.html
│   ├── hero-06-midnight-aurora.html
│   ├── hero-07-blueprint.html
│   ├── hero-08-mission-control.html
│   ├── hero-09-night-watch.html
│   ├── hero-10-industrial-editorial.html
│   ├── hero-11-night-split.html
│   ├── hero-12-daybreak-cycle.html
│   ├── hero-13-clean-flow.html
│   ├── hero-14-iso-facility.html
│   ├── hero-15-pipeline-journey.html
│   ├── hero-16-daylight-ops.html
│   ├── hero-17-safety-bold.html
│   ├── hero-18-ops-map.html
│   ├── hero-19-instrument-wall.html
│   ├── hero-20-chaos-to-calm.html
│   ├── hero-21-all-conditions.html
│   ├── hero-22-signals-journey.html
│   ├── hero-23-buried-cutaway.html
│   ├── hero-24-photo-to-pid.html
│   ├── hero-25-lact-skid.html
│   ├── hero-26-pig-pov.html
│   ├── hero-27-hydraulic-profile.html
│   ├── hero-28-console-pov.html
│   ├── hero-29-zoom-dive.html
│   ├── hero-30-tankfarm-dusk.html
│   ├── hero-31-relay-race.html
│   ├── hero-32-jackpot.html
│   ├── hero-33-hype-reel.html
│   ├── hero-34-thermal-torch.html
│   ├── hero-35-mega-gauge.html
│   ├── hero-36-alarm-zapper.html
│   ├── hero-37-glitch-slam.html
│   ├── hero-38-story-cuts.html
│   ├── hero-39-particle-morph.html
│   ├── hero-40-big-red-button.html
│   ├── hero-41-split-flap.html
│   └── index.html
├── images
│   ├── winners
│   ├── audit.avif
│   └── controlroom.avif
├── js
│   └── main.js
├── Plans
│   ├── Site_Upgrade_Concept.html
│   └── Website_Architecture.html
├── scripts
│   ├── disable_golf.py
│   └── sync_golf.py
├── .codebase_map.json
├── .gitignore
├── Alarm_Rationalization_One_Pager.html
├── Alarm_Rationalization_Product_Overview.html
├── CNAME
├── CODEBASE_MAP.md
├── golf-config.json
├── golf-data-thursday.json
├── golf-data.json
├── golf.html
├── index-hero.html
├── index-update.html
├── index.html
├── OPS Automation Capabilities.html
├── OPS Automation Services Overview.html
├── OPS Control Room Capabilities.html
├── OPS Control Room Services Overview.html
├── README.md
├── robots.txt
├── site-upgraded.html
├── sitemap.xml
├── skills-lock.json
└── winners.json
```

## Module Reference

### `scripts\disable_golf.py`
**Purpose:** Close out the golf/putting contest: set enabled=false in golf-config.json and push.

**Functions:**
- `run(args)`
- `main()`

### `scripts\sync_golf.py`

**Functions:**
- `fetch_sheet()`
- `parse_rows(data)`
- `main()`

## Non-Python Files

| File | Type |
|------|------|
| `.claude/launch.json` | JSON |
| `.codebase_map.json` | JSON |
| `.github/workflows/golf-sync.yml` | YML |
| `Alarm_Rationalization_One_Pager.html` | HTML |
| `Alarm_Rationalization_Product_Overview.html` | HTML |
| `CODEBASE_MAP.md` | MD |
| `css/styles.css` | CSS |
| `golf-config.json` | JSON |
| `golf-data-thursday.json` | JSON |
| `golf-data.json` | JSON |
| `golf.html` | HTML |
| `graphify-out/.graphify_labels.json` | JSON |
| `graphify-out/2026-07-25/.graphify_labels.json` | JSON |
| `graphify-out/2026-07-25/graph.json` | JSON |
| `graphify-out/2026-07-25/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-07-25/manifest.json` | JSON |
| `graphify-out/2026-07-26/.graphify_labels.json` | JSON |
| `graphify-out/2026-07-26/graph.json` | JSON |
| `graphify-out/2026-07-26/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-07-26/manifest.json` | JSON |
| `graphify-out/2026-07-27/.graphify_labels.json` | JSON |
| `graphify-out/2026-07-27/graph.json` | JSON |
| `graphify-out/2026-07-27/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-07-27/manifest.json` | JSON |
| `graphify-out/2026-07-28/.graphify_labels.json` | JSON |
| `graphify-out/2026-07-28/graph.json` | JSON |
| `graphify-out/2026-07-28/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-07-28/manifest.json` | JSON |
| `graphify-out/2026-07-29/.graphify_labels.json` | JSON |
| `graphify-out/2026-07-29/graph.json` | JSON |
| `graphify-out/2026-07-29/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-07-29/manifest.json` | JSON |
| `graphify-out/2026-07-30/.graphify_labels.json` | JSON |
| `graphify-out/2026-07-30/graph.json` | JSON |
| `graphify-out/2026-07-30/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-07-30/manifest.json` | JSON |
| `graphify-out/2026-07-31/.graphify_labels.json` | JSON |
| `graphify-out/2026-07-31/graph.json` | JSON |
| `graphify-out/2026-07-31/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-07-31/manifest.json` | JSON |
| `graphify-out/2026-08-01/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-01/graph.json` | JSON |
| `graphify-out/2026-08-01/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-01/manifest.json` | JSON |
| `graphify-out/2026-08-02/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-02/graph.json` | JSON |
| `graphify-out/2026-08-02/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-02/manifest.json` | JSON |
| `graphify-out/2026-08-03/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-03/graph.json` | JSON |
| `graphify-out/2026-08-03/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-03/manifest.json` | JSON |
| `graphify-out/2026-08-04/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-04/graph.json` | JSON |
| `graphify-out/2026-08-04/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-04/manifest.json` | JSON |
| `graphify-out/2026-08-05/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-05/graph.json` | JSON |
| `graphify-out/2026-08-05/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-05/manifest.json` | JSON |
| `graphify-out/2026-08-06/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-06/graph.json` | JSON |
| `graphify-out/2026-08-06/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-06/manifest.json` | JSON |
| `graphify-out/2026-08-07/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-07/graph.json` | JSON |
| `graphify-out/2026-08-07/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-07/manifest.json` | JSON |
| `graphify-out/2026-08-09/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-09/graph.json` | JSON |
| `graphify-out/2026-08-09/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-09/manifest.json` | JSON |
| `graphify-out/2026-08-10/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-10/graph.json` | JSON |
| `graphify-out/2026-08-10/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-10/manifest.json` | JSON |
| `graphify-out/2026-08-11/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-11/graph.json` | JSON |
| `graphify-out/2026-08-11/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-11/manifest.json` | JSON |
| `graphify-out/2026-08-12/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-12/graph.json` | JSON |
| `graphify-out/2026-08-12/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-12/manifest.json` | JSON |
| `graphify-out/2026-08-13/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-13/graph.json` | JSON |
| `graphify-out/2026-08-13/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-13/manifest.json` | JSON |
| `graphify-out/2026-08-14/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-14/graph.json` | JSON |
| `graphify-out/2026-08-14/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-14/manifest.json` | JSON |
| `graphify-out/2026-08-15/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-15/graph.json` | JSON |
| `graphify-out/2026-08-15/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-15/manifest.json` | JSON |
| `graphify-out/2026-08-16/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-16/graph.json` | JSON |
| `graphify-out/2026-08-16/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-16/manifest.json` | JSON |
| `graphify-out/2026-08-17/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-17/graph.json` | JSON |
| `graphify-out/2026-08-17/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-17/manifest.json` | JSON |
| `graphify-out/2026-08-18/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-18/graph.json` | JSON |
| `graphify-out/2026-08-18/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-18/manifest.json` | JSON |
| `graphify-out/2026-08-19/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-19/graph.json` | JSON |
| `graphify-out/2026-08-19/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-19/manifest.json` | JSON |
| `graphify-out/2026-08-21/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-21/graph.json` | JSON |
| `graphify-out/2026-08-21/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-21/manifest.json` | JSON |
| `graphify-out/2026-08-22/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-22/graph.json` | JSON |
| `graphify-out/2026-08-22/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-22/manifest.json` | JSON |
| `graphify-out/2026-08-23/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-23/graph.json` | JSON |
| `graphify-out/2026-08-23/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-23/manifest.json` | JSON |
| `graphify-out/2026-08-25/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-25/graph.json` | JSON |
| `graphify-out/2026-08-25/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-25/manifest.json` | JSON |
| `graphify-out/2026-08-26/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-26/graph.json` | JSON |
| `graphify-out/2026-08-26/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-26/manifest.json` | JSON |
| `graphify-out/2026-08-27/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-27/graph.json` | JSON |
| `graphify-out/2026-08-27/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-27/manifest.json` | JSON |
| `graphify-out/2026-08-28/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-28/graph.json` | JSON |
| `graphify-out/2026-08-28/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-28/manifest.json` | JSON |
| `graphify-out/2026-08-29/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-29/graph.json` | JSON |
| `graphify-out/2026-08-29/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-29/manifest.json` | JSON |
| `graphify-out/2026-08-30/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-30/graph.json` | JSON |
| `graphify-out/2026-08-30/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-30/manifest.json` | JSON |
| `graphify-out/2026-08-31/.graphify_labels.json` | JSON |
| `graphify-out/2026-08-31/graph.json` | JSON |
| `graphify-out/2026-08-31/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-08-31/manifest.json` | JSON |
| `graphify-out/2026-09-01/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-01/graph.json` | JSON |
| `graphify-out/2026-09-01/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-01/manifest.json` | JSON |
| `graphify-out/2026-09-03/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-03/graph.json` | JSON |
| `graphify-out/2026-09-03/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-03/manifest.json` | JSON |
| `graphify-out/2026-09-04/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-04/graph.json` | JSON |
| `graphify-out/2026-09-04/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-04/manifest.json` | JSON |
| `graphify-out/2026-09-05/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-05/graph.json` | JSON |
| `graphify-out/2026-09-05/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-05/manifest.json` | JSON |
| `graphify-out/2026-09-06/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-06/graph.json` | JSON |
| `graphify-out/2026-09-06/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-06/manifest.json` | JSON |
| `graphify-out/2026-09-07/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-07/graph.json` | JSON |
| `graphify-out/2026-09-07/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-07/manifest.json` | JSON |
| `graphify-out/2026-09-08/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-08/graph.json` | JSON |
| `graphify-out/2026-09-08/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-08/manifest.json` | JSON |
| `graphify-out/2026-09-09/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-09/graph.json` | JSON |
| `graphify-out/2026-09-09/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-09/manifest.json` | JSON |
| `graphify-out/2026-09-10/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-10/graph.json` | JSON |
| `graphify-out/2026-09-10/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-10/manifest.json` | JSON |
| `graphify-out/2026-09-11/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-11/graph.json` | JSON |
| `graphify-out/2026-09-11/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-11/manifest.json` | JSON |
| `graphify-out/2026-09-12/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-12/graph.json` | JSON |
| `graphify-out/2026-09-12/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-12/manifest.json` | JSON |
| `graphify-out/2026-09-13/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-13/graph.json` | JSON |
| `graphify-out/2026-09-13/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-13/manifest.json` | JSON |
| `graphify-out/2026-09-14/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-14/graph.json` | JSON |
| `graphify-out/2026-09-14/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-14/manifest.json` | JSON |
| `graphify-out/2026-09-15/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-15/graph.json` | JSON |
| `graphify-out/2026-09-15/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-15/manifest.json` | JSON |
| `graphify-out/2026-09-16/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-16/graph.json` | JSON |
| `graphify-out/2026-09-16/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-16/manifest.json` | JSON |
| `graphify-out/2026-09-17/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-17/graph.json` | JSON |
| `graphify-out/2026-09-17/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-17/manifest.json` | JSON |
| `graphify-out/2026-09-18/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-18/graph.json` | JSON |
| `graphify-out/2026-09-18/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-18/manifest.json` | JSON |
| `graphify-out/2026-09-19/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-19/graph.json` | JSON |
| `graphify-out/2026-09-19/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-19/manifest.json` | JSON |
| `graphify-out/2026-09-20/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-20/graph.json` | JSON |
| `graphify-out/2026-09-20/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-20/manifest.json` | JSON |
| `graphify-out/2026-09-21/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-21/graph.json` | JSON |
| `graphify-out/2026-09-21/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-21/manifest.json` | JSON |
| `graphify-out/2026-09-22/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-22/graph.json` | JSON |
| `graphify-out/2026-09-22/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-22/manifest.json` | JSON |
| `graphify-out/2026-09-23/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-23/graph.json` | JSON |
| `graphify-out/2026-09-23/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-23/manifest.json` | JSON |
| `graphify-out/2026-09-24/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-24/graph.json` | JSON |
| `graphify-out/2026-09-24/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-24/manifest.json` | JSON |
| `graphify-out/2026-09-25/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-25/graph.json` | JSON |
| `graphify-out/2026-09-25/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-25/manifest.json` | JSON |
| `graphify-out/2026-09-26/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-26/graph.json` | JSON |
| `graphify-out/2026-09-26/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-26/manifest.json` | JSON |
| `graphify-out/2026-09-27/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-27/graph.json` | JSON |
| `graphify-out/2026-09-27/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-27/manifest.json` | JSON |
| `graphify-out/2026-09-28/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-28/graph.json` | JSON |
| `graphify-out/2026-09-28/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-28/manifest.json` | JSON |
| `graphify-out/2026-09-29/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-29/graph.json` | JSON |
| `graphify-out/2026-09-29/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-29/manifest.json` | JSON |
| `graphify-out/2026-09-30/.graphify_labels.json` | JSON |
| `graphify-out/2026-09-30/graph.json` | JSON |
| `graphify-out/2026-09-30/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-09-30/manifest.json` | JSON |
| `graphify-out/2026-10-01/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-01/graph.json` | JSON |
| `graphify-out/2026-10-01/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-01/manifest.json` | JSON |
| `graphify-out/2026-10-02/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-02/graph.json` | JSON |
| `graphify-out/2026-10-02/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-02/manifest.json` | JSON |
| `graphify-out/2026-10-03/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-03/graph.json` | JSON |
| `graphify-out/2026-10-03/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-03/manifest.json` | JSON |
| `graphify-out/2026-10-04/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-04/graph.json` | JSON |
| `graphify-out/2026-10-04/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-04/manifest.json` | JSON |
| `graphify-out/2026-10-05/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-05/graph.json` | JSON |
| `graphify-out/2026-10-05/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-05/manifest.json` | JSON |
| `graphify-out/2026-10-06/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-06/graph.json` | JSON |
| `graphify-out/2026-10-06/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-06/manifest.json` | JSON |
| `graphify-out/2026-10-07/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-07/graph.json` | JSON |
| `graphify-out/2026-10-07/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-07/manifest.json` | JSON |
| `graphify-out/2026-10-08/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-08/graph.json` | JSON |
| `graphify-out/2026-10-08/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-08/manifest.json` | JSON |
| `graphify-out/2026-10-09/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-09/graph.json` | JSON |
| `graphify-out/2026-10-09/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-09/manifest.json` | JSON |
| `graphify-out/2026-10-10/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-10/graph.json` | JSON |
| `graphify-out/2026-10-10/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-10/manifest.json` | JSON |
| `graphify-out/2026-10-11/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-11/graph.json` | JSON |
| `graphify-out/2026-10-11/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-11/manifest.json` | JSON |
| `graphify-out/2026-10-12/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-12/graph.json` | JSON |
| `graphify-out/2026-10-12/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-12/manifest.json` | JSON |
| `graphify-out/2026-10-13/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-13/graph.json` | JSON |
| `graphify-out/2026-10-13/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-13/manifest.json` | JSON |
| `graphify-out/2026-10-14/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-14/graph.json` | JSON |
| `graphify-out/2026-10-14/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-14/manifest.json` | JSON |
| `graphify-out/2026-10-15/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-15/graph.json` | JSON |
| `graphify-out/2026-10-15/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-15/manifest.json` | JSON |
| `graphify-out/2026-10-16/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-16/graph.json` | JSON |
| `graphify-out/2026-10-16/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-16/manifest.json` | JSON |
| `graphify-out/2026-10-17/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-17/graph.json` | JSON |
| `graphify-out/2026-10-17/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-17/manifest.json` | JSON |
| `graphify-out/2026-10-18/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-18/graph.json` | JSON |
| `graphify-out/2026-10-18/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-18/manifest.json` | JSON |
| `graphify-out/2026-10-19/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-19/graph.json` | JSON |
| `graphify-out/2026-10-19/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-19/manifest.json` | JSON |
| `graphify-out/2026-10-20/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-20/graph.json` | JSON |
| `graphify-out/2026-10-20/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-20/manifest.json` | JSON |
| `graphify-out/2026-10-22/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-22/graph.json` | JSON |
| `graphify-out/2026-10-22/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-22/manifest.json` | JSON |
| `graphify-out/2026-10-23/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-23/graph.json` | JSON |
| `graphify-out/2026-10-23/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-23/manifest.json` | JSON |
| `graphify-out/2026-10-24/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-24/graph.json` | JSON |
| `graphify-out/2026-10-24/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-24/manifest.json` | JSON |
| `graphify-out/2026-10-25/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-25/graph.json` | JSON |
| `graphify-out/2026-10-25/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-25/manifest.json` | JSON |
| `graphify-out/2026-10-26/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-26/graph.json` | JSON |
| `graphify-out/2026-10-26/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-26/manifest.json` | JSON |
| `graphify-out/2026-10-27/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-27/graph.json` | JSON |
| `graphify-out/2026-10-27/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-27/manifest.json` | JSON |
| `graphify-out/2026-10-28/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-28/graph.json` | JSON |
| `graphify-out/2026-10-28/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-28/manifest.json` | JSON |
| `graphify-out/2026-10-29/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-29/graph.json` | JSON |
| `graphify-out/2026-10-29/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-29/manifest.json` | JSON |
| `graphify-out/2026-10-30/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-30/graph.json` | JSON |
| `graphify-out/2026-10-30/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-30/manifest.json` | JSON |
| `graphify-out/2026-10-31/.graphify_labels.json` | JSON |
| `graphify-out/2026-10-31/graph.json` | JSON |
| `graphify-out/2026-10-31/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-10-31/manifest.json` | JSON |
| `graphify-out/2026-11-01/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-01/graph.json` | JSON |
| `graphify-out/2026-11-01/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-01/manifest.json` | JSON |
| `graphify-out/2026-11-02/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-02/graph.json` | JSON |
| `graphify-out/2026-11-02/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-02/manifest.json` | JSON |
| `graphify-out/2026-11-04/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-04/graph.json` | JSON |
| `graphify-out/2026-11-04/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-04/manifest.json` | JSON |
| `graphify-out/2026-11-05/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-05/graph.json` | JSON |
| `graphify-out/2026-11-05/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-05/manifest.json` | JSON |
| `graphify-out/2026-11-06/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-06/graph.json` | JSON |
| `graphify-out/2026-11-06/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-06/manifest.json` | JSON |
| `graphify-out/2026-11-07/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-07/graph.json` | JSON |
| `graphify-out/2026-11-07/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-07/manifest.json` | JSON |
| `graphify-out/2026-11-08/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-08/graph.json` | JSON |
| `graphify-out/2026-11-08/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-08/manifest.json` | JSON |
| `graphify-out/2026-11-09/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-09/graph.json` | JSON |
| `graphify-out/2026-11-09/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-09/manifest.json` | JSON |
| `graphify-out/2026-11-11/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-11/graph.json` | JSON |
| `graphify-out/2026-11-11/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-11/manifest.json` | JSON |
| `graphify-out/2026-11-12/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-12/graph.json` | JSON |
| `graphify-out/2026-11-12/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-12/manifest.json` | JSON |
| `graphify-out/2026-11-13/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-13/graph.json` | JSON |
| `graphify-out/2026-11-13/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-13/manifest.json` | JSON |
| `graphify-out/2026-11-14/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-14/graph.json` | JSON |
| `graphify-out/2026-11-14/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-14/manifest.json` | JSON |
| `graphify-out/2026-11-15/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-15/graph.json` | JSON |
| `graphify-out/2026-11-15/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-15/manifest.json` | JSON |
| `graphify-out/2026-11-16/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-16/graph.json` | JSON |
| `graphify-out/2026-11-16/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-16/manifest.json` | JSON |
| `graphify-out/2026-11-17/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-17/graph.json` | JSON |
| `graphify-out/2026-11-17/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-17/manifest.json` | JSON |
| `graphify-out/2026-11-18/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-18/graph.json` | JSON |
| `graphify-out/2026-11-18/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-18/manifest.json` | JSON |
| `graphify-out/2026-11-19/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-19/graph.json` | JSON |
| `graphify-out/2026-11-19/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-19/manifest.json` | JSON |
| `graphify-out/2026-11-20/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-20/graph.json` | JSON |
| `graphify-out/2026-11-20/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-20/manifest.json` | JSON |
| `graphify-out/2026-11-21/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-21/graph.json` | JSON |
| `graphify-out/2026-11-21/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-21/manifest.json` | JSON |
| `graphify-out/2026-11-22/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-22/graph.json` | JSON |
| `graphify-out/2026-11-22/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-22/manifest.json` | JSON |
| `graphify-out/2026-11-23/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-23/graph.json` | JSON |
| `graphify-out/2026-11-23/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-23/manifest.json` | JSON |
| `graphify-out/2026-11-25/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-25/graph.json` | JSON |
| `graphify-out/2026-11-25/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-25/manifest.json` | JSON |
| `graphify-out/2026-11-26/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-26/graph.json` | JSON |
| `graphify-out/2026-11-26/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-26/manifest.json` | JSON |
| `graphify-out/2026-11-27/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-27/graph.json` | JSON |
| `graphify-out/2026-11-27/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-27/manifest.json` | JSON |
| `graphify-out/2026-11-28/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-28/graph.json` | JSON |
| `graphify-out/2026-11-28/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-28/manifest.json` | JSON |
| `graphify-out/2026-11-29/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-29/graph.json` | JSON |
| `graphify-out/2026-11-29/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-29/manifest.json` | JSON |
| `graphify-out/2026-11-30/.graphify_labels.json` | JSON |
| `graphify-out/2026-11-30/graph.json` | JSON |
| `graphify-out/2026-11-30/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-11-30/manifest.json` | JSON |
| `graphify-out/2026-12-01/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-01/graph.json` | JSON |
| `graphify-out/2026-12-01/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-01/manifest.json` | JSON |
| `graphify-out/2026-12-02/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-02/graph.json` | JSON |
| `graphify-out/2026-12-02/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-02/manifest.json` | JSON |
| `graphify-out/2026-12-03/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-03/graph.json` | JSON |
| `graphify-out/2026-12-03/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-03/manifest.json` | JSON |
| `graphify-out/2026-12-04/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-04/graph.json` | JSON |
| `graphify-out/2026-12-04/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-04/manifest.json` | JSON |
| `graphify-out/2026-12-06/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-06/graph.json` | JSON |
| `graphify-out/2026-12-06/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-06/manifest.json` | JSON |
| `graphify-out/2026-12-07/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-07/graph.json` | JSON |
| `graphify-out/2026-12-07/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-07/manifest.json` | JSON |
| `graphify-out/2026-12-09/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-09/graph.json` | JSON |
| `graphify-out/2026-12-09/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-09/manifest.json` | JSON |
| `graphify-out/2026-12-10/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-10/graph.json` | JSON |
| `graphify-out/2026-12-10/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-10/manifest.json` | JSON |
| `graphify-out/2026-12-11/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-11/graph.json` | JSON |
| `graphify-out/2026-12-11/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-11/manifest.json` | JSON |
| `graphify-out/2026-12-12/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-12/graph.json` | JSON |
| `graphify-out/2026-12-12/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-12/manifest.json` | JSON |
| `graphify-out/2026-12-13/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-13/graph.json` | JSON |
| `graphify-out/2026-12-13/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-13/manifest.json` | JSON |
| `graphify-out/2026-12-14/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-14/graph.json` | JSON |
| `graphify-out/2026-12-14/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-14/manifest.json` | JSON |
| `graphify-out/2026-12-15/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-15/graph.json` | JSON |
| `graphify-out/2026-12-15/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-15/manifest.json` | JSON |
| `graphify-out/2026-12-17/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-17/graph.json` | JSON |
| `graphify-out/2026-12-17/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-17/manifest.json` | JSON |
| `graphify-out/2026-12-18/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-18/graph.json` | JSON |
| `graphify-out/2026-12-18/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-18/manifest.json` | JSON |
| `graphify-out/2026-12-19/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-19/graph.json` | JSON |
| `graphify-out/2026-12-19/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-19/manifest.json` | JSON |
| `graphify-out/2026-12-20/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-20/graph.json` | JSON |
| `graphify-out/2026-12-20/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-20/manifest.json` | JSON |
| `graphify-out/2026-12-21/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-21/graph.json` | JSON |
| `graphify-out/2026-12-21/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-21/manifest.json` | JSON |
| `graphify-out/2026-12-22/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-22/graph.json` | JSON |
| `graphify-out/2026-12-22/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-22/manifest.json` | JSON |
| `graphify-out/2026-12-23/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-23/graph.json` | JSON |
| `graphify-out/2026-12-23/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-23/manifest.json` | JSON |
| `graphify-out/2026-12-24/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-24/graph.json` | JSON |
| `graphify-out/2026-12-24/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-24/manifest.json` | JSON |
| `graphify-out/2026-12-25/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-25/graph.json` | JSON |
| `graphify-out/2026-12-25/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-25/manifest.json` | JSON |
| `graphify-out/2026-12-26/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-26/graph.json` | JSON |
| `graphify-out/2026-12-26/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-26/manifest.json` | JSON |
| `graphify-out/2026-12-27/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-27/graph.json` | JSON |
| `graphify-out/2026-12-27/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-27/manifest.json` | JSON |
| `graphify-out/2026-12-28/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-28/graph.json` | JSON |
| `graphify-out/2026-12-28/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-28/manifest.json` | JSON |
| `graphify-out/2026-12-29/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-29/graph.json` | JSON |
| `graphify-out/2026-12-29/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-29/manifest.json` | JSON |
| `graphify-out/2026-12-30/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-30/graph.json` | JSON |
| `graphify-out/2026-12-30/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-30/manifest.json` | JSON |
| `graphify-out/2026-12-31/.graphify_labels.json` | JSON |
| `graphify-out/2026-12-31/graph.json` | JSON |
| `graphify-out/2026-12-31/GRAPH_REPORT.md` | MD |
| `graphify-out/2026-12-31/manifest.json` | JSON |
| `graphify-out/2027-01-01/.graphify_labels.json` | JSON |
| `graphify-out/2027-01-01/graph.json` | JSON |
| `graphify-out/2027-01-01/GRAPH_REPORT.md` | MD |
| `graphify-out/2027-01-01/manifest.json` | JSON |
| `graphify-out/2027-01-02/.graphify_labels.json` | JSON |
| `graphify-out/2027-01-02/graph.json` | JSON |
| `graphify-out/2027-01-02/GRAPH_REPORT.md` | MD |
| `graphify-out/2027-01-02/manifest.json` | JSON |
| `graphify-out/cache/2e5231ff223fff64f413a5de1b4b766a615b55dcce42249ed873d8ad39a5b884.json` | JSON |
| `graphify-out/cache/8aea07ce9b90221548afa07e0b310d41fc1fc2924448e43282942e02bcfb8e20.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/00a2440f26b0a358411c9c89abfaa293a8c8eea5bf4004542f0c1ee2a4b7ab1f.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/0159334a3729f3727aec45516fa25d007c3b4257a5a8dafb1f7f342e62e19a89.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/01cd11e1fa9c5801f076e815e44a60a102cbbc0699e7d8535389059e2293237c.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/03d2287c420648aaa4d0b2c25a2c7daadf89c0538553a540633d03f6ad547c81.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/05d62e572dad1c0df398f26ded74a0dfd4fdc89acf005ab3e3dd12f536439c2a.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/0d59165cee441df4bc035b32aef86b095e5422c62b37dac59825b06f58eee4de.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/0d68243e72288c6a398875e282c618778a3152468c723800feff46c153410337.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/0f9cef5005b7516cf525e109c4a44741d0122c1b134602bbfcbcb0ed7b419da5.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/1288ecdc843bf3fffbe0bab22d0023426460c902fcf0a473eca982a28615c576.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/13974f33ed9667398644ad6b9e4127f6729551fe6705074af99d6f2a99922506.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/153f7507646b3c6e02fdc6e045a5245efe581a067017c28438ff34c7929ebdfc.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/16e75554dd98cedcce7c5910e2ac0ca901b12c46f0345607d03920e01f621464.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/1a18f49573a5fb831b86ad1f8ac5e728827a5924bfdecabdb385016fa6202fce.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/1a2a8a7ea07fff85da65b10f8d90376612b38ad4f98996ea1cb0c6d2b71c5dee.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/1a66e65c4b95ed41bb374ad04fda7c9ea9cb7f86d41c8cfbe2361732c0af8cf2.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/1b30138b7d74ddb918b66842ecf4ee1fa3156ef5765e74551a5efa1d017aa35f.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/1b84b69aa3397902e505dbe2ac7b0394e33ae50a5ec759140831f1946fc33842.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/1da8a499dc0886988ab31f0d65915c531e3847e7e089d0c47395e2c1323b7904.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/1eff2bac189f92845bea42579fce36faadd4cacb5b4596061ad159ca60614f0c.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/1f25024f00d65a603458914d50000492defc6ff5fd847afeb2006545d09d95bf.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/1fb29ebb868a655a64a141b8c0964ab0c3c0c82fa8bd987794245da9dc3f761e.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/1fc56e3587b075d62f01a99cfa542deb93690b7ce70548c426fa08285591d881.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/222d00e31af0da90a4bef61bc6b7c04a7704963c7a39a099ab54cfc09f74389b.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/2479a4dc48a0d274bdcf1322ef5b0af39ce473623f2be2161cae7e0f2d45b3ee.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/24a5e1ed16f44c5a5e404a80754a74dc57d8a1c00fdbe96c28f8127df2a3320a.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/27bc955c1b7742f1c9295398cedb614b06c7fd166d962ad7ffe177a68df9f1ea.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/2834e479c7de626431414d239b1a536c649465c03cde0d3840003e1d8d2dc37b.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/28412aff820aa05808ae429e30a210fed76b111682905ea5a4ed1711ad59e115.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/2996b8d2be2093c1cb5005b8ef8977ed805e78c83db105035914335abbe19d32.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/29f8090ea4c157e4b3f0937c1557d2f3ded79a7cff952cf435a126d0b69139ad.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/2a24273a5532383bcce06393f67c32ad7233a55d577a79e609338f8f534fd777.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/2b5c4bf2b790410a8c88ef4d8f68ef50d8f15f7e39855fe4c38d780021b1ba52.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/2c911b4ad175900360737323072dc1d8498b64b94614cda2bb9ea78c21c27404.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/2e89d8a200b95c73c65d61e67e7f813bb3271dd882a878137e69ce543b19e7f4.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/2ec7f0c62ddea253dcf3944668e1de491311c8cc9eb576967fce0cffc21d3848.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/2f2649b14b2913dba2840c87e397b21201ce2bd4da28833da8e81aa4745c5aef.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/2f6a2b945efe4609cc42a707c1a54bae04920e497d647592837ecb998fac1fad.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/31cb6bb64453673fdeb13f7136ea3efc733a5cff36c55798d10cb2076f98c108.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/3438e5bdb61b136f9290afa78ad2011e51914e20be953d28f616273879184fcb.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/39863969f29f71cec7fdd73e75fae1437e3ace899c29a719d0e2f76892da1f34.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/3b06db66f61be2e59564c5ea81b2024939712906bf6d14937daa3364de42eea3.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/3edc723a953c6ed565a50065c89379777cf11825fdd2b08805d98e701d6a21ed.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/40c6ead53cdf81d802c20cd0d54e212acdd8c9927819dba1d1442f40d38f61a6.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/42abce383eb3636b025a4a7361a856aad04e2dd67dc51e79f1a6ec2d3d19be03.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/42d87f3f8f523391232811981920c4e2fc375c0bfa1c26c9e65c0be3cffebd71.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/478a51d51847440bb712e1e865bcf2caf1d9ac3537ae1823bba89010d84d73e2.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/51d3d61b08b6769cd6781942cf4fe84ff5e796313e074dc44b11e0ac9fdc77d6.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/57f067decc2e44681efd47f0e75daba31190d9339c027ae642f2017a7d042915.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/58c1f0a5a31af0ae4700f6cb0cedca27648bfe9c6d9cead73e381ac56d868606.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/58d92d88672399bc80915aeeb2eabc7911de22d9c77dbae0eed85dd098457d91.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/60bc1555f1e306b46576dce848c5900bb05c8c2513a337aeda0c97842b9c6139.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/664b5f0f8c3939443eff55db1fb0b45a731584f3b08d83fb66e47c5a783eb52b.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/67c8b00a6d7105beab53823b24716fb7bda49c7905f8afcbb5c56e84c9c9f84a.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/6988243a01d2bc3048e55865068fd8415eaca1a3f2608430583501ffbb464981.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/69b73f57df7ef5d5654b9a48779907a6158a1f585af6ffbf284aa462f624098a.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/6aa728f23d5272b5d6debffdea5ceac178b15d32662badc2a80cfa3533a80734.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/7ac270ba4bf00c894efd15771342461862d4e53ee88674098c97577f52086e5e.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/7ae96e6204a1fda35b241286ecf2fce22e5dae91ee4b03f5c193350d81cc246c.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/7b64c155d633b45ecac7f1d0e0751bdf440007ea69c06f43ca3780fe5bee0183.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/7cde0e0a6c9217bac2fbd841bda98409a296633423a1d0b49e4e0222978729a2.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/7dd5f0bae9f898a307afb7dbe4fa13a7b8248a70fd7d95a5be33fd5ca8077fb7.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/7e4b6c6e5db43e75975aab6c2928c9c256105a1f58a2d4d8fe3be2ed48cbc33a.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/82f8ce8a5201346d1428b3d29d0f976414b588a72109e48be0db940880c02406.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/88d688e9aca099b1afc5dd15c937cc67e25f013f84d7ca5a9b41d4244f399def.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/898a135751e59dc27f3ad3c38cce8ea85e21d7ac5b24b6921ccce277e8bbb8eb.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/8c50313074899256cbae85e846e22dce795cea9cbadce23877a503becdb40866.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/8c9007c630a099bc6bfaf0bcd58d34a507966c5b6fa4b6d876e2a753d8007712.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/8e8a0d050b0a13f5d1be87163a547c3e67bf1a62d24c9203819d010a026b1f74.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/91d06066ad2fb5fee4e669038f8d2bed1ed9d93fe1b02582914f680ca187a5ce.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/9485e81350293a615a995ad45e3a86119a6e97321d832e88da6a5972ae8b1a5e.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/94ac5ddba739a713f04864f1089aa21cbfd704e36185d2b9879c4649652fca5a.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/964b21a618485da784987afb2da303cf4368bb82b3019a0ac845fc16fda761a5.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/96c3657dc3bf3e02894bbb52b64eec06e85cde12fb00b33e5484728a023a6f17.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/98e72834d22ff79f00e1bce8f1b061b6729fc879ced8ccd615ec79764bef0d89.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/9e018896580f80e97f67a8750d199146419025ac57aee1f7c80f1742675bd792.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/9f4d7989c45943908981026dd96b3472d2f7c73a98fd8ea1e9cd7c6ed5d8c7b3.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/a06624b94e943195b3f637cd3d0440e5d788e4fb0d0eaeb5450ff142f67372be.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/a08cf8f30f02aa177256cacdeff798d2e1f8cd107e1a72848db412519ba86d19.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/a0f2a576ab1da51a0db61bac59a50e0db1b18227760c21a7453225424f10b19e.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/a166ce20ff9fba79c8b63b77aef9a3994f28cffd86927954651470c57f74fdf0.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/a22ddbefc4db462d67174294ac7343140678a98e280f61de3c08be2f0d44d374.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/a2b358730b5532844dc50faa380ee4ddc355fb9c0478241fdc89aeb4966bfa9f.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/a31e0e42422823103db37bdc590d090ea2f447a0c79c0293297b16898130998f.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/a4360a371664f456012474a98fe29d58e29023d0dd2551fd6dbd7f82ffd33a49.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/a89bb2406dd9a7ba0041f037458afb047c7eed95773e01c0ec4971f3d3b27dea.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/aa1701663f0b547bec72c7f7495d4b7528abe2ae08fadc6bc6799bca6aa27c9c.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/aa65db92ab9fdcb1073c8119427bbe42e1703207bec58edd9ba6d34ac3d18687.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/aa7949dfe71fe010f67d6c0916e50395e8953a34b4efbf8de7e1d36359167c86.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/ac6b164655563c20aff8026fd1c36c156341703c58b268edd42d880dda4d0d2e.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/b0ae7c65553e92d0f1490e43d03deffa693aa3d8e792058b3cc3ab33ff257352.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/b1b4c21028e8aecb004926916873ab97ce25a8620835561b16794f5a43245a0b.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/b428fa3a1cebd40be9b225c977be0dfbadcd1ad2af82f30d94e461c8c8d0156a.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/b49661a080766bddb21756f5cbfd378ff5103b4170369708a62854819841d64f.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/bb1d207935119f5181743816ba818e8b915611081ac45349c40a3d37e8839497.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/bbdee175350e0cb8ee8e9a449e8708a8439ddd9391c0947bba5c0d9c79dff6c3.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/bc2e5cc0568de1739283d6bb2c43cc857f7b6b133771d83be78b2b0ac72402f9.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/bd1f40384a601f306f1a09347442edfd12ffcdb317595c209b31572ddb1c90bb.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/be5700c8def8de2742d8b4145bd0b2906c9389611bd7855433767697fab0e090.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/be9c7604ed2b3412e48363f6f0c94e9f6833c147b88281498aff90e7ccfee58d.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/be9cf1d947f515a7bb1f96b4c62f8133c3e6ce26c284edde30ffddbae8dd5202.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/bffd068cb3ea9a971f2dfbdcae8346a88d1d60361ad16bf0b2367cb2954d9990.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/c190356d10b97b1e08014e6f060ade5bc39f9176af12f8edfec62676897dcdec.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/c4c40ad5d272bb8d2b999ba62156d318befc739bb8cb4d711d992eec88472788.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/c6eea30f52b839adf0912ba21b60a5f705c32cb8d93b13ce245bde833cb08c31.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/c72ae59c4482ba80ba59ab31e15a830266b3ca016d2678b83f6961ca28fd1a51.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/ca440c62eb3b416da690e4a6516703b0f7a2488d13f6449104bb268cd6f71040.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/cab57ca57fa066e2a529de7b6123bbed6b36cd977d93d79dce208f0f43ae2253.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/cb747252f29173da19a2c36fa9d655a4399f03ce62a92b4698b79b1cfed0777f.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/cbdbec8d34170b5d4ea1c4b6897f4ab6fa1bbf635796d45b50d1f0a8233dbe4f.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/ce82d817683fdabb0e136219f61c7534611e5f680d376232fd3e2a2eaed394f3.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/cf01b7c96a966213271ab573e62ba98252efdc22e1fe12ed7723f94108f1c1ba.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/cfebb50d995f1066825c5fc9752e221d180329bc03406e85c40a734126a3b88c.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/d014dcc57d525e7d385f0756bd064a8a425c103a8ab8dc16ddee74ecc575b90a.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/d0afcf94d601e7180ecd8fc3fc9f2141fdc132859402f396615b0e06e477ff6c.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/d0f2403dae5a56ffe3b1dd060a0e88460ab41d419098b69f76792bd4c3c7395e.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/d268cb0d620e88b5f9c54097bc6a395f8639a5a40423f237714e2b04f78c1efb.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/d3f4a92826f9010d472e98f79c8a17e8d7b05f28fa59fdea10f51a6c9d70d8a2.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/d5744f8499ba05d0753563bd26ffd6dc4292a5127bc084969a1c1ad3a82534e9.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/d5e31105d8295695a2d0e7efb0d4503bd4bd0bbbec6c84ef7833c97051e64ab9.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/d8c22a833638d1db95bd40e0a6c9e25c0f53dbf71764cf84c4dfe221f3bf093d.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/dcbd289b34b8dfe1d0a9c3a3120b9a3bd5f0fd9bea8dcddcb6c3d0c8e3588b0b.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/ded25f0682ade868ceb2b16e60c4d92bcc90345e9ede8ff26361059b26cf3e29.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/e1b65fc28cf6cf5b60779ec3f6bc621226b5d988f26cb8bc5bb9f716514c7693.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/e2adbc9ad0468349d7e07f36ac1a8d16ef3d8b3aaf3e1660c5db8ef881b67518.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/e8042324c8680546fc144d1476726f3d7565f6fa45ab44a0c3768f0b7b62b6e9.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/e9e697a21bf01694dce16074fcb16d92c33e63d3368b086669306b3525af690f.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/e9ed806cc34b2644de53695c2e13adf697ddfd4b52a09d884c7d7c229e9297b0.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/eaa74ef2500527bd7c9bbeb69462324eb20ac1016ce631e184e1c7c21d5103a0.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/ed50cd1e439a07fb3e3dfb8aaa63a06b075dfdba6e21335454a52afad0f7a781.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/ef391e2a493d42ba0cdc93be246a938b950b1c4723eb70f3dd6e5c8fad1ec3d8.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/ef6ac6a5b8d533509e601f297dc41e594387224c7d7d5b36997de4493bf3b8ec.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/efe5d9098ccf390fc5f43e5b6e16f48408ce82cdf1f6aebbcedad27a52ada4e1.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/f4a559174808d014d374f237ca1b83cffd3fdf97395b8ab253eb7f99f0b9eb10.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/f537e37a984d0d06e5df8c50a971d2ab8064c3a724baedc4afc398a2ab6f7bcf.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/f56bf93ae2df2cb71ccee6f86c4919f14d4524b6c20437d6c7fe99b5813b8f79.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/f7641cd6f268cc6dc9bb93ea26f41f32ad5d601c27ebfdbe147c4f8dd0d110a1.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/f7aa7c8992f8bd86909cf0104e7133af73b7effee194c21afc04d1cf505a46e2.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/f8a04343c5af8532144610f2e335b3a92cd38ed08dcc19b2e3d38744fe5879a6.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/f932e5e65769a119ef275df8dd53156398f6cfd8bbe5bb0be63dd1bdd90528b6.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/fabef3d4525e30cd88220abd6c2f9382526e203fcad111775fde9ff93e766ff8.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/fd322fa6c333ce070aac7611ccfb0e060837b9314fc20e32be857cab9f1e474d.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/fd8ec2d79b7d4c83ae12f7c291ec8158df6d823c2a2ecd3e8f69aa6eff584e8a.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/fdb7c0b7a8ac6c21691c7c240476cf61b0baecdbb45b653498bb6563cef2aaa8.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/fe092ad72cd4ca9907b09bd4fa5217a4fb792c5ae1372fbe3b7b5f4cb9c2988d.json` | JSON |
| `graphify-out/cache/ast/v0.9.92-s17-g97e5a2916848/fff65aa0653cf0cda0c9a0bf06fd4fc8cf9cc37af596af08cac0b16437995944.json` | JSON |
| `graphify-out/cache/stat-index.json` | JSON |
| `graphify-out/graph.html` | HTML |
| `graphify-out/graph.json` | JSON |
| `graphify-out/GRAPH_REPORT.md` | MD |
| `graphify-out/manifest.json` | JSON |
| `hero-concepts/hero-01-living-scada.html` | HTML |
| `hero-concepts/hero-02-boot-sequence.html` | HTML |
| `hero-concepts/hero-03-field-vs-control.html` | HTML |
| `hero-concepts/hero-04-kinetic-type.html` | HTML |
| `hero-concepts/hero-05-constellation.html` | HTML |
| `hero-concepts/hero-06-midnight-aurora.html` | HTML |
| `hero-concepts/hero-07-blueprint.html` | HTML |
| `hero-concepts/hero-08-mission-control.html` | HTML |
| `hero-concepts/hero-09-night-watch.html` | HTML |
| `hero-concepts/hero-10-industrial-editorial.html` | HTML |
| `hero-concepts/hero-11-night-split.html` | HTML |
| `hero-concepts/hero-12-daybreak-cycle.html` | HTML |
| `hero-concepts/hero-13-clean-flow.html` | HTML |
| `hero-concepts/hero-14-iso-facility.html` | HTML |
| `hero-concepts/hero-15-pipeline-journey.html` | HTML |
| `hero-concepts/hero-16-daylight-ops.html` | HTML |
| `hero-concepts/hero-17-safety-bold.html` | HTML |
| `hero-concepts/hero-18-ops-map.html` | HTML |
| `hero-concepts/hero-19-instrument-wall.html` | HTML |
| `hero-concepts/hero-20-chaos-to-calm.html` | HTML |
| `hero-concepts/hero-21-all-conditions.html` | HTML |
| `hero-concepts/hero-22-signals-journey.html` | HTML |
| `hero-concepts/hero-23-buried-cutaway.html` | HTML |
| `hero-concepts/hero-24-photo-to-pid.html` | HTML |
| `hero-concepts/hero-25-lact-skid.html` | HTML |
| `hero-concepts/hero-26-pig-pov.html` | HTML |
| `hero-concepts/hero-27-hydraulic-profile.html` | HTML |
| `hero-concepts/hero-28-console-pov.html` | HTML |
| `hero-concepts/hero-29-zoom-dive.html` | HTML |
| `hero-concepts/hero-30-tankfarm-dusk.html` | HTML |
| `hero-concepts/hero-31-relay-race.html` | HTML |
| `hero-concepts/hero-32-jackpot.html` | HTML |
| `hero-concepts/hero-33-hype-reel.html` | HTML |
| `hero-concepts/hero-34-thermal-torch.html` | HTML |
| `hero-concepts/hero-35-mega-gauge.html` | HTML |
| `hero-concepts/hero-36-alarm-zapper.html` | HTML |
| `hero-concepts/hero-37-glitch-slam.html` | HTML |
| `hero-concepts/hero-38-story-cuts.html` | HTML |
| `hero-concepts/hero-39-particle-morph.html` | HTML |
| `hero-concepts/hero-40-big-red-button.html` | HTML |
| `hero-concepts/hero-41-split-flap.html` | HTML |
| `hero-concepts/index.html` | HTML |
| `index-hero.html` | HTML |
| `index-update.html` | HTML |
| `index.html` | HTML |
| `js/main.js` | JS |
| `OPS Automation Capabilities.html` | HTML |
| `OPS Automation Services Overview.html` | HTML |
| `OPS Control Room Capabilities.html` | HTML |
| `OPS Control Room Services Overview.html` | HTML |
| `Plans/Site_Upgrade_Concept.html` | HTML |
| `Plans/Website_Architecture.html` | HTML |
| `README.md` | MD |
| `robots.txt` | TXT |
| `site-upgraded.html` | HTML |
| `sitemap.xml` | XML |
| `skills-lock.json` | JSON |
| `winners.json` | JSON |
