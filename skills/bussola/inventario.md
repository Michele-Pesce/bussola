# Aggiornare il catalogo (`/bussola aggiorna`)

Costruisci il catalogo delle skill installate e salvalo in locale. Il file resta sul computer
dell'utente: non va caricato né condiviso.

## 1. Trova le skill

1. **Cartella di configurazione:** `CLAUDE_CONFIG_DIR` se impostata, altrimenti `~/.claude` (su
   Windows `%USERPROFILE%\.claude`). Ricava il percorso assoluto con un comando rapido.
2. **Plugin installati:** leggi `<config>/plugins/installed_plugins.json` e prendi l'`installPath`
   di ogni plugin. Se il file non esiste, cerca in `<config>/plugins` **escludendo
   `<config>/plugins/marketplaces`**, che contiene anche plugin non installati; se in cache ci
   sono più versioni dello stesso plugin, tieni solo la più recente.
3. **Frontmatter, in una sola ricerca:** usa Grep sui file `SKILL.md` di quei percorsi per le
   righe `name:`, `description:` e `disable-model-invocation:`, con 2 righe dopo `description:`
   per le descrizioni su più righe. Non leggere i file interi.
4. **Comandi dei plugin:** i file `commands/*.md` sono comandi slash e si attivano sempre a mano.
5. **Skill personali:** `<config>/skills/*/SKILL.md`.
6. **Il resto:** aggiungi le skill dell'elenco della sessione che non hai trovato su disco
   (skill integrate in Claude Code, skill dell'account claude.ai).

Una skill con `disable-model-invocation: true` si attiva solo a mano: segnala con ✋.

## 2. Scrivi il catalogo

Salva in `~/.bussola/catalogo.md` (su Windows `%USERPROFILE%\.bussola\catalogo.md`), creando la
cartella se manca e sovrascrivendo la versione precedente. Non salvarlo dentro `~/.claude`: è una
cartella protetta. Struttura:

```
# Catalogo delle skill

Aggiornato il <data>. ✋ = si attiva solo scrivendola.

## Doppioni: quale scegliere
| Bisogno | Prima scelta | Da non sommare |
|---|---|---|

## <plugin> (<numero di skill>)
- `nome` ✋ · cosa fa, in al massimo 12 parole

## Probabilmente inutili
- <plugin> · perché
```

- Descrizioni brevi, nella lingua dell'utente.
- I plugin con più di 15 skill vanno raggruppati per scopo, più skill per riga, per tenere il file
  compatto.
- **Doppioni:** una riga per ogni bisogno coperto da più skill (review del codice, debug,
  pianificazione, test, testi, audit, design…). La prima scelta è quella che dà il risultato
  migliore, non la più economica.
- **Probabilmente inutili:** plugin che non c'entrano con il lavoro che si vede dai progetti
  dell'utente. Spegnerli fa risparmiare contesto in ogni sessione senza perdere qualità.
- Se due skill hanno lo stesso nome in plugin diversi, scrivi il nome completo `plugin:skill`.

## 3. Rispondi

In poche righe: dove hai salvato il catalogo, quante skill per plugin, i tre doppioni più
importanti e i plugin che conviene spegnere.
