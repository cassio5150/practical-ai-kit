# Practical AI for Small Business

A free, trilingual (English, Spanish, Portuguese) learning track on AI for small businesses and the people who work in them, in two levels. English is the primary language; every page switches to Spanish or Portuguese with one click.

Start at [`index.html`](index.html), the home page of the track.

| Level | Name | For | Format | Open |
|---|---|---|---|---|
| 1 | Practical AI | Owners and teams at businesses with 5 to 50 people | 5 modules of 9 stops each + safe-use checklist | [`kit/index.html`](kit/index.html) |
| 2 | Build with AI | People who already use AI and want to build a real app | 8 sessions of 9 stops each, one guide project from spec to a live app | [`build-with-ai/index.html`](build-with-ai/index.html) |

**Status:** prototype under review. PDF guides and videos will follow.

## Level 1: Practical AI

Five modules, each a path of nine stops: a warm-up question, short lessons with checks, a comparison table, hands-on experiments to run in a real AI tool, a real-life situation, a six-question quiz and a wrap-up with a glossary and team discussion questions. Plus a 12-item AI safe-use checklist.

The course text lives in `kit/content/` (`en.js`, `es.js`, `pt.js`), one file per language with the same structure.

| Module | Topic | DOL AI Literacy Framework area | Hands-on practice |
|---|---|---|---|
| 1 | Understand AI | Understanding AI Principles | Three experiments showing what an assistant does well and where it fails |
| 2 | Find uses in your business | Exploring AI Uses | Score your own weekly tasks and time one of them |
| 3 | Ask the right way | Directing AI Effectively | Vague vs. clear requests, plus five templates to keep |
| 4 | Check the answers | Evaluating AI Outputs | Review a draft against a business's rules; verify a source, a summary and a sum |
| 5 | Use AI responsibly | Using AI Responsibly | Remove private details from a note and draft a one-page AI policy |

The [safe-use checklist](checklist/) follows the four functions of the NIST AI Risk Management Framework: govern, map, measure and manage.

## Level 2: Build with AI

Eight sessions for people who already use AI assistants and want to build something real. No programming background is needed. Each session is a path of nine stops (lessons with checks, a table, hands-on work, a practice or real-life situation, a quiz and a wrap-up with a deliverable), and every session works on the same guide project: a quote app for Brilho Clean, a fictional cleaning business in Orlando.

| Session | Topic | Deliverable |
|---|---|---|
| 1 | From problem to spec | A one-page specification with a success metric |
| 2 | How a web app works | You can find the business rules in the code |
| 3 | Build version 1 with AI | Version 1 running in the browser |
| 4 | Version control with GitHub | A repository with history and a README |
| 5 | Test and debug | A test table with every case passing |
| 6 | Save the requests | Requests saved to a Google Sheet, with a privacy note |
| 7 | Put AI inside the app, safely | An AI draft reply for the owner to review, with the key on the server and cost limits |
| 8 | Go live, measure and improve | The app live, three user tests and a ranked list of improvements |

The guide project is in [`build-with-ai/example/`](build-with-ai/example/):

- [`v1/index.html`](build-with-ai/example/v1/index.html): the calculator from sessions 3 to 5. Its prices were checked against six hand-calculated test cases.
- [`index.html`](build-with-ai/example/index.html): the finished app, with a request form. With no backend configured it runs in demo mode and sends nothing.
- [`backend/Code.gs`](build-with-ai/example/backend/Code.gs): the Google Apps Script that validates each request, recalculates the price on the server, saves a row to a sheet and can ask an AI model for a draft reply. The API key is read from script properties and never appears in the code. Its logic was tested with simulated requests, including ten kinds of invalid input; it has to be deployed in your own Google account to run.

Course text lives in `build-with-ai/content/` (`en.js`, `es.js`, `pt.js`).

## How to use it

- **Online:** open [`kit/index.html`](kit/index.html) or [`build-with-ai/index.html`](build-with-ai/index.html) in any browser. Each is a single file with no installation and no tracking; the language switch is at the top.
- **In a class:** each level 1 module works as one workshop session, with the hands-on experiments done together. Level 2 runs as a series of eight sessions.
- **On paper:** print the checklist in the language your team uses.

## Built on

- U.S. Department of Labor, [AI Literacy Framework](https://www.dol.gov/agencies/eta/advisories/ten-07-25) (Training and Employment Notice 07-25, February 13, 2026): the five modules follow its five foundational content areas, with hands-on practice in each, as its delivery principles recommend.
- NIST, [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework): the checklist follows its four functions.

- GitHub Docs, [Quickstart for GitHub Pages](https://docs.github.com/en/pages/quickstart): the publishing steps in level 2, session 8.
- Google, [Apps Script web apps](https://developers.google.com/apps-script/guides/web): the backend in level 2, session 6.

All businesses, people and phone numbers in the exercises and examples are fictional. Nothing in this track is for sale.

---

### Português

Trilha gratuita de IA em português, inglês e espanhol, em dois níveis. Nível 1, IA Prática (`kit/index.html`): cinco módulos de nove paradas, com lições, experiências práticas e quiz, e um checklist de uso seguro, para donos e equipes de pequenas empresas. Nível 2, Construa com IA (`build-with-ai/index.html`): oito encontros para quem já usa IA e quer construir um app de verdade, testado, publicado, que salva pedidos e usa IA com controle.

### Español

Ruta gratuita de IA en español, inglés y portugués, en dos niveles. Nivel 1, IA Práctica (`kit/index.html`): cinco módulos de nueve paradas, con lecciones, experimentos prácticos y cuestionario, y una lista de uso seguro, para dueños y equipos de pequeñas empresas. Nivel 2, Construye con IA (`build-with-ai/index.html`): ocho sesiones para quienes ya usan IA y quieren construir una app real, probada, publicada, que guarda solicitudes y usa IA con control.

---

Created by Cassio Gainett. Licensed under [CC BY 4.0](LICENSE): free to use, share and adapt with credit.
