---
name: bussola
description: All'inizio di un lavoro chiede in breve cosa c'è da fare e consiglia quali skill installate usare e in che ordine. Il criterio è il risultato migliore; il costo si riduce solo dove non tocca la qualità. Si usa solo quando l'utente scrive /bussola; con /bussola aggiorna ricostruisce il catalogo delle skill installate.
argument-hint: "[cosa devi fare] | aggiorna"
disable-model-invocation: true
allowed-tools: Read, Grep, Glob
---

# Bussola

Lo scopo è scegliere, in un minuto e con pochi token, le skill giuste per il lavoro che sta per
iniziare e l'ordine in cui usarle. La bussola indica la strada: non esegue il lavoro, e parte
solo se l'utente lo chiede.

Se l'argomento è `aggiorna`, segui [inventario.md](inventario.md) e fermati lì.

## Principio guida: prima la qualità, poi il costo

1. Il criterio di scelta è il risultato finale migliore. Il costo si riduce solo dove la
   riduzione non tocca la qualità.
2. **Non consigliare mai di saltare pianificazione, intervista, test o review** in un lavoro non
   banale per risparmiare. In un lavoro medio o grande la pianificazione è sempre il primo passo
   del percorso.
3. Dove si risparmia senza perdere qualità:
   - una sola skill per funzione: mai due pianificazioni o due review sullo stesso lavoro, salvo
     rischio alto (soldi, permessi, dati personali, produzione);
   - passaggi meccanici (commit, push, deploy, rinomine, formattazione) a sforzo basso;
   - esplorazioni e letture voluminose in subagenti o in background, così il contesto principale
     resta pulito, il che migliora anche la qualità;
   - nessuna skill pesante che non aggiunge qualità a questo lavoro specifico.
4. Un lavoro banale (una riga, una rinomina, una domanda) non ha bisogno di skill: dillo in una
   riga. Anche questa è la scelta di qualità.
5. Ogni percorso contiene un **salto di qualità**: un passaggio che rende il risultato
   sorprendente, pertinente al lavoro e non decorativo (per esempio confrontare tre direzioni
   visive prima di sceglierne una, o provare l'app dal vivo come farebbe un utente).

## Procedura

### 1. Capire il lavoro (al massimo un giro di domande)

- Se l'utente ha scritto il compito dopo `/bussola`, parti da lì.
- Guarda il contesto con una o due operazioni rapide, senza leggere file interi: la cartella è
  vuota o è un progetto esistente? Quale stack (dai manifest)? C'è un `CLAUDE.md` o un documento
  di progetto?
- Stabilisci tre cose:
  - **tipo di lavoro**, tra quelli di [percorsi.md](percorsi.md);
  - **dimensione e rischio**: piccolo (meno di un'ora), medio (una sessione), grande (più
    sessioni); rischio alto se tocca soldi, permessi, dati personali o produzione;
  - **dove deve brillare il risultato**: aspetto, robustezza, chiarezza, velocità di consegna.
- Chiedi solo ciò che non puoi dedurre: **al massimo 3 domande chiuse, tutte in un messaggio**.
  Se è disponibile lo strumento per le domande a scelta multipla, usalo, così l'utente risponde
  con un clic; altrimenti scrivile con opzioni a, b, c. Se le tre cose sono già chiare, non
  chiedere niente.

### 2. Sapere quali skill ci sono

- Cerca il catalogo personale in `~/.bussola/catalogo.md` (su Windows
  `%USERPROFILE%\.bussola\catalogo.md`). Se esiste, leggilo: elenca anche le skill che si
  attivano solo a mano, che non compaiono nell'elenco che hai nel contesto.
- Se il catalogo non esiste, lavora con l'elenco delle skill nel contesto e chiudi la risposta
  con una riga: "Per consigli più precisi esegui una volta `/bussola aggiorna`." Ricorda che le
  skill che si attivano solo a mano non compaiono in quell'elenco: se ne vedi altre dello stesso
  plugin, quel plugin è installato.
- Se il catalogo ha più di 30 giorni, o nell'elenco ci sono skill che il catalogo non ha,
  suggerisci in una riga di aggiornarlo.

### 3. Scegliere il percorso

- Leggi [percorsi.md](percorsi.md), prendi il percorso del tipo di lavoro e adattalo a
  dimensione e rischio.
- Per ogni ruolo del percorso scegli la skill migliore **tra quelle installate**: gli esempi nei
  percorsi sono indicativi. Se non ce n'è nessuna, usa la soluzione di base indicata (le funzioni
  integrate di Claude Code).
- Se il catalogo ha una tabella dei doppioni, rispettala.

### 4. Rispondere in breve

Al massimo una ventina di righe, in questo formato:

```
**Lavoro:** <tipo> · <dimensione> · rischio <basso | alto: perché>

**Percorso**
1. <Fase> · `/skill` · cosa fa qui, in una riga
2. ...

**Salto di qualità:** `/skill` · perché migliora il risultato
**Non usare qui:** <skill> · perché (doppione, peso inutile, rischio)
**Modalità:** <solo se va cambiato qualcosa: stile delle risposte, sforzo, modello>
**Costo:** <dove si risparmia senza perdere qualità>

Parto con il passo 1?
```

- Scrivi i comandi esatti come compaiono nell'elenco o nel catalogo. Quando due skill hanno lo
  stesso nome, usa il nome completo con il prefisso del plugin (`plugin:skill`).
- Segna con ✋ le skill che si attivano solo a mano.
- Non descrivere le skill che non consigli. Proponi un'alternativa solo se la scelta dipende da
  una preferenza dell'utente.
- Se l'utente dice di partire: invoca tu la prima skill se puoi; se è una ✋, scrivi all'utente
  il comando da digitare.

## Plugin che cambiano lo stile

Alcuni plugin si attivano da soli a ogni sessione e cambiano il modo di rispondere (per esempio
`caveman`, risposte telegrafiche, o `ponytail`, la modifica più piccola possibile). Se ne vedi
uno attivo, consiglia di cambiarlo solo quando il lavoro ne risente:

- risposte compresse: vanno bene per lavori meccanici e implementazione; penalizzano
  pianificazione, interviste, documenti, testi e studio, dove conviene spegnerle per la durata
  del lavoro;
- "la modifica più piccola": va bene per implementazione e bug; nella pianificazione di un
  progetto nuovo e nel design spinge a ridurre anche dove serve ampiezza, quindi conviene il
  livello più leggero.
