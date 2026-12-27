# Tower Dash / Scatto nella torre

**Play / Gioca:** https://jaggerita.github.io/tower-dash/

## English

You are a netrunner. A daily cyberpunk tower to breach in your browser. Drag to aim, release to dash. Time only moves when you do.

- **Daily tower:** three nodes, the same for everyone, new at midnight in your time zone. One try. 100 points per node; finish the tower and you also get 50 per integrity left and 10 for every dash under 75. Share your score.
- **Long tower:** seven nodes guarded by Black ICE, programs for each run, permanent upgrades and a story between runs.
- **Sound:** music and effects are computed on your phone, with no audio files to download. Both can be switched off.
- **Look:** slate with blue systems and orange ICE, chosen to stay readable with red-green colour blindness. A light theme is in the settings.
- **Light:** 2D, no ads, no server, and the screen is redrawn only when something moves.

Your progress stays in your browser. Nothing is sent anywhere.

## Italiano

Sei un netrunner. Una torre cyberpunk al giorno da violare, nel browser. Trascina per mirare, rilascia per scattare. Il tempo scorre solo quando ti muovi.

- **Torre del giorno:** tre nodi uguali per tutti, nuovi a mezzanotte nel tuo fuso orario. Un tentativo. 100 punti per nodo; se finisci la torre, anche 50 per ogni integrità rimasta e 10 per ogni scatto sotto 75. Poi condividi il punteggio.
- **Torre lunga:** sette nodi difesi da un Black ICE, programmi a ogni run, potenziamenti permanenti e una storia tra una partita e l'altra.
- **Audio:** musica ed effetti sono calcolati sul telefono, senza file da scaricare. Si possono spegnere entrambi.
- **Aspetto:** ardesia, sistemi azzurri e ICE arancioni, scelti per restare leggibili anche ai daltonici. Il tema chiaro è nelle impostazioni.
- **Leggero:** 2D, senza pubblicità né server, e lo schermo si ridisegna solo quando qualcosa si muove.

I progressi restano nel tuo browser. Non viene inviato nulla.

## How it works / Come funziona

Everything is in `index.html`: open it and it runs, no build step.

- **Maps:** the date seeds a generator (`genMap`, `genFoes`), so every device builds the same tower. If you change the generator, increase `GEN`.
- **Languages:** copy the `en` table in `LANG`, translate the values, then add the language to `NAMES` and to `setLang`.

Font: [Chakra Petch](https://github.com/m4rc1e/Chakra-Petch), and Share Tech Mono, SIL Open Font License 1.1 (`licenses/`).
