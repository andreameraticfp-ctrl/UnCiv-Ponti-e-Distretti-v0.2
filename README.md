# Ponti e Distretti per Unciv – v0.2 (TEST)

Evoluzione della v0.1 effettivamente provata in gioco dall'utente.

## Funzioni e modifiche
- Raggio espansione cittadina e raggio lavorabile: **12 esagoni** (prima 99).
- Tutte le sette specializzazioni dei distretti e le 40 soglie dalla versione 0.1 rimangono invariate.
- Chiatta da ponte: nuova immagine dell'unità e nuova icona.
- Ponte ibrido: grafica esagonale con acqua e ponte, inclusa per HexaRealm e FantasyHex, più icona migliorata.
- **Tentativo sperimentale per strade e ferrovie:** `Ponte ibrido` non è più `unbuildable`, e le definizioni vanilla di `Road` e `Railroad` sono riprese con `Ponte ibrido` aggiunto a `terrainsCanBeBuiltOn`. La costruzione di strada/ferrovia avviene con un costruttore terrestre, dopo avere costruito il ponte con la chiatta, SE il motore Unciv la consente.

## Importante: limiti NON risolti/da verificare in Unciv
- **Non possiamo dichiarare già funzionante il passaggio di una rete stradale o ferroviaria sul ponte.** Le strade sono gestite anche dal codice interno del gioco. Questa v0.2 è un test di compatibilità; se l'ordine di costruzione non appare o la rete non si collega, servirà un intervento ulteriore.
- Il ponte NON attribuisce automaticamente la proprietà di strada al terreno: tentiamo di permettere di costruirla dopo. Non è stato possibile confermare un modo JSON stabile per assegnare subito lo stato `Road` al ponte.
- La scelta di nuovi distretti alla crescita è ancora manuale dal menu di produzione, e non un evento automatico.
- I distretti sono miglioramenti specializzati, non centri città multipli veri e propri.
- Un ponte renderizzato in direzione predefinita può non allinearsi graficamente con coste oblique o più ponti. In Unciv il tema grafico e i livelli del terreno dipendono dal tileset.
- Mod testata solo con controlli strutturali automatici sui file, NON con una partita Unciv. **Conservare il salvataggio originale**.
- Avendo sovrascritto `Road` e `Railroad`, potrebbero esserci conflitti con altre mod che modificano gli stessi elementi.

## Verifiche
1. Scarica la mod da GitHub dopo aver aggiornato il repository con questi file.
2. Premi `Ricarica mod` e `Trova errori di mod`.
3. In una NUOVA partita confronta il costo e il menu dei costruttori su terreno standard, verifica che esistano le strade.
4. Su una costa vuota costruisci il `Ponte marino` con la chiatta.
5. Controlla i passaggi di unità terrestri e navali.
6. Sposta un lavoratore terrestre sopra il ponte; controlla se offre `Strada` e se la rete collega le due sponde.
7. Dopo la tecnologia Railroad ripeti la verifica per le ferrovie.
8. Se la grafica del ponte rimane un esagono oscuro, prova selezionando HexaRealm o FantasyHex nelle opzioni grafiche e riavvia.

### Riferimenti tecnici
- https://yairm210.github.io/Unciv/Modders/Images-and-Audio/
- https://yairm210.github.io/Unciv/Modders/Creating-a-custom-tileset/
- https://github.com/hackedpassword/Z2/blob/main/HybridTileTech.md
- https://raw.githubusercontent.com/yairm210/Unciv/master/android/assets/jsons/Civ%20V%20-%20Vanilla/TileImprovements.json

Grafica originale della v0.2, generata per questo progetto.
