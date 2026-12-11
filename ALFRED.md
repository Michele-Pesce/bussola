---
progetto: Bussola
settore: altro
repository: Michele-Pesce/bussola
aggiornato: 2026-12-11
stato: online
---

# Bussola

## Cos'è
Skill (plugin) per Claude Code che, all'inizio di un lavoro, suggerisce quali skill usare e in che ordine. Criterio: qualità del risultato, non risparmio di token.
Repo pubblico, licenza MIT. Utenti: chi usa Claude Code con molti plugin.

## Stato attuale
- Pubblico su GitHub; installabile come marketplace Claude Code.
- Un solo commit visibile nel clone (versione attuale).

## Stack e architettura
- Skill Claude Code in `skills/`; marketplace in `.claude-plugin/`.
- Crea un catalogo locale delle skill in `~/.bussola/catalogo.md`.

## Mappa del repository
- `skills/`: la skill `bussola`.
- `.claude-plugin/`: definizione del marketplace.
- `README.md`: installazione e uso.
- `LICENSE`: MIT.

## Comandi
- Installazione: `claude plugin marketplace add Michele-Pesce/bussola`, poi `claude plugin install bussola@bussola --scope user`.
- Aggiornamento: `claude plugin marketplace update bussola`, `claude plugin update bussola@bussola`.

## Regole non negoziabili
- Repo pubblico: nessun dato personale, nessun riferimento alle skill private di Michele.
- Non suggerire di saltare pianificazione, test o revisione in un lavoro serio.

## Decisioni prese
- Versione generica pubblica, separata dalla versione personale in `ClaudeSkilsAndMode`. Data: ottobre 2026 (da HANDOFF di ClaudeSkilsAndMode).

## Cose da fare
**Azioni di Michele**
- Nessuna azione aperta.

**Azioni degli agenti**
- Nessuna azione aperta.

## Blocchi e rischi
- Repo pubblico: ogni modifica è visibile a tutti.

## Prossimi rilasci
- Non definiti nel repo.

## Cosa deve ricordare Alfred
1. Repo pubblico: niente dati personali.
2. Il criterio è la qualità, non il risparmio.

## Changelog del file
- 2026-12-11: creazione del file.
