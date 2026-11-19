# Test

Il progetto ha una suite di test automatici scritta con **JUnit 6**. Questa pagina spiega che cosa viene verificato, come sono organizzati i test e che cosa non è coperto.

## Come lanciare i test

Da terminale, nella cartella del progetto:

```bash
./gradlew test
```

Anche `./gradlew build` li esegue. La suite contiene 136 test, che devono risultare tutti verdi. Gradle produce un report in `build/reports/tests/test/index.html`.

In IntelliJ: tasto destro sulla cartella `src/test/java` e **Run Tests**.

## Come sono organizzati

I test stanno in `src/test/java` e **rispecchiano la struttura dei package** del codice: la classe `Game` ha il suo test in `game.GameTest`, e così via. Ogni classe di test verifica una sola classe di produzione.

Alcune scelte ricorrenti:

- **Test sulle regole, senza grafica.** Il package delle regole non dipende da JavaFX, quindi tutta la logica di gioco si verifica senza avviare l'interfaccia. È una conseguenza diretta dell'architettura descritta in [[Architettura e responsabilità]].
- **Implementazioni finte al posto di quelle vere.** Dove una classe dipende da un'interfaccia, i test ne forniscono una versione semplificata:
  - `FakeLevelProvider` (classe di supporto) fornisce livelli costruiti dal test, con nemici di vita e attacco scelti per ogni caso;
  - `GameControllerTest` contiene un repository **in memoria**, che implementa `GameRepository` senza toccare il disco;
  - `GameTest` e `GameFactoryTest` passano come `GameEventListener` una semplice funzione che raccoglie gli eventi in una lista.
  Questo è possibile perché `Game`, `GameFactory` e `CheckpointManager` dipendono da interfacce e ricevono le dipendenze dal costruttore.
- **Cartelle temporanee per i file.** `JsonGameRepositoryTest` scrive in una cartella temporanea (`@TempDir`) che JUnit cancella da solo, così i test non toccano il vero `nox-save.json`.
- **Un comportamento per test.** I nomi dei test descrivono il comportamento atteso, per esempio `potionIsRefusedAtFullHp` o `aCorruptedFileIsTreatedAsNoSave`.

## Che cosa verificano

### `model`: chi combatte

| Classe di test | Che cosa verifica |
|---|---|
| `EntityTest` | la vita parte al massimo e resta sempre tra 0 e il massimo; danno e cura negativi sono ignorati; abbassare il massimo limita la vita attuale; identificatore nullo o vuoto e vita massima non valida sono rifiutati; un nome nullo ha un valore di riserva |
| `HeroTest` | il danno è quello dell'arma; una nuova arma sostituisce la precedente; l'attacco danneggia il nemico e attaccare `null` non fa nulla; senza abilità attiva non succede niente; **Scatto Rapido** dà +5 nei turni pari; una nuova passiva sostituisce la precedente; **Cura dei Templari** cura ogni terzo turno; **Furia Shimmer** raddoppia il danno e costa 5 punti vita ogni terzo uso |
| `NoxTest` | i valori iniziali (identificatore, nome, 100 punti vita, 2 pozioni); è un `Hero` e un `PotionHolder`; la pozione cura e si consuma; è rifiutata a vita piena o a pozioni finite; il conteggio delle pozioni resta tra 0 e il massimo |

### `model.enemy`: i boss

| Classe di test | Che cosa verifica |
|---|---|
| `BossBehaviourTest` | vita e attacco di tutti i boss corrispondono al progetto; un attacco danneggia l'eroe; il **Barone** recupera 20 punti vita ogni due attacchi, segnala l'evento una volta sola e non supera la vita massima; la **Duchessa** ruba vita ogni due attacchi |
| `DuchessaEventTest` | la Duchessa segnala l'evento di furto di vita al secondo attacco e non al primo |

### `reward` e `level`

| Classe di test | Che cosa verifica |
|---|---|
| `RewardTest` | ogni ricompensa assegna ciò che deve; la Spada sostituisce il Pugnale; la Spada dei Templari sostituisce arma **e** passiva; la ricompensa "nessuna" non cambia nulla |
| `LevelFactoryTest` | i livelli sono cinque e hanno i numeri 1-5; ciascuno inizia con il suo boss; i livelli 0, 6 e -1 sono rifiutati; ogni chiamata restituisce un livello **nuovo** (il danno di una partita non passa alla successiva); il livello 3 ha i due gemelli da affrontare in ordine; gli altri livelli non hanno un nemico successivo; l'ultimo non dà ricompensa |

### `game`: le regole della partita

| Classe di test | Che cosa verifica |
|---|---|
| `GameTest` | il flusso completo di una partita: l'inizio annuncia il livello; l'attacco danneggia il nemico e poi il nemico risponde; la giocatrice non può agire due volte prima della risposta; un nemico sconfitto non risponde; i gemelli si affrontano in ordine e solo dopo il secondo scatta la ricompensa e il livello successivo; il cambio di livello alza e ripristina la vita massima; sconfiggere l'ultimo boss vince il gioco; essere sconfitti lo termina; dopo la fine non succede più nulla; la pozione a vita piena è rifiutata **senza consumare il turno**; le pozioni finiscono; l'abilità non ancora sbloccata non fa nulla; lo stato per la vista descrive correttamente eroe, nemico, vittoria e sconfitta |
| `GameFactoryTest` | la nuova partita parte dal livello 1 con vita piena e il Pugnale; `restore` ricostruisce livello, vita e pozioni; **rigioca le ricompense** dei livelli superati (arma e abilità giuste); usa la vita massima del livello ripreso; rifiuta un livello oltre l'ultimo. Include un test di **bilanciamento**: il boss finale è battibile anche con la sola abilità e senza pozioni |
| `LoadoutTest` | il confronto tra equipaggiamento prima e dopo una ricompensa produce un evento per ogni slot cambiato e nessuno se non cambia nulla |
| `LinearHealthProgressionTest` | la vita parte da 100 e sale di 40 a livello; i livelli non validi sono rifiutati |

### `controller`: il collegamento tra vista e regole

| Classe di test | Che cosa verifica |
|---|---|
| `GameControllerTest` | la politica di salvataggio, con un repository in memoria: passare al livello successivo **salva** un checkpoint; un attacco normale non salva; vincere **cancella** il salvataggio; perdere **lo lascia** |
| `EventTextFormatterTest` | la frase prodotta per ogni tipo di evento; quali eventi sono annunci a tutto schermo e quali restano solo nel registro; la costruzione degli annunci; un evento che non è un annuncio viene rifiutato |
| `EventAnimationMapperTest` | l'attacco dell'eroe fa