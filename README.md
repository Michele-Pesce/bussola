# Bussola 🧭

Una skill per [Claude Code](https://claude.com/claude-code) che, all'inizio di un lavoro, ti dice
**quali skill usare e in che ordine**.

Con tanti plugin installati è facile dimenticare cosa si ha, usarne due che fanno la stessa cosa
o saltare un passaggio importante. Bussola ti fa al massimo tre domande, e nessuna se la
richiesta è già chiara. Poi risponde con:

- il **percorso**: le skill da usare, in ordine, con i comandi esatti;
- un **salto di qualità**: il passaggio che rende il risultato migliore del solito;
- i **doppioni** da non usare insieme;
- dove si **risparmia** senza perdere qualità.

Il criterio è **la qualità del risultato, non il risparmio di token**. Bussola non ti consiglierà
mai di saltare pianificazione, test o revisione in un lavoro serio. Risparmia solo dove la
qualità non ne risente: niente doppioni, sforzo basso sui passaggi meccanici, letture lunghe
affidate a subagenti.

## Installazione

Nel terminale:

```bash
claude plugin marketplace add Michele-Pesce/bussola
claude plugin install bussola@bussola --scope user
```

Su Windows, se PowerShell blocca gli script, usa `claude.cmd` al posto di `claude`.

Oppure dentro Claude Code:

```
/plugin marketplace add Michele-Pesce/bussola
/plugin install bussola@bussola
```

Riavvia Claude Code dopo l'installazione.

## Come si usa

**La prima volta** crea il catalogo delle tue skill:

```
/bussola aggiorna
```

Bussola legge i plugin che hai installato e scrive `~/.bussola/catalogo.md`: l'elenco di
tutte le tue skill, comprese quelle che si attivano solo a mano, più una tabella dei doppioni e i
plugin che probabilmente non usi. Claude ti chiederà il permesso di scrivere il file. Il catalogo
resta sul tuo computer. Rilancia `/bussola aggiorna` quando installi o togli plugin.

**Poi, all'inizio di ogni lavoro:**

```
/bussola aggiungere il login con Google alla mia app React
```

Esempio di risposta (abbreviata):

```
Lavoro: nuova funzionalità · medio · rischio alto: autenticazione e dati personali

Percorso
1. Allinea · /grill-with-docs ✋ · chi può accedere, cosa succede ai vecchi account
2. Costruisci · /tdd · test prima sul flusso di accesso e sui permessi
3. Rivedi · /code-review, poi /security-review · rischio alto: si fa la doppia revisione
4. Prova dal vivo · /run · accesso reale da browser e da telefono

Salto di qualità: cosa può rompersi fuori dal diff, prima del merge
Non usare qui: una seconda review generica, perché è un doppione
Costo: esplorazione del codice in un subagente, commit e push a sforzo basso

Parto con il passo 1?
```

✋ indica le skill che si attivano solo scrivendole: Bussola ti dice il comando da digitare.

## Con quali skill funziona

Con quelle che hai. I percorsi indicano dei **ruoli** (pianificare, costruire, rivedere,
provare) e per ognuno Bussola sceglie la skill installata più adatta. Se non ne hai, usa le
funzioni integrate di Claude Code (modalità piano, `/code-review`, `/security-review`, `/run`).

Più skill hai, più i consigli sono mirati. Alcuni plugin pubblici che Bussola conosce bene:

| Plugin | Per cosa | Installazione |
|---|---|---|
| mattpocock-skills | pianificazione, TDD, debug, review | `claude plugin marketplace add mattpocock/skills` |
| impeccable | rifinire le interfacce | `claude plugin marketplace add pbakaus/impeccable` |
| taste-skill | direzione visiva del frontend | `claude plugin marketplace add Leonxlnx/taste-skill` |
| claude-seo | SEO | `claude plugin marketplace add AgriciDaniel/claude-seo` |

Dopo aver aggiunto il marketplace, installa il plugin con `claude plugin install <nome>@<marketplace>`.
Il nome del marketplace compare nel messaggio di conferma.

## Aggiornare e disinstallare

```bash
claude plugin marketplace update bussola
claude plugin update bussola@bussola

claude plugin uninstall bussola@bussola
```

## In short (English)

Bussola ("compass") is a Claude Code skill that, at the start of a task, asks at most three
quick questions and tells you which of your installed skills to use and in what order, which
duplicates to skip, and where to save tokens without losing quality. Quality comes first: it
never suggests skipping planning, tests or review on real work. Run `/bussola aggiorna` once to
build a local catalogue of your skills, then `/bussola <task>`. The skill answers in Italian, or
in the language you write in.

## Licenza

MIT. Vedi [LICENSE](LICENSE).
