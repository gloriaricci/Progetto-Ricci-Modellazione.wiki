# Architettura e responsabilità

Questa pagina spiega come è organizzato il codice, quali responsabilità sono state individuate e come sono stati applicati i principi SOLID. L'elenco di tutte le classi è in [[Classi e interfacce]].

## L'idea di fondo

L'applicazione deve poter essere estesa ad altri dispositivi (desktop, mobile, web) e a nuove funzionalità. Per questo il progetto è diviso in **livelli con responsabilità separate**, e le dipendenze vanno in una sola direzione:

```
Vista (JavaFX)        disegna le schermate e raccoglie i click
      ↓
Controller            traduce i comandi in azioni di gioco, decide quando salvare,
                      trasforma gli eventi in testi e animazioni
      ↓
Regole di gioco       partita, livelli, eroe, nemici, armi, abilità, ricompense
      ↓
Persistenza           conserva il checkpoint (oggi in un file JSON)
```

La regola che regge tutto il progetto è:

> **Le regole di gioco non conoscono né la grafica né il salvataggio.**

Il package delle regole non importa niente di JavaFX e niente di persistenza. Comunica con l'esterno solo in due modi: **eventi** in uscita (`GameEvent`) e **fotografie di sola lettura** dello stato (`GameStatus`, `GameState`). Una vista mobile o web può quindi riusare il controller e le regole così come sono.

## I package

| Package | Responsabilità |
|---|---|
| `model` | chi combatte: `Entity` (vita e attacco), `Hero`, `Nox`, `Enemy` |
| `model.enemy` | i singoli boss, ciascuno con i propri numeri e il proprio comportamento |
| `weapon` | le armi |
| `ability` | le abilità passive e attive |
| `reward` | le ricompense assegnate a fine livello |
| `level` | i livelli e il modo in cui vengono forniti |
| `game` | le regole della partita, gli eventi, lo stato, la progressione della vita |
| `controller` | il collegamento tra vista e regole: comandi, checkpoint, testi, animazioni |
| `persistence` | il salvataggio |
| `view` | le schermate e l'avvio dell'applicazione |
| `view.component` | i componenti grafici riusabili (barre, indicatori, sfondi, annunci...) |
| `view.component.sprites` | gli sprite animati e la loro configurazione |

Il package radice è `it.unicam.cs.mpgc.rpg129873`.

## Come funziona un turno

1. La giocatrice clicca **Attacco**, **Abilità** o una **pozione** (vista).
2. La vista chiama il `GameController`, che passa l'azione al `CheckpointManager`.
3. Il `CheckpointManager` esegue l'azione su `Game`. Poi, a seconda di come è andata, salva un checkpoint, cancella il salvataggio o non fa nulla.
4. `Game` applica le regole e per ogni cosa che succede emette un **evento** (`HeroAttacked`, `PotionUsed`...) tramite l'interfaccia `GameEventListener`.
5. In esecuzione, il listener (`GuiEventListener`) inoltra l'evento alla `GameView`, che lo scrive nel registro con `EventTextFormatter`, fa partire l'animazione scelta da `EventAnimationMapper` e, se serve, mette in coda un annuncio a tutto schermo.
6. La vista rilegge lo stato (`GameStatus`) e aggiorna barre, sprite e pulsanti.
7. Dopo una breve pausa (`EnemyTurnScheduler`) la vista chiede al controller di far rispondere il nemico, e il ciclo si ripete dal punto 4.

I due tempi del turno (azione della giocatrice, poi risposta del nemico) sono separati di proposito: permettono alla vista di inserire pause e animazioni senza che `Game` ne sappia niente.

## Le responsabilità individuate

Ogni classe ha un compito solo. Le responsabilità più importanti:

| Responsabilità | Chi se ne occupa |
|---|---|
| Regole del combattimento e avanzamento della partita | `Game` |
| Costruire una partita (nuova o ripresa) | `GameFactory` |
| Fornire i livelli | `LevelProvider` (implementata da `LevelFactory`) |
| Decidere la vita massima di ogni livello | `HealthProgression` (implementata da `LinearHealthProgression`) |
| Scoprire che cosa è stato ottenuto con una ricompensa | `Loadout` |
| Descrivere ciò che accade come dato | `GameEvent` |
| Descrivere lo stato per la vista | `GameStatus` |
| Descrivere lo stato da salvare | `GameState` |
| Ricevere i comandi dell'utente | `GameController` |
| Decidere quando salvare e quando cancellare | `CheckpointManager` |
| Conservare il checkpoint | `GameRepository` (implementata da `JsonGameRepository`) |
| Trasformare gli eventi in frasi | `EventTextFormatter` |
| Decidere quale animazione far partire | `EventAnimationMapper` |
| Scegliere quali sprite e sfondi usare e caricarli | `SpriteProvider`, `BackgroundProvider`, `ImageLoader` |
| La logica dei frame di un'animazione, senza JavaFX | `FramePlayer` |
| Disegnare e animare | le classi di `view` e `view.component` |
| Assemblare l'applicazione e collegare le parti | `NoxApp`, `AppNavigator` |

## I principi SOLID nel progetto

### S, responsabilità singola

Ogni classe ha un solo motivo per cambiare. Esempi:

- `Game` contiene solo le regole: non salva, non sceglie testi e non disegna.
- Il **quando salvare** non sta in `Game` né nel controller, ma in `CheckpointManager`.
- Le **frasi mostrate** non stanno nel dominio ma solo in `EventTextFormatter`: tradurre il gioco vuol dire modificare quella sola classe.
- La **logica dei frame** di un'animazione sta in `FramePlayer`, che non usa JavaFX, ed è quindi testabile. `SpriteView` si limita a disegnare.
- Il **caricamento** di sprite e immagini è diviso in `SpriteConfigLoader` (legge il JSON), `ResourceImageLoader` (carica e tiene in cache le immagini) e `ResourceSpriteProvider` (compone le due cose).
- `GameView` delega le sue parti a `FighterPanel` (nome, barra e sprite di un combattente), `ActionBar` e `EnemyTurnScheduler` (la pausa prima della risposta del nemico).

### O, aperto all'estensione, chiuso alla modifica

Aggiungere funzionalità non richiede di modificare `Game`:

- una **nuova arma** è una nuova implementazione di `Weapon`;
- una **nuova abilità** è una nuova implementazione di `PassiveAbility` o `ActiveAbility`;
- una **nuova ricompensa** è una nuova implementazione di `Reward`;
- un **nuovo boss** è una sottoclasse di `Enemy`, che ridefinisce `attack`;
- un **nuovo supporto di salvataggio** è una nuova implementazione di `GameRepository`;
- una **nuova fonte di livelli** (per esempio un file) è una nuova implementazione di `LevelProvider`;
- un **nuovo bilanciamento della vita** è una nuova implementazione di `HealthProgression`.

`GameEvent` è un'interfaccia `sealed` e gli `switch` che la usano non hanno ramo `default`. È una scelta voluta: aggiungere un evento fa fallire la compilazione in tutti i punti da aggiornare, così nessun evento resta senza testo o animazione. Lo stesso vale per `EnemyEffect.Kind`.

I passaggi concreti sono in [[Estensibilità]].

### L, sostituibilità

Le sottoclassi si possono usare dove si usa la classe base, senza sorprese:

- `Game` lavora su `Enemy`, e funziona con qualunque boss (i test lo usano anche con un `Enemy` generico).
- `Hero` e `Nox` rispettano il contratto di `Entity`, che mantiene la vita sempre tra 0 e il massimo.
- Le abilità passive **non hanno stato proprio**: ricevono il numero del turno e decidono in base a quello, quindi il loro comportamento è prevedibile anche dopo un caricamento.
- Un `Reward` dipende solo dall'eroe, quindi può essere riapplicato in `GameFactory.restore` per ricostruire l'equipaggiamento.

### I, interfacce piccole

Le interfacce sono ridotte a ciò che serve:

- `Weapon` ha due metodi (nome e danno), `Reward` ne ha uno, `GameEventListener` uno.
- `PotionHolder` è separata da `Hero`, perché non tutti gli eroi devono portare pozioni. `Game` richiede un eroe che sia **anche** `PotionHolder` (tipo intersezione `T extends Hero & PotionHolder`).
- `ImageLoader`, `BackgroundProvider` e `SpriteProvider` sono tre interfacce distinte, ciascuna con un compito.

### D, dipendere da astrazioni

`Game` conosce solo interfacce: `LevelProvider`, `HealthProgression` e `GameEventListener`. Non sa da dove arrivano i livelli, né chi ascolta gli eventi. Allo stesso modo `CheckpointManager` dipende da `GameRepository` e non da JSON. Tutte le dipendenze vengono **passate dall'esterno** nei costruttori.

Le parti vengono collegate in un unico punto, `NoxApp`, la radice di composizione: lì si creano il repository, i provider, la factory, il listener e il navigatore. Il resto del codice non costruisce da solo le proprie dipendenze.

## Come comunicano le parti, e perché

- **Eventi invece di testo.** `Game` non produce frasi: emette dati immutabili (`GameEvent`). Così lo stesso gioco può essere mostrato con una GUI, una console o un client web, e ogni client sceglie come presentare gli eventi.
- **Fotografie invece di oggetti.** La vista legge solo `GameStatus`, con valori copiati, e non accede mai direttamente a eroe e nemici.
- **Checkpoint fuori dalle regole.** `Game` non sa che esiste la persistenza: espone `snapshot()` e basta. Tutta la politica del salvataggio è in `CheckpointManager`.
- **Il controller non dipende da JavaFX.** Un'altra interfaccia lo riusa così com'è.

Per le altre scelte di progetto e per i punti migliorabili vedi [[Scelte e limiti]].