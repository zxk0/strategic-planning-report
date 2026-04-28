# Strategic Planning Report Generator

> A WorkBuddy skill for generating structured DOCX strategic planning reports — from external environment analysis to internal strategy to execution planning.

[English](README_en.md) | [中文](README.md)

---

## 9-Module Architecture

| Category | Modules | Content |
|----------|---------|---------|
| **External Environment** | Modules 1–3 | National policy / Industry insights / Competitor analysis |
| **Internal Environment** | Modules 4–6 | Business overview / Product planning / R&D |
| **Strategy Execution** | Modules 7–9 | Key initiatives / Budget planning / Performance plan |

## Features

- **Policy Data Collection** — Scrape documents from State Council, NDRC, MIIT, etc.
- **Industry Insights** — Gartner/IDC reports, tech trends, market size
- **Competitor Analysis** — Multi-dimensional comparison tables, differentiation opportunities
- **Internal Review** — Business unit SWOT, product matrix, tech stack assessment
- **Key Initiatives Derivation** — Generate 3–5 year key actions based on internal/external analysis
- **Budget Planning** — Sales/R&D budget breakdown, five-year plan
- **Performance Plan** — Department KPIs, key position performance, review mechanisms
- **Professional DOCX Output** — Cover page, TOC, headers/footers, professional table styling

## Output Formats

- **DOCX** — Word professional version, directly editable/printable/sharable
- **Markdown** — Easy version control

## Trigger Phrases

Strategic planning, corporate strategy report, five-year plan, strategic analysis, competitor analysis report, industry insights, policy analysis, enterprise strategic planning, business planning, R&D planning, budget planning, performance plan

## Usage

In WorkBuddy, say:
```
Generate a strategic planning report for [company name], industry is [industry], main competitors are [A,B,C]
```

## Project Structure

```
strategic-planning-report/
├── SKILL.md                      # Skill definition
├── README.md                     # Chinese version
├── README_en.md                  # This file
├── scripts/
│   └── generate_report.py        # DOCX report generation script
├── templates/
│   ├── external-env-template.md  # External environment template
│   ├── internal-env-template.md   # Internal environment template
│   └── execution-template.md     # Execution template
└── references/
    └── data-sources.md           # Data source reference
```

## Dependencies

```bash
pip install python-docx
```
