# Come partire dal PC Windows

Foglio di istruzioni operativo per fare la transizione da questa chat web a Claude Code CLI sul tuo PC.

## Strategia confermata

- **Vault locale** in `C:\Users\[TuoNome]\Documents\Vault`
- **Sync PC ↔ Android** con Syncthing (gratis, peer-to-peer)
- **Backup periodico** su Google Drive (lo aggiungiamo come passo finale)
- Il vault NON va dentro la cartella di Google Drive: causa conflitti.

## Passi da fare adesso sul PC

### Passo 1 — Crea la cartella del vault

Apri PowerShell (tasto Windows → scrivi "powershell" → Invio) e incolla:

```powershell
mkdir $env:USERPROFILE\Documents\Vault
```

Cosa fa: crea una cartella vuota chiamata `Vault` dentro `Documenti` del tuo utente.
Verifica: se non vedi errori e la cartella esiste in Esplora File, ha funzionato.

### Passo 2 — Entra nella cartella

Sempre in PowerShell:

```powershell
cd $env:USERPROFILE\Documents\Vault
```

Cosa fa: ti sposta dentro la cartella che farà da vault.
Verifica: il prompt di PowerShell adesso mostra il percorso `...\Documents\Vault>`.

### Passo 3 — Lancia Claude Code CLI

```powershell
claude
```

Cosa fa: avvia Claude Code CLI nella cartella del vault. Da ora in poi, il Claude del CLI vede e modifica direttamente i file di questa cartella.
Verifica: parte l'interfaccia di Claude Code CLI e mostra che la working directory è `...\Documents\Vault`.

Se `claude` non viene riconosciuto: chiudi PowerShell, riaprila, riprova. Se ancora non va, fammi sapere il messaggio di errore preciso e capiamo insieme.

### Passo 4 — Incolla il prompt del co-pilot

Apri il file `PROMPT-COPILOT.md` (lo trovi nello stesso posto di questo file). Copia tutto quello che c'è dalla riga `# PROGETTO OBSIDIAN — Co-pilot di setup` fino alla fine. Incollalo come primo messaggio in Claude Code CLI.

A quel punto Claude Code CLI parte come co-pilot, ti chiede conferma sulla cartella di lavoro (sarà `...\Documents\Vault`, dirai sì), e comincia la **Fase 0 — Preparazione** vera del vault.

## Cosa NON fare

- Non installare ancora Syncthing. Lo faremo come passo della roadmap (probabilmente tra Fase 0 e Fase 1, valutiamo insieme).
- Non installare ancora Obsidian. Anche quello è un passo della roadmap (Fase 0).
- Non spostare la cartella `Vault` dentro Google Drive. Il vault deve restare locale.

## Se ti perdi

Riscrivi nel Claude Code CLI: `sono pronto ad andare avanti con il progetto Obsidian`. Lui rilegge la roadmap e riparte dalla prima task non spuntata.

Buon lavoro.
