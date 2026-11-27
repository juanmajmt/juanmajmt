# WhatsApp operations platform — case study

**Pehuenche S.A.** · passenger transport company, ~200 employees · in production since October 2026  
Design, development and deployment: **Juan Manuel Trasarti** · [Versión en español](README.es.md)

> This repository is a **showcase**: it explains the system and shows selected pieces of real code.
> The full repository is private ([see why](#what-is-not-public-and-why)). All screenshots use **test data**. The interface is in Spanish.

## The problem

Bus drivers reported vehicle faults in WhatsApp groups. At the end of the day, one person read everything, sorted it by hand and forwarded it to the right department. A bus leaking oil could wait hours before the workshop found out.

## The solution

Drivers still write on WhatsApp, by text or voice note. The system transcribes, classifies and puts the case on the right department's screen **in seconds**. If it is urgent (a stranded bus, an accident), it alerts the mechanic on duty right away.

```mermaid
flowchart LR
  CH["Driver<br/>WhatsApp (text or voice)"] --> META["WhatsApp Business<br/>Cloud API (Meta)"]
  META -- webhook --> N8N["n8n<br/>26 workflows"]
  N8N -- audio --> WH["Whisper<br/>transcription"]
  N8N -- text --> LLM["Claude API<br/>classification"]
  N8N <--> PG[("PostgreSQL<br/>business rules<br/>and audit log")]
  PG <--> PANEL["Web app (PWA)<br/>Node.js / Express"]
  PANEL --> TALLER["Workshop · Washing · Inspection<br/>Admin · TV dashboards"]
  N8N -- replies and alerts --> META
  PANEL -- Web Push --> TALLER
```

## Design decisions

- **"The database decides, n8n transports."** All business logic lives in PostgreSQL functions. n8n only connects services, so workflows stay simple and the logic is tested without n8n.
- **n8n workflows are never edited by hand.** They are generated, versioned in Git and imported by a script that backs up, publishes and verifies ([`importar_flujos.sh`](code/importar_flujos.sh)).
- **AI is validated before it is trusted with a decision.** Every prompt or model change goes through a regression on real cases ([`correr_regresion.py`](code/correr_regresion.py)). When the model is unsure, the case goes to a person.
- **Nothing is switched off until the new thing is proven.** The system was rolled out group by group, with the old channels running in parallel.
- **Everything leaves a trail.** Every action is logged: who, when and what changed.

## In numbers

| | |
|---|---|
| Commits | 1,035 |
| n8n workflows | 26 |
| Database versions (patches, each with its rollback) | 44 |
| Web app screens | 37 |
| Orchestrator test scenarios | 685 |
| Classifier regression | 98 real cases, 3 runs per change |
| Running cost | about US$30 per month |

## What it looks like

| Workshop: pending cases | Workshop TV dashboard |
|---|---|
| ![Workshop](screenshots/taller.png) | ![Workshop TV](screenshots/tv_taller.png) |

| WhatsApp usage: what is sent and what it costs | Rollout stages: the company joins group by group |
|---|---|
| ![WhatsApp usage](screenshots/consumo_whatsapp.png) | ![Rollout stages](screenshots/etapas_piloto.png) |

| "My schedule": each driver's shifts | Scheduled reports | Service schedule on TV |
|---|---|---|
| ![My schedule](screenshots/mi_diagrama.png) | ![Scheduled reports](screenshots/reportes_programados.png) | ![Schedule](screenshots/tv_diagrama.png) |

## One example: changing models without breaking production

In November 2026 the provider was retiring the model that classified the messages. Before migrating, I ran the regression on the new model:

```
SUMMARY OF 3 RUNS
  run 1: 94 of 98 correct
  run 2: 96 of 98 correct
  run 3: 95 of 98 correct
  cases whose result changes between runs: 2
  cost per message: US$0.0023 to 0.0027 (before: US$0.005)
```

The new failures were minor and none affected urgent cases. I deployed it a week before the retirement, with a one-line rollback, and the failing rules went into the next version of the prompt.

## The code in this repository

| File | What it shows |
|---|---|
| [`code/importar_flujos.sh`](code/importar_flujos.sh) | Command-line deployment of n8n workflows: validates, backs up, imports, publishes, restarts and verifies each workflow. |
| [`code/correr_regresion.py`](code/correr_regresion.py) | Classifier regression against the API: several runs, comparison with the previous run, cost and cache usage. |
| [`code/backup_cifrado.sh`](code/backup_cifrado.sh) | Daily database backup, encrypted with a public key, with manifest and verification. |
| [`code/verificar_entrega.py`](code/verificar_entrega.py) | Pre-install check of every release: the package is complete and matches what was tested. |

Code comments and identifiers are in Spanish, the working language of the company.

## What is not public, and why

This system runs a real company's daily operations, so most of it has to stay private. Here is what is missing from this repository, the reason, and what I can show instead.

| Not public | Why | What I can show instead |
|---|---|---|
| **The n8n workflows** (26 JSON files) | The classifier prompt is embedded in them, and it quotes real driver messages. They also expose the production webhook layout. | The deployment script in this repo, the architecture diagram above, and a live walkthrough of the workflows in n8n. |
| **The classifier prompts and the 98 regression cases** | They are real WhatsApp messages from employees: names, bus numbers, incidents. Publishing them would breach their privacy. | The regression runner in this repo and the summary of its results. |
| **The database schema and business logic** (44 patches of PL/pgSQL) | It is the core of the product and belongs to the company. It also documents how alerts, permissions and audit work in production. | The design principle ("the database decides"), and a screen-share of selected functions. |
| **The web app source** (Node.js/Express, 37 screens) | It is a live, internet-facing application with 2FA and role permissions. Publishing its routes and internals would help an attacker. | Screenshots with test data, and a live demo with a test account. |
| **Deployment and incident runbooks** | They contain server paths, ports, recovery steps and the known limits of the system. | The release checker and backup script in this repo; the method described above. |
| **Production data and commit history** | Operational records of a real company and its staff. | Aggregate numbers only (see "In numbers"). |

For an interview I can demo the live system with test data and walk through the full private repository on a screen-share.

## Stack

n8n · WhatsApp Business Cloud API (Meta) · Claude API · Whisper · PostgreSQL (PL/pgSQL) · Node.js / Express · Web Push · Docker · Caddy · Linux · Git · Claude Code

## Contact

Juan Manuel Trasarti · trasartijm@gmail.com · [LinkedIn](https://www.linkedin.com/in/juan-manuel-trasarti-33bb963b8/)  
I can demo the live system and walk through the full repository in an interview.

---
© 2026 Juan Manuel Trasarti. Published as a work sample; not open source and not intended for reuse.
