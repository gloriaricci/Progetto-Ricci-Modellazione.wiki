# Classi e interfacce

Questa pagina elenca tutte le classi e le interfacce del progetto, raggruppate per package, con la responsabilità di ciascuna. Il package radice è `it.unicam.cs.mpgc.rpg129873`. Per capire come lavorano insieme vedi [[Architettura e responsabilità]].

Legenda: **(interfaccia)**, **(classe astratta)**, **(record)** indicano il tipo; senza indicazione si tratta di una classe normale. Un *record* è una classe Java immutabile fatta per contenere dati.

## `model`: chi combatta

| Tipo | Responsabilità |
|---|---|
| `Entity` (classe astratta) | Base comune di chiunque combatta, eroe e nemici. Tiene identificatore, nome, vita massima, vita attuale e potenza d'attacco di base. Garantisce che la vita resti sempre tra 0 e il massimo: `takeDamage` e `heal` ignorano valori negativi, `setCurrentHp` limita il valore, `setMaxHp` lo valida e abbassa la vita attuale se supera il nuovo massimo. L'identificatore serve anche alla vista per scegliere lo sprite. |
| `Hero` | L'eroe controllato dalla giocatrice. Ha **una sola** arma, **una sola** abilità passiva e **una sola** abilità attiva: ogni nuova ricompensa sostituisce la precedente. Tiene il contatore dei turni (`turnCount`), che serve alle abilità passive. Il danno di un attacco è la potenza di base più il danno dell'arma, poi modificato dalla passiva. |
| `Nox` | La protagonista: un `Hero` con vita iniziale 100 che porta due pozioni da 40 punti vita. Implementa `PotionHolder`. |
| `PotionHolder` (interfaccia) | Il contratto di chi porta pozioni (`usePotion`, `getPotionsCount`, `getMaxPotions`). È separata da `Hero` perché non tutti gli eroi devono averle. `usePotion` restituisce falso, senza consumare nulla, se le pozioni sono finite o la vita è già piena. |
| `Enemy` | Nemico base: attacca l'eroe infliggendo la propria potenza d'attacco. I boss con una meccanica speciale ridefiniscono `attack` e segnalano l'effetto con `setEvent`. `consumeEvent` restituisce l'effetto dell'ultimo attacco e lo cancella: ogni effetto si legge una sola volta. |
| `EnemyEffect` (record) | Descrive un effetto speciale di un nemico (tipo `LIFE_STEAL` o `TIME_DISTORTION` e quantità di vita recuperata) come **dato**, non come testo. La frase la compone `EventTextFormatter`. |

## `model.enemy`: i boss

Ogni boss è una sottoclasse di `Enemy` con i propri numeri. L'identificatore coincide con la chiave dello sprite in `sprites.json`.

| Classe | Identificatore | Vita | Attacco | Comportamento |
|---|---|---|---|---|
| `CollezionistaDiOssa` | `boss1` | 100 | 15 | attacco semplice |
| `MadreBrassmonkey` | `boss2` | 140 | 20 | attacco semplice |
| `IGemelli` | scelto alla creazione | 100 | 17 | attacco semplice. Una sola classe per entrambi i gemelli: identificatore e nome si passano al costruttore (`boss3a`/`Gemello 1` e `boss3b`/`Gemello 2`) |
| `DuchessaDiSangue` | `boss4` | 220 | 30 | ogni due attacchi recupera 10 punti vita (`LIFE_STEAL`) |
| `BaroneShimmer` | `bossFinale` | 300 | 35 | ogni due attacchi recupera 20 punti vita (`TIME_DISTORTION`), mai oltre il massimo |

## `weapon`: le armi

| Tipo | Responsabilità |
|---|---|
| `Weapon` (interfaccia) | Un'arma: nome e danno. Aggiungerne una vuol dire scrivere una nuova implementazione e una `Reward` che la assegni. |
| `Pugnale` | Danno 15. L'arma di partenza. |
| `Spada` | Danno 22. |
| `SpadaTemplari` | Danno 30. Nome: "La Grande Spada dei Templari". |

## `ability`: le abilità

| Tipo | Responsabilità |
|---|---|
| `PassiveAbility` (interfaccia) | Abilità sempre attiva, che non richiede azioni della giocatrice. Ha due punti di aggancio, entrambi con comportamento di default che non cambia nulla: `onTurnStart` (all'inizio del turno, prima dell'azione) e `modifyDamage` (modifica il danno). Riceve il numero del turno e non tiene contatori propri. |
| `ActiveAbility` (interfaccia) | Abilità che la giocatrice attiva con il pulsante. Usarla consuma il turno come un attacco. `Game` ricava danno e contraccolpo dalla differenza di vita prima e dopo l'uso, quindi l'effetto deve passare da `takeDamage` e `heal`. |
| `ScattoRapido` | Passiva: nei turni pari l'attacco fa +5 danni. |
| `CuraDeiTemplari` | Passiva: ogni terzo turno, prima dell'azione, recupera 15 punti vita. |
| `FuriaShimmer` | Attiva: infligge il danno normale due volte di fila. Ogni terzo uso costa 5 punti vita a chi la usa. Tiene il contatore degli usi, che dopo un caricamento riparte da zero. |

## `reward`: le ricompense

| Tipo | Responsabilità |
|---|---|
| `Reward` (interfaccia) | Ciò che l'eroe riceve sconfiggendo l'ultimo nemico di un livello. Può cambiare più di uno slot insieme. Non emette eventi (se ne accorge `Game`, vedi `Loadout`) e dipende solo dall'eroe, perché `GameFactory.restore` la riapplica per ricostruire l'equipaggiamento. |
| `RewardScattoRapido` | Assegna `ScattoRapido`. |
| `RewardSpada` | Assegna `Spada`. |
| `RewardSpadaTemplari` | Assegna `SpadaTemplari` **e** `CuraDeiTemplari`. |
| `RewardFuriaShimmer` | Assegna `FuriaShimmer`. |
| `RewardNessuna` | Per i livelli senza ricompensa (l'ultimo): non cambia nulla, di proposito. Evita di usare `null`. |

## `level`: i livelli

| Tipo | Responsabilità |
|---|---|
| `Level` | Un livello: i nemici da affrontare uno dopo l'altro (più di uno per i gemelli), la ricompensa e il punto a cui è arrivato lo scontro. Ogni istanza serve **per una sola partita**: per ricominciare serve un livello nuovo. Non applica la ricompensa da solo, lo fa `Game`. |
| `LevelProvider` (interfaccia) | Punto di estensione: fornisce i livelli numerati da 1 a `getTotalLevels()`. Ogni chiamata deve restituire un livello **nuovo**, con nemici a vita piena, perché i nemici sono oggetti modificabili e riusarli porterebbe in una nuova partita i danni della precedente. |
| `LevelFactory` | Implementazione che definisce i cinque livelli nel codice. Ogni livello è un `Supplier`, in modo che ogni chiamata crei nemici nuovi. |

## `game`: le regole della partita

| Tipo | Responsabilità |
|---|---|
| `Game` | Le regole di una partita: tiene l'eroe, il livello corrente e a chi tocca. Il turno ha due tempi: la giocatrice agisce (`playerAttack`, `playerUsePotion`, `playerUseActiveAbility`), poi risponde il nemico (`enemyTurn`). Dopo ogni mossa valuta l'esito: eroe morto, nemico successivo (i gemelli), ricompensa e livello successivo, vittoria. Non conosce grafica né salvataggi. Non è thread-safe. Il costruttore richiede un eroe che sia anche `PotionHolder` (`T extends Hero & PotionHolder`). |
| `GameFactory` | L'unico punto che sa come si costruisce una `Game`. `newGame()` parte dal livello 1; `restore(GameState)` riprende da un salvataggio, ricostruendo arma e abilità **rigiocando in ordine le ricompense** dei livelli già superati. Rifiuta con `IllegalArgumentException` un livello che non esiste. |
| `GameEvent` (interfaccia `sealed`) | Tutto ciò che può accadere in una partita, come dato immutabile. Ogni evento è un record: `LevelStarted`, `EnemyArrived`, `EnemyDefeated`, `HeroAttacked`, `AbilityUsed`, `RecoilTaken`, `HeroHealed`, `PotionUsed`, `ActionRefused`, `EnemyAttacked`, `EnemySpecial`, `RewardGained`, `HeroDefeated`, `GameWon`. Contiene anche due enumerazioni, `RefusalReason` (vita piena, niente pozioni) e `RewardKind` (arma, passiva, attiva). |
| `GameEventListener` (interfaccia) | Il canale con cui `Game` comunica che cosa accade senza sapere chi ascolta. Una GUI, una console o un client web possono implementarla senza toccare le regole. È chiamata in modo sincrono, quindi deve essere veloce. |
| `GameState` (record) | I dati minimi salvati su disco: livello, vita e pozioni. Il costruttore rifiuta valori non validi, quindi un file alterato viene scartato già in lettura. |
| `GameStatus` (record) | La fotografia **di sola lettura** per la vista, con valori copiati (livello, vita, pozioni, identificatori e nomi, abilità disponibile, partita finita o vinta). La vista legge solo questa. |
| `HealthProgression` (interfaccia) | Decide la vita massima dell'eroe a un dato livello. Per cambiare il bilanciamento basta un'altra implementazione. |
| `LinearHealthProgression` | 100 al primo livello, più 40 a ogni livello successivo. |
| `Loadout` (record) | La fotografia dell'equipaggiamento dell'eroe (arma, passiva, attiva) per nome. `Game` ne scatta una prima e una dopo la ricompensa, e `gainedSince` produce un evento per ogni slot cambiato: così le ricompense non devono dichiarare da sole cosa hanno assegnato. |

## `controller`: il collegamento tra vista e regole

| Tipo | Responsabilità |
|---|---|
| `GameController` | L'unico punto di contatto tra vista e regole. Traduce i comandi (attacco, pozione, abilità, risposta del nemico) in chiamate a `Game`, passando sempre da `CheckpointManager`. Non dipende da JavaFX. |
| `CheckpointManager` | Decide quando salvare e quando cancellare il salvataggio, dopo ogni azione: partita vinta, cancella; partita in corso e livello cambiato, salva un checkpoint; altrimenti nulla. Dopo una sconfitta il checkpoint resta. |
| `EventTextFormatter` | Trasforma gli eventi nelle frasi mostrate e stabilisce quali meritano un annuncio a tutto schermo. Tutte le frasi del gioco sono qui. Gli `switch` non hanno ramo `default`. |
| `EventAnimationMapper` | Decide quale animazione far partire e su chi (eroe o nemico) per ogni evento. I nomi `attack` e `ability` devono coincidere con quelli in `sprites.json`. |
| `AnimationCue` (record) | Un'indicazione di animazione: chi (`HERO` o `ENEMY`) e quale animazione. |
| `Announcement` (record) | Un annuncio a tutto schermo: titolo e sottotitolo. |

## `persistence`: il salvataggio

| Tipo | Responsabilità |
|---|---|
| `GameRepository` (interfaccia) | Punto di estensione per la persistenza: `save`, `load`, `clear`. Conserva **un solo** salvataggio alla volta. `load` restituisce `Optional.empty()` per un salvataggio mai fatto, cancellato, illeggibile o non valido. |
| `JsonGameRepository` | Salva il checkpoint in un file JSON con Gson. La scrittura è sicura contro le interruzioni: scrive prima su un file temporaneo e poi lo sposta al posto di quello vero. Un file mancante, con JSON malformato o con valori fuori intervallo vale come "nessun salvataggio". |

## `view`: schermate e avvio

| Tipo | Responsabilità |
|---|---|
| `Launcher` | Il punto di ingresso (`main`) indicato in `build.gradle`: avvia l'applicazione JavaFX. |
| `NoxApp` | L'applicazione JavaFX e la **radice di composizione**: crea repository, provider, factory, listener e navigatore e li collega. |
| `AppNavigator` | Gestisce le schermate (menu, partita, fine partita) e l'avvio delle partite: nuova, ripresa da salvataggio o ricominciata da capo. Usa una sola `Scene` e sostituisce solo la radice. Un salvataggio che non si riesce a ricostruire viene cancellato. |
| `GuiEventListener` | Collega `Game` alla vista. La factory riceve il listener alla creazione, ma la vista esiste solo quando parte una partita: il listener resta lo stesso e il gestore viene sostituito a ogni partita. |
| `MenuView` | La schermata del menu. |
| `GameView` | La schermata di combattimento. Riceve gli eventi (registro, animazioni, annunci in coda) e rilegge lo stato per aggiornare barre, sprite e pulsanti. Mantiene bloccati i pulsanti mentre il nemico deve rispondere, c'è un annuncio o la partita è finita. |
| `EndView` | La schermata di vittoria o di game over, con il pulsante per tornare al menu. |

## `view.component`: componenti grafici

| Tipo | Responsabilità |
|---|---|
| `ActionBar` | Barra dei comandi: attacco, pozioni, abilità e menu. L'abilità compare solo quando è disponibile. |
| `HealthBar` | Barra della vita con colore verde, arancione o rosso in base alla percentuale rimasta. |
| `PotionIndicator` | I cerchi delle pozioni, colorati se disponibili e grigi se usati. |
| `FighterPanel` | Nome, barra della vita e sprite di un combattente, con spazio fisso per lo sprite, così le barre restano allineate. |
| `MessageLog` | Il registro di testo: mostra poche righe, le nuove in fondo e le vecchie che salgono e sbiadiscono. |
| `OverlayView` | Il pannello a tutto schermo degli annunci, che si chiude con un clic. |
| `LevelBackground` | Lo sfondo di un livello. Se manca l'immagine usa un colore pieno scelto in base al livello. |
| `BackgroundProvider` (interfaccia) | Fornisce lo sfondo di un livello. `Optional.empty()` vuol dire "nessuna immagine". |
| `ResourceBackgroundProvider` | Cerca lo sfondo del livello (`level<N>.gif`); se manca usa quello predefinito (`background.gif`). Oggi esiste solo `background.gif`, quindi tutti i livelli hanno lo stesso sfondo. |
| `ImageLoader` (interfaccia) | Carica un'immagine da un percorso. |
| `ResourceImageLoader` | Carica le immagini dalle risorse e le tiene in cache, anche quando mancano o sono rovinate. |
| `PixelFont` | Carica il font pixelato dalle risorse. |
| `DelayedTask` | Esegue un'azione dopo un ritardo e può annullarla. |
| `EnemyTurnScheduler` | Fa rispondere il nemico dopo una pausa fissa. Non programma nulla se la risposta non è in sospeso, se ce n'è già una programmata o se un annuncio è a schermo. |

## `view.component.sprites`: gli sprite animati

| Tipo | Responsabilità |
|---|---|
| `SpriteSpec` (record) | La descrizione di uno sprite sheet letta da `sprites.json`: file, dimensione di un frame, animazioni per nome e scala. L'animazione `idle` è obbligatoria e deve ripetersi. |
| `AnimationSpec` (record) | Una singola animazione: riga, frame di partenza, numero di frame, durata di ciascuno e se si ripete. |
| `Sprite` (record) | Un'immagine (lo sheet) abbinata alla sua descrizione. |
| `SpriteProvider` (interfaccia) | Fornisce lo sprite di un personaggio, cercato per identificatore. `Optional.empty()` vuol dire "nessuno sprite": la vista mostra un riquadro colorato. |
| `ResourceSpriteProvider` | Trova lo sprite: se l'identificatore è nella configurazione usa lo sheet animato descritto lì, altrimenti cerca un'immagine fissa con quel nome. |
| `SpriteConfigLoader` | Legge `sprites.json` dalle risorse. Se manca o non è valido non blocca il gioco: scrive un avviso e restituisce una configurazione vuota. |
| `FramePlayer` | La logica dei frame **senza JavaFX**: sa quale riga e colonna mostrare e quando tornare a `idle`. Per questo è testabile. |
| `SpriteView` | Disegna lo sprite animato ritagliando il frame corrente dallo sheet e cambiandolo con un timer. Se lo sprite non esiste mostra un riquadro colorato. |

## File di risorse (non Java)

| File | Contenuto |
|---|---|
| `images/sprites/sprites.json` | La descrizione degli sprite di Nox e dei boss: file, dimensione dei frame, scala e animazioni. Aggiungere o cambiare un'animazione non richiede di modificare il codice. |
| `pixel.css` | Lo stile grafico: colori, bottoni, titoli e testi. |
| `fonts/` | Il font Press Start 2P e la sua licenza. |
| `images/` | Lo sfondo del gioco (`background.gif`) e gli sprite. |