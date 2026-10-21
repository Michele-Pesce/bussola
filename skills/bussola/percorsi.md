# Percorsi

Ogni percorso indica i **ruoli** da coprire, in ordine, per un lavoro **medio**. Per ogni ruolo:

- **Base** è ciò che Claude Code offre di suo, sempre disponibile;
- **Meglio** sono esempi di skill da plugin pubblici diffusi. Sono solo esempi: usa la skill
  installata più adatta a quel ruolo, guardando catalogo ed elenco della sessione.

Per un lavoro piccolo togli i passi segnati *(medio+)*; per uno grande o ad alto rischio aggiungi
quelli segnati *(grande)* o *(rischio)*. ✋ = si attiva solo scrivendola.

## 1. Nuovo progetto, da zero

1. **Pianifica (obbligatorio).** Base: modalità piano (Shift+Tab), chiedendo a Claude di
   intervistarti finché non restano dubbi e di scrivere un documento di progetto nel repo.
   Meglio: `/grill-with-docs` ✋ o `/grill-me` ✋ (mattpocock-skills), o un'altra skill di
   intervista o specifica.
2. **Struttura** *(medio+)*. Base: chiedi tipi, moduli e cartelle prima del codice. Meglio:
   `/architect` ✋ (pstack), `engineering:system-design`.
3. **Ticket** *(grande)*. Meglio: `/to-tickets` ✋ (mattpocock-skills, dopo
   `/setup-matt-pocock-skills` ✋).
4. **Costruisci.** Base: una parte alla volta, ognuna con i suoi test. Meglio: `/tdd`,
   `/implement` ✋.
5. **Interfaccia** (percorso 5) e **rilascio** (percorso 6).

- **Salto di qualità:** un prototipo usa e getta della parte più incerta prima di costruirla
  (`/prototype`, o chiedilo esplicitamente).
- **Non usare:** due interviste di pianificazione una dopo l'altra.
- **Modalità:** niente risposte compresse durante la pianificazione.

## 2. Nuova funzionalità in un progetto esistente

1. **Allinea.** Base: modalità piano. Meglio: `/grill-with-docs` ✋; per una cosa piccola
   `/sharpen` ✋ (pstack).
2. **Specifica** *(medio+)*. Meglio: `/to-spec` ✋, poi `/to-tickets` ✋.
3. **Costruisci.** Meglio: `/tdd`.
4. **Rivedi.** Base: `/code-review`. Meglio: una review che confronti il codice con la
   specifica (`mattpocock-skills:code-review`). *(rischio)* in più una review di sicurezza:
   `/security-review`, o `/vibe-security` se installata.
5. **Prova dal vivo.** Base: `/run`.

- **Salto di qualità:** cercare cosa può rompersi fuori dal diff prima del merge
  (`/blast-radius` ✋ di pstack, o chiedilo esplicitamente).
- **Non usare:** più di una review generica sullo stesso diff.

## 3. Bug o comportamento sbagliato

1. **Diagnosi.** Base: prima un comando o un test che riproduce il bug, solo dopo le ipotesi.
   Meglio: `/diagnosing-bugs`, `engineering:debug`.
2. **Correzione** minima, con un test di regressione.
3. **Dopo** *(medio+)*: cosa avrebbe evitato il bug. Meglio: `/retro` ✋.

- **Salto di qualità:** il test che fallisce prima della correzione e passa dopo.
- **Non usare:** due skill di debug sullo stesso bug.
- **Modalità:** sforzo alto per la diagnosi.

## 4. Refactor, pulizia, debito tecnico

1. **Mappa.** Meglio: `/improve-codebase-architecture` ✋, `/ponytail-audit`,
   `engineering:tech-debt`. Una sola.
2. **Esegui.** Base: test verdi prima e dopo ogni passo. Meglio: `/safe-refactor`.
3. **Rivedi.** Base: `/code-review`; per la pulizia `/simplify`.

- **Non usare:** `/simplify` e un'altra skill di refactor sulla stessa modifica.

## 5. Interfaccia: nuova o restyling

1. **Direzione.** Meglio: `/design-taste-frontend` (taste-skill), `/impeccable shape`; per un
   sito esistente `/redesign-existing-projects`.
2. **Esplora** 2 o 3 varianti radicalmente diverse e confrontale prima di scegliere. Meglio:
   `/prototype`, o chiedilo esplicitamente.
3. **Costruisci** nella direzione scelta.
4. **Rifinisci.** Meglio: `/impeccable critique`, poi `/impeccable polish`; per il telefono
   `/impeccable adapt`.
5. **Robustezza** *(medio+)*. Meglio: `/impeccable audit`, `/impeccable harden`.

- **Salto di qualità:** il passo 2.
- **Non usare:** più direzioni stilistiche insieme.

## 6. Prima di pubblicare

1. **Sicurezza.** Base: `/security-review`. Meglio, per app con login, database o pagamenti:
   `/vibe-security`.
2. *(rischio)* **Checklist di rilascio** con migrazioni e ritorno alla versione precedente.
   Meglio: `engineering:deploy-checklist`.
3. **Commit e push** a sforzo basso.

## 7. SEO e prestazioni di un sito

1. **Audit** del sito: `/seo-audit` (claude-seo) o `marketing:seo-audit`, uno solo; una pagina
   sola: `/seo-page`.
2. **Strategia** *(medio+)*: `/seo-plan`, `/seo-cluster`.
3. **Correzioni** solo su ciò che l'audit ha segnalato.
4. **Prestazioni:** `/web-perf` (cloudflare), oppure Lighthouse.

## 8. Pubblicità a pagamento

- Strategia e numeri prima di spendere (`/ads-plan`, `/ads-math`), pagina di atterraggio
  controllata (`/ads-landing`), poi audit delle campagne attive (`/ads-audit`).
- **Non usare:** skill che modificano campagne reali senza aver rivisto la bozza.

## 9. Testi: README, CV, post, email

- Scrivi direttamente, o con `engineering:documentation` per la documentazione tecnica.
- Pulizia del tono "da AI": `/no-ai-slop` o `/unslop`, una sola.
- **Modalità:** niente risposte compresse.

## 10. File da consegnare: Word, PDF, Excel, slide

- Le skill per formato (`docx`, `pdf`, `xlsx`, `pptx`), se le hai.

## 11. Ricerca e decisioni tecniche

- **Ricerca:** `deep-research` o `/research`, una sola. Base: un subagente in background che
  legge e riassume, così il contesto principale resta pulito.
- **Decisione:** una scheda con alternative e conseguenze. Meglio: `engineering:architecture`.

## 12. Dati e SQL

- Meglio: le skill `data:*` (esplorare la tabella, scrivere la query, controllarla prima di
  condividerla).

## 13. Video e animazioni

- Meglio: `hyperframes` e le sue skill. È un plugin pesante: tienilo spento quando non fai video.

## 14. Lavoro meccanico: commit, push, deploy, rinomine

- Nessuna pianificazione, sforzo basso. È il caso in cui ridurre token non costa qualità.

## 15. Capire, studiare, riprendere il filo

- Base: chiedi una spiegazione passo passo, con esempi presi dal codice. Meglio: `/teach` ✋,
  `/how` ✋, `/why` ✋.
- Passare il lavoro a un'altra sessione: `/handoff` ✋.
- **Modalità:** niente risposte compresse.

## 16. Una parte critica da fare benissimo

- Più candidati in parallelo, poi si sceglie e si combina il meglio. Meglio: `/arena` ✋ (pstack).
  Costa più token: solo dove il risultato lo vale.
