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
| `GameEventListener` (interfaccia) | Il canale con cui `Game` comunica che cosa accade senza sapere chi ascolta. Una GUI, una