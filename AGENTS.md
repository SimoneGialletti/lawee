# Guida per gli agenti

Lawee è una demo guidata statica: JS, CSS e HTML senza framework e senza dipendenze. Il README spiega la storia, i file e il formato dei passi: leggilo prima di cambiare qualcosa.

## Come si lavora

- Una issue, un branch, una PR. Parti solo da issue con l'etichetta `pronta-per-agente` e con i criteri di accettazione scritti.
- Se la issue ha `serve-piano`, scrivi il piano in un commento e aspetta l'approvazione prima di toccare il codice.
- Un file ha un solo agente alla volta. Se una PR aperta tocca già un file che ti serve, fermati e dillo nella issue.
- PR piccole: fai quello che chiede la issue e nient'altro. Quello che noti in più diventa una nuova issue.
- Testi, commit e PR in italiano.

## Controlli prima di aprire la PR

1. `python3 lawee/build.py` deve finire senza errori.
2. `public/lawee-umhudb/index.html` è generato: non modificarlo a mano, ricostruiscilo e mettilo nello stesso commit dei sorgenti.
3. Apri la pagina con `?fast` e guarda tutti i 14 passi, a 360 px e su desktop, senza errori in console.
4. Rileggi il diff a contesto fresco (al massimo tre giri) e scrivi nella PR che cosa hai verificato e che cosa no.

## Percorsi sensibili

Le PR che toccano questi percorsi non si uniscono senza il via di Simone. Mettici l'etichetta `percorso-sensibile`.

- Deploy e riservatezza: `wrangler.jsonc`, `public/_headers`, `public/robots.txt`, `public/index.html`, `lawee/build.py`.
- CI e permessi degli agenti: `.github/`, `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.agents/`, `.codex/`.
- Licenze: `lawee/media/`, `lawee/src/sprite.svg`.
- Contenuto che il cliente legge: `lawee/src/story.js`.

## Cose da non fare

- Non pubblicare: il deploy lo decide Simone.
- Non unire PR, non cambiare impostazioni del repo, non aggiungere secret.
- Non cambiare lo slug dell'indirizzo, le regole `noindex`, i contatti o le norme citate senza una issue che lo chieda in modo esplicito.
- Non aggiungere dipendenze o framework.

## Linee guida per chi rivede

Chi rivede lascia commenti e non scrive codice. Segnala soprattutto: passi della demo che si rompono, differenze tra sorgenti e file generato, regressioni a 360 px, modifiche a percorsi sensibili non dichiarate, testi o norme cambiati senza che la issue lo chieda.
