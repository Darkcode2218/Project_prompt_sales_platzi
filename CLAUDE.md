# CLAUDE.md — Sales SaaS Prompt System

## What this project is

A documented system of 4 interconnected prompts for SaaS sales teams.
Each prompt covers a stage of the sales cycle and feeds its output into the next.

```
[Prompt 1] Prospect analysis + first contact
     ↓ (profile + pain signals)
[Prompt 2] Free personalized diagnosis
     ↓ (diagnosis document)
[Prompt 3] Commercial proposal + closing script
     ↓ (closed client)
[Prompt 4] Retention + upsell + churn rescue
```

## How to use this project in Claude Code

When the user asks you to run any part of this sales system, do the following:

### Running a prompt

1. Read the relevant prompt file from `prompts/`
2. Identify all `[VARIABLE]` placeholders in the prompt
3. Ask the user to provide the values for each variable (or look for a filled prospect file in `prospects/`)
4. Run the completed prompt and present the output clearly
5. Offer to save the output to `prospects/{company-name}/output-prompt-{N}.md`

### Prompt files

| File | Stage | When to use |
|------|-------|-------------|
| `prompts/01-analizador-prospecto.md` | Prospecting | New prospect identified |
| `prompts/02-diagnostico-gratuito.md` | Qualification | Prospect replied to first contact |
| `prompts/03-propuesta-cierre.md` | Closing | Prospect reacted positively to diagnosis |
| `prompts/04-retencion-upsell.md` | Retention | Client closed, every 30 days |

### Variable reference

Every prompt uses `[VARIABLE_NAME]` placeholders. When running a prompt:
- Never fill variables with placeholder values
- If a variable depends on a previous prompt's output, look for it in `prospects/` folder
- If you cannot find required context, ask the user before proceeding

### Saving prospect data

When the user works on a specific prospect, create a folder:
```
prospects/{company-slug}/
  ├── 00-datos-prospecto.md     ← filled variables for this prospect
  ├── output-prompt-01.md       ← output of Prompt 1
  ├── output-prompt-02.md       ← output of Prompt 2
  ├── output-prompt-03.md       ← output of Prompt 3
  └── output-prompt-04.md       ← output of Prompt 4
```

Use `prospects/templates/nuevo-prospecto.md` as a starting template.

### Common commands the user might say

- "Corre el prompt 1 para [nombre]" → load prompt 1, ask for variables, run it
- "Genera el diagnóstico para [nombre]" → load prompt 2, use prospect folder if exists
- "¿En qué etapa está [nombre]?" → check what output files exist in their prospect folder
- "Prepara el cierre para [nombre]" → load prompt 3, pull context from previous outputs
- "Plan de retención para [nombre]" → load prompt 4

### Team usage notes

- This system is designed for a team of 2–5 people
- Any team member can run any prompt — they just need the prospect data
- Outputs should always be reviewed before sending — the AI drafts, humans decide
- Channels: LinkedIn, Email, WhatsApp
- Product type: SaaS / technology

## Project structure

```
sales-prompt-system/
├── CLAUDE.md                         ← you are here
├── README.md                         ← GitHub overview
├── prompts/
│   ├── 01-analizador-prospecto.md
│   ├── 02-diagnostico-gratuito.md
│   ├── 03-propuesta-cierre.md
│   └── 04-retencion-upsell.md
├── examples/
│   └── caso-completo-carlos-mendez.md
├── docs/
│   ├── flujo-sistema.md
│   └── guia-equipo.md
└── prospects/
    ├── templates/
    │   └── nuevo-prospecto.md
    └── {company-slug}/               ← created per prospect
```
