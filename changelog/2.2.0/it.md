---
version: 2.2.0
title: Fino in fondo
---
- Il pannello Campus ora arriva fino in fondo allo schermo, sotto la barra di Safari su iPhone
- Piccole correzioni per le decorazioni natalizie, il vetro della pagina dell'aula, il selettore Data e il cambio lingua
- Aggiornato Vitrium alla 0.11
<!-- more -->
Questa volta si parla di un dettaglio che mi dava fastidio da un po': il pannello del tab Campus si fermava subito sopra la barra di Safari, lasciando sotto una striscia di mappa, come se il vetro fosse finito a metà strada.

Alla fine ho scoperto come disegnare lì sotto senza far impazzire Safari. Ora il pannello scende fino al bordo inferiore dello schermo, sia in Safari sia nell'app dalla schermata Home, e le card degli edifici scorrono sotto la barra dei tab e la barra degli strumenti, sfocate dietro il vetro.

![Il pannello Campus prima](media/sheet-before.webp "Prima: il pannello si ferma sopra la barra") ![Il pannello Campus dopo](media/sheet-after.webp "Dopo: arriva fino in fondo allo schermo")

## Altre modifiche
- Qualche piccola correzione: la ghirlanda natalizia del banner non esce più dal suo riquadro quando questo cambia larghezza, il vetro della pagina dei dettagli dell'aula è tornato più leggero dopo che Vitrium 0.10 l'aveva appesantito un po' troppo, il badge Oggi si fa da parte mentre il selettore Data è aperto, e cambiare lingua con il changelog aperto dalle Impostazioni ora lo aggiorna correttamente
- Aggiornato Vitrium, la libreria di interfaccia dietro PoliAule, alla 0.11
- Il backend (gli scraper che raccolgono i dati dal Poli e l'API che li passa all'app) è andato a vivere da solo, in [PoliAule-Backend](https://github.com/SummaCristian/PoliAule-Backend), e questa repository ora contiene solo l'app. Per voi non cambia nulla, ma adesso è tutto molto più in ordine (un trasloco è sempre una buona scusa per fare pulizia)
