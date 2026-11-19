# Dati e persistenza

Questa pagina spiega come sono organizzati i dati del gioco e come viene garantita la persistenza. Per le classi coinvolte vedi anche [[Classi e interfacce]].

## Quali dati ha il gioco

I dati si dividono in quattro gruppi, in base a **dove vivono** e a **quanto durano**:

| Gruppo | Dove sta | Durata | Esempi |
|---|---|---|---|
| Stato della partita | oggetti in memoria (`Hero`, `Enemy`, `Level`, `Game`) | solo mentre si gioca | vita di Nox e dei nemici, arma corrente, contatore dei turni |
| Dati scambiati tra le parti | record immutabili (`GameEvent`, `GameStatus`, `GameState`, `EnemyEffect`) | un'istante: servono a comunicare | un attacco, la fotografia dello stato per la vista |
| **Salvataggio** | file `nox-save.json` | persiste tra una sessione e l'altra | livello, vita e pozioni |
| Configurazione e risorse | file in `src/main/resources` | fanno parte del programma | `sprites.json`, `pixel.css`, immagini, font |

Le regole del gioco (numeri dei boss, danni delle armi, effetti delle abilità) sono scritte **nel codice**, nelle classi dei boss, delle armi e delle abilità, e nella lista dei livelli in `LevelFactory`. Non sono in file di dati.

## Il salvataggio: cosa contiene

Il salvataggio è un **checkpoint** che contiene solo tre valori, rappresentati dal record `GameState`:

| Campo | Significato | Vincolo |
|---|---|---|
| `levelNumber` | il livello a cui riprendere | almeno 1 |
| `currentHp` | la vita di Nox | almeno 1 |
| `potions` | le pozioni rimaste | almeno 0 |

I vincoli sono controllati dal costruttore del record: un valore non valido lancia un'eccezione. Così un file alterato a mano, con valori impossibili, viene scartato già in lettura (vedi sotto).

Un file di salvataggio ha questo aspetto (il formato è JSON, scritto con Gson in modo leggibile):

```json
{
  "levelNumber": 3,
  "currentHp": 180,
  "potions": 1
}
```

Il file si chiama `nox-save.json` e si trova nella **cartella da cui viene avviato il gioco**: con `./gradlew run` è la cartella principale del progetto. È elencato nel `.gitignore`, quindi non finisce nel repository.

### Cosa NON viene salvato, e perché

Il salvataggio non contiene arma e abilità, né i contatori dei turni. È una scelta di progetto:

- **Arma e abilità si ricostruiscono.** Le ricompense dipendono solo dai livelli superati. `GameFactory.restore` crea Nox con il Pugnale e **rigioca in ordine le ricompense** dei livelli da 1 a quello salvato meno uno: ognuna sostituisce la precedente, come nel gioco reale. Se Nox è al livello 4, riceve Scatto Rapido, poi la Spada, poi la Grande Spada dei Templari con Cura dei Templari. In questo modo il salvataggio resta minimo e non può diventare incoerente con le regole (per esempio un'arma che non si potrebbe avere a quel livello).
- **La vita massima si ricalcola.** Si ottiene dalla progressione (`HealthProgression`) a partire dal livello, non è nel file.
- **I contatori non sono salvati.** Il contatore dei turni di Nox (per Scatto Rapido e Cura dei Templari) e il contatore degli usi di Furia Shimmer ripartono da zero dopo un caricamento. Lo stesso vale per i contatori dei boss. Poiché il salvataggio è a inizio livello, il nemico riparte comunque con la vita piena e senza storia: i contatori vengono azzerati in modo coerente.

## Quando si salva

La decisione è presa da `CheckpointManager`, non da `Game` (che non conosce la persistenza). Dopo ogni azione della giocatrice:

| Che cosa è successo | Che cosa fa |
|---|---|
| La partita è stata vinta | **cancella** il salvataggio: non c'è più niente da riprendere |
| La partita è in corso e il **livello è cambiato** | **salva** un checkpoint all'inizio del nuovo livello |
| Qualsiasi altro caso | non fa nulla |

Ne derivano alcune conseguenze:

- Si salva **solo ai cambi di livello**, non a ogni mossa. Il livello 1 non ha checkpoint: il primo salvataggio arriva quando si passa al livello 2.
- Passare al secondo gemello **non cambia il numero del livello**, quindi non salva.
- Il checkpoint è a inizio livello, quando Nox ha la vita ripristinata al massimo del nuovo livello. Perciò il salvataggio contiene sempre quel valore e le pozioni rimaste fino a quel momento.
- Dopo una **sconfitta** il checkpoint resta: "Inizia a giocare" ricomincia dall'inizio del livello in cui Nox è stata sconfitta.
- "Ricomincia il gioco" cancella il salvataggio con `clear` e parte dal livello 1.

## Come viene garantita la persistenza

`JsonGameRepository` è l'implementazione di `GameRepository`. Le garanzie sono tre.

**1. Scrittura sicura contro le interruzioni.** Il file non viene mai riscritto direttamente. Il salvataggio segue questi passi:
1. scrive il nuovo stato su un file temporaneo accanto a quello vero (`nox-save.json.tmp`);
2. sposta il file temporaneo al posto di quello vero con uno spostamento **atomico**, cioè tutto o niente.

Se il programma si interrompe durante la scrittura, il vecchio salvataggio resta intatto. Non tutti i file system supportano lo spostamento atomico: in quel caso si ripiega su una sostituzione normale. Dopo un salvataggio non resta nessun file temporaneo (c'è un test apposta).

**2. Un file rovinato non blocca il gioco.** `load` restituisce `Optional.empty()`, cioè "nessun salvataggio", se il file:
- non esiste;
- contiene JSON malformato;
- contiene valori fuori intervallo, che `GameState` rifiuta.

Il chiamante si comporta allo stesso modo in tutti questi casi e inizia una nuova partita. Solo un vero errore del disco (permessi, lettura impossibile) viene segnalato come `UncheckedIOException`.

**3. Un salvataggio non ricostruibile viene scartato.** Se il file è valido ma il livello non esiste più (per esempio perché si è ridotto il numero di livelli), `AppNavigator` intercetta l'errore di `GameFactory.restore`, cancella il salvataggio e parte da zero.

## Un solo salvataggio

`GameRepository` conserva **un solo** salvataggio alla volta: un nuovo checkpoint sovrascrive il precedente. Il menu legge se esiste un salvataggio (`load`) per decidere se attivare "Ricomincia il gioco".

## I dati di configurazione: `sprites.json`

Il file `src/main/resources/images/sprites/sprites.json` descrive gli sprite di Nox e dei boss. La chiave di ogni voce è l'**identificatore** dell'entità (`nox`, `boss1`, `boss2`, `boss3a`, `boss3b`, `boss4`, `bossFinale`): lo stesso che le classi `Entity` espongono con `getId()`. Ogni voce contiene:

| Campo | Significato |
|---|---|
| `file` | nome dell'immagine in `images/sprites/` |
| `frameWidth`, `frameHeight` | dimensione di una cella dello sheet |
| `scale` | ingrandimento (facoltativo; 0 = zoom predefinito della vista) |
| `animations` | animazioni per nome (`idle`, `attack`, `ability`) |

Ogni animazione ha `row` (riga dello sheet), `startFrame` (colonna di partenza, facoltativa), `frames` (quanti frame), `frameMillis` (durata di ciascuno) e `loop`. Esempio, ridotto:

```json
"boss1": {
  "file": "boss1.png",
  "frameWidth": 64,
  "frameHeight": 64,
  "animations": {
    "idle":   { "row": 2, "startFrame": 1, "frames": 12, "frameMillis": 100, "loop": true },
    "attack": { "row": 0, "startFrame": 0, "frames": 9,  "frameMillis": 70,  "loop": false }
  }
}
```

Il file viene letto da `SpriteConfigLoader` con Gson e convertito in record `SpriteSpec` e `AnimationSpec`. I loro costruttori validano i valori (per esempio `idle` è obbligatoria e deve ripetersi). In più, `ResourceSpriteProvider` scarta lo sprite se le animazioni descritte non stanno dentro l'immagine.

Se il file manca o non è valido, il gioco **non si blocca**: scrive un avviso su stderr e la vista mostra un riquadro colorato al posto dello sprite.

Perché un file di configurazione: aggiungere o modificare un'animazione, o cambiare la scala di un personaggio, non richiede di toccare il codice.

## Il punto di estensione: `GameRepository`

Tutto il resto del programma dipende solo dall'interfaccia `GameRepository`, che ha tre metodi (`save`, `load`, `clear`). Per salvare altrove (un database, un servizio remoto, il browser in una versione web) basta una nuova implementazione, e l'unico punto da cambiare è la riga di `NoxApp` che la crea. Le regole di gioco, il controller e la vista non cambiano. I passaggi sono in [[Estensibilità]].

Nei test si usa già un'implementazione diversa: `GameControllerTest` ha un repository in memoria, che conferma la separazione.

## Limiti noti

- un solo salvataggio, a inizio livello;
- i contatori dei turni non sono salvati;
- il file si trova nella cartella di lavoro, non in una cartella dell'utente.

Sono discussi in [[Scelte e limiti]].