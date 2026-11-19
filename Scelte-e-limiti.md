# Scelte e limiti

Questa pagina raccoglie le decisioni prese durante lo sviluppo, con le motivazioni, e i limiti noti del progetto.

## Scelte di progetto

### Regole e bilanciamento

Alcuni numeri non erano nell'idea iniziale e sono stati **scelti durante lo sviluppo**:

| Elemento | Scelta |
|---|---|
| Vita di Nox | parte da 100 e sale di 40 a ogni livello (100, 140, 180, 220, 260); a ogni cambio di livello viene ripristinata del tutto |
| Pozioni | due per tutta la partita, non si ricaricano; ciascuna cura 40 punti vita |
| Duchessa di Sangue | ogni due attacchi recupera 10 punti vita |
| Barone dello Shimmer | ogni due attacchi recupera 20 punti vita |

Due abilità dell'idea iniziale sono state interpretate in questo modo:

- **Scatto Rapido** ("ogni 2 turni +5 di danno"): l'attacco fa +5 nei turni pari (il secondo, il quarto...).
- **Furia Shimmer** ("per un breve periodo raddoppia la velocità, due attacchi di fila"): un'unica azione che infligge due volte il danno normale, nello stesso turno. Il costo di 5 punti vita scatta ogni terzo uso.

Il bilanciamento è sostenuto da un test: `GameFactoryTest` verifica che il boss finale sia battibile con la sola abilità e senza pozioni (vedi [[Test]]). La progressione della vita sta in `HealthProgression`, quindi si può cambiare senza toccare le regole.

Altre regole decise:

- Una **pozione rifiutata** (vita già al massimo o pozioni finite) non consuma il turno: il nemico non risponde.
- Bere una pozione **non fa avanzare** il contatore dei turni delle abilità passive.
- Tra un gemello e l'altro la vita di Nox **non** viene ripristinata, e la ricompensa arriva solo dopo il secondo.
- Se Nox muore nello stesso momento in cui muore il nemico (per esempio per il contraccolpo di Furia Shimmer), vale la sconfitta.

### Architettura

- **Eventi al posto del testo.** `Game` emette dati (`GameEvent`) e non frasi. Costa una classe in più (`EventTextFormatter`), ma il dominio resta indipendente dalla lingua e dall'interfaccia.
- **Turno in due tempi.** L'azione della giocatrice e la risposta del nemico sono due chiamate distinte, così la vista può inserire pause e animazioni.
- **Salvataggio minimo.** Il file contiene solo livello, vita e pozioni; arma e abilità si ricostruiscono rigiocando le ricompense. Il salvataggio non può quindi contraddire le regole. Dettagli in [[Dati e persistenza]].
- **Checkpoint a inizio livello.** Si salva ai cambi di livello e non a ogni mossa: più semplice, e ripartire da un livello con la vita al massimo è coerente con il gioco.
- **Livelli definiti nel codice.** In `LevelFactory`, dietro l'interfaccia `LevelProvider`, che permette di leggerli un giorno da file.
- **`GameEvent` chiuso (`sealed`) e `switch` senza ramo `default`.** Aggiungere un evento fa fallire la compilazione dove va gestito, a costo di dover aggiornare più punti.
- **Sprite descritti da un file JSON.** Aggiungere o cambiare un'animazione non richiede di modificare il codice.

### Grafica

La grafica non è l'obiettivo del progetto, quindi si è scelto di fermarsi a un risultato funzionante e coerente (pixel art, font pixelato, sprite animati) e di spendere il tempo sulla struttura del codice.

Rispetto all'idea iniziale **non sono stati realizzati**:

- uno **sfondo diverso per ogni livello**: c'è un solo sfondo per tutto il gioco. Il codice supporta già sfondi per livello (`level1.gif`, `level2.gif`...), basta aggiungere i file;
- le **nuvolette** dei nemici durante l'attacco;
- lo **schermo nero** nel livello di Madre Brassmonkey;
- le **schermate di storia** prima dei livelli;
- le **immagini per le pozioni**: sono due cerchi colorati, grigi quando usati;
- il **messaggio "non hai ancora un'abilità"**: il pulsante dell'abilità resta semplicemente nascosto finché non si ottiene la prima abilità attiva.

Alcuni sprite sono stati **assemblati o ritagliati** a partire dai file originali, unendo frame separati in un solo sheet (per esempio per Madre Brassmonkey e per la Duchessa di Sangue).

## Limiti noti

### Funzionali

- **Un solo salvataggio**, a inizio livello. Uscendo a metà livello si perde il progresso di quel livello (il pulsante Menu non salva).
- **I contatori dei turni non sono salvati.** Il contatore dei turni di Nox, gli usi di Furia Shimmer e i contatori dei boss ripartono da zero dopo un caricamento. Poiché il salvataggio è a inizio livello, l'effetto sul gioco è limitato.
- **Il file di salvataggio** `nox-save.json` si trova nella cartella da cui si avvia il gioco, non in una cartella dell'utente.
- **Un solo eroe**, con un'arma, una passiva e una attiva alla volta (scelta voluta: niente inventario).
- **Testi fissi in italiano**, tutti in `EventTextFormatter` e nelle schermate di fine partita. Quelli di vittoria citano esplicitamente il Barone dello Shimmer.

### Di progetto

- **Dominio mutabile.** `Hero`, `Enemy` e `Level` espongono metodi che modificano lo stato (per esempio `setWeapon`, `setCurrentHp`). Servono a `GameFactory.restore` e alle ricompense, ma un codice esterno potrebbe usarli in modo scorretto. Si è scelto di documentare i contratti piuttosto che rendere gli oggetti immutabili.
- **Un `Level` serve una sola partita**, perché tiene il punto a cui è arrivato lo scontro. Per questo `LevelProvider` deve restituire un livello nuovo a ogni chiamata.
- **`Game` non è thread-safe.** Il gioco è usato da un solo thread (quello dell'interfaccia).
- **`AppNavigator` conosce il salvataggio.** Nel package `view`, il navigatore crea il controller e riceve il repository, quindi la vista non è del tutto isolata dalla persistenza. Questo punto di collegamento è l'unico, insieme a `NoxApp`: una nuova interfaccia ne scriverebbe uno proprio.
- **Le classi `view` usano i dati del dominio.** La vista legge `GameStatus` e `GameEvent` dal package `game`, che sono dati immutabili pensati proprio per la vista.

### Test

- Le **schermate e i componenti JavaFX non hanno test automatici**: richiedono un'applicazione grafica in esecuzione e si verificano giocando. Vedi [[Test]].

### Risorse

- Gli **sprite e gli sfondi** sono stati scaricati gratuitamente e dichiarati liberamente utilizzabili, senza informazioni su autore e licenza (vedi [[Crediti]]).

## Possibili sviluppi

- più slot di salvataggio, e checkpoint anche a metà livello;
- sfondi diversi per livello e le parti di grafica non realizzate (nuvolette, schermate di storia);
- livelli letti da file, tramite una nuova implementazione di `LevelProvider`;
- una versione mobile o web, riusando regole e controller (vedi [[Estensibilità]]);
- suoni e musica.