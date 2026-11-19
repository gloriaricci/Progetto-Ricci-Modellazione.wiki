# Estensibilità

Il progetto è stato pensato perché si possano aggiungere funzionalità senza riscrivere le regole di gioco, e perché lo stesso gioco possa girare su altri dispositivi (mobile, web). Questa pagina spiega **come**, con una ricetta per ogni tipo di estensione. Il perché di questa organizzazione è in [[Architettura e responsabilità]].

## I punti di estensione

| Punto di estensione | Interfaccia o classe | Oggi implementata da |
|---|---|---|
| Armi | `Weapon` | `Pugnale`, `Spada`, `SpadaTemplari` |
| Abilità passive | `PassiveAbility` | `ScattoRapido`, `CuraDeiTemplari` |
| Abilità attive | `ActiveAbility` | `FuriaShimmer` |
| Ricompense | `Reward` | cinque classi `Reward...` |
| Nemici e boss | `Enemy` (si estende) | i cinque boss in `model.enemy` |
| Effetti speciali dei boss | `EnemyEffect.Kind` | `LIFE_STEAL`, `TIME_DISTORTION` |
| Fonte dei livelli | `LevelProvider` | `LevelFactory` |
| Bilanciamento della vita | `HealthProgression` | `LinearHealthProgression` |
| Eventi di gioco | `GameEvent` (`sealed`) | 14 eventi |
| Salvataggio | `GameRepository` | `JsonGameRepository` |
| Chi ascolta il gioco | `GameEventListener` | `GuiEventListener` |
| Sprite, sfondi, immagini | `SpriteProvider`, `BackgroundProvider`, `ImageLoader` | le classi `Resource...` |

## Ricette per il gioco

I nomi di classi e di package sono esempi. Tutte le classi stanno nel package radice `it.unicam.cs.mpgc.rpg129873`.

### Aggiungere un'arma

1. Crea una classe nel package `weapon` che implementa `Weapon`:

```java
public class AscaDiFuoco implements Weapon {
    @Override
    public String getName() {
        return "Ascia di fuoco";
    }

    @Override
    public int getDamage() {
        return 40;
    }
}
```

2. Crea una ricompensa nel package `reward` che la assegna (vedi sotto, "Aggiungere una ricompensa").
3. Collega la ricompensa a un livello in `LevelFactory`.

`Game` non cambia. Il nome dell'arma deve essere **diverso** da quello dell'arma che sostituisce, perché `Loadout` confronta per nome: è così che il gioco si accorge di cosa è cambiato e mostra l'annuncio della ricompensa.

### Aggiungere un'abilità passiva

Una passiva modifica il danno e/o agisce all'inizio del turno. Riceve il numero del turno e **non deve tenere contatori propri**: così il suo comportamento è prevedibile anche dopo un caricamento.

```java
public class Rabbia implements PassiveAbility {
    @Override
    public String getName() {
        return "Rabbia";
    }

    @Override
    public int modifyDamage(int damage, int turn) {
        return (turn % 5 == 0) ? damage * 2 : damage;
    }
}
```

`modifyDamage` può essere chiamato più volte nello stesso turno, quindi non deve avere effetti collaterali. Per agire all'inizio del turno (come la cura dei Templari) si ridefinisce `onTurnStart`. Poi serve una ricompensa che la assegni.

### Aggiungere un'abilità attiva

```java
public class ColpoPotente implements ActiveAbility {
    @Override
    public String getName() {
        return "Colpo potente";
    }

    @Override
    public void use(Hero owner, Entity target) {
        target.takeDamage(owner.getAttackPower() * 3);
    }
}
```

Importante: `Game` ricava danno e contraccolpo **confrontando la vita prima e dopo** l'uso. L'effetto deve quindi passare da `takeDamage` e `heal` e non modificare la vita in altro modo. L'animazione `ability` di Nox in `sprites.json` parte da sola.

L'eroe ha **un solo slot** per l'abilità attiva: una nuova sostituisce la precedente.

### Aggiungere una ricompensa

```java
public class RewardAscaDiFuoco implements Reward {
    @Override
    public void apply(Hero hero) {
        hero.setWeapon(new AscaDiFuoco());
    }
}
```

Una ricompensa può cambiare più slot insieme (come `RewardSpadaTemplari`, che assegna arma e passiva). Deve dipendere **solo dall'eroe**, perché `GameFactory.restore` la riapplica per ricostruire l'equipaggiamento di un salvataggio. Non serve emettere eventi: `Game` annuncia da solo ciò che è cambiato.

### Aggiungere un boss

1. Crea una sottoclasse di `Enemy` nel package `model.enemy`:

```java
public class GolemDiOssa extends Enemy {
    public GolemDiOssa() {
        super("boss6", "Golem di ossa", 350, 40);
    }
}
```

L'identificatore (`boss6`) collega il boss al suo sprite.

2. Per un comportamento speciale, ridefinisci `attack` e segnala l'effetto con `setEvent`, come fanno `DuchessaDiSangue` e `BaroneShimmer`.
3. Per lo **sprite**, aggiungi una voce in `sprites.json` con la stessa chiave (`boss6`) e il file nella cartella degli sprite. In alternativa, basta un file `boss6.png` in `images/sprites/`: viene mostrato come immagine fissa. Se non c'è nessuno dei due, la vista mostra un riquadro colorato e il gioco funziona comunque.
4. Inserisci il boss in un livello (vedi sotto).

### Aggiungere un nuovo effetto speciale dei boss

1. Aggiungi un valore a `EnemyEffect.Kind`.
2. Il compilatore segnala l'`switch` da aggiornare, in `EventTextFormatter.specialText`: aggiungi lì la frase.
3. Usa il nuovo valore nel boss, con `setEvent`.

### Aggiungere un livello

1. In `LevelFactory`, aggiungi una voce alla lista `LEVELS`. La **posizione** nella lista è il numero del livello e deve coincidere con quello passato a `Level`:

```java
() -> new Level(6, List.of(new GolemDiOssa()), new RewardNessuna())
```

2. Ogni voce è un `Supplier`, non un livello già costruito: così ogni chiamata crea nemici nuovi a vita piena.
3. Il numero di livelli (`getTotalLevels`) si ricava dalla lista, quindi il resto si adegua da solo: `Game`, il salvataggio e `restore` funzionano senza modifiche.
4. La vita di Nox segue `HealthProgression`: il nuovo livello avrà 300 di vita massima con la progressione attuale (100 + 40 per livello).
5. Lo sfondo è facoltativo: se esiste `level6.gif` viene usato, altrimenti si usa lo sfondo predefinito.
6. Aggiorna `LevelFactoryTest`, che oggi verifica che i livelli siano cinque.

L'ultimo livello è quello che, una volta vinto, fa vincere la partita: se ne aggiungi uno, il livello che prima era l'ultimo deve avere una ricompensa vera al posto di `RewardNessuna`. Vedi anche i limiti in fondo alla pagina.

### Leggere i livelli da un file

Basta una nuova classe che implementa `LevelProvider` (che legga i livelli da JSON, per esempio) e passarla a `GameFactory` in `NoxApp`. Il contratto è che ogni chiamata a `createLevel` restituisca un livello **nuovo**, con nemici a vita piena.

### Cambiare il bilanciamento della vita

Si scrive un'altra implementazione di `HealthProgression` e la si passa al secondo costruttore di `GameFactory`, che accetta anche la progressione. Il valore restituito deve essere almeno 1.

### Aggiungere un nuovo evento

1. Aggiungi un record a `GameEvent`.
2. Il compilatore segnala tutti i punti da aggiornare: `EventTextFormatter` (`format`, `isAnnouncement`, `toAnnouncement`) ed `EventAnimationMapper`. Non ci sono rami `default` che possano nascondere un caso dimenticato.
3. Emetti l'evento da `Game`.

Il risultato è che nessun evento può restare senza testo o animazione.

### Tradurre il gioco

Tutte le frasi mostrate stanno in `EventTextFormatter`: il dominio non contiene testo. Tradurre il gioco vuol dire modificare quella classe (oppure farla leggere da file di lingua), senza toccare le regole.

## Ricette per la persistenza

### Salvare altrove (database, servizio remoto, web)

1. Scrivi una classe che implementa `GameRepository`, con `save`, `load` e `clear`.
2. In `NoxApp`, cambia la riga che crea `JsonGameRepository`, usando la nuova classe.

Nient'altro cambia: regole, controller e vista dipendono solo dall'interfaccia. Il contratto da rispettare è che `load` restituisca `Optional.empty()` per ogni salvataggio inutilizzabile (mai fatto, cancellato, illeggibile, non valido): il chiamante si comporta sempre allo stesso modo e inizia una nuova partita.

### Salvare più cose

`GameState` oggi contiene livello, vita e pozioni. Per salvare altro (per esempio più slot di salvataggio) si estende `GameState` e si aggiorna `Game.snapshot` e `GameFactory.restore`; il formato JSON segue da solo.

## Ricette per altre interfacce

È il punto che la specifica mette in evidenza: poter usare il gioco su dispositivi diversi.

Il **controller non dipende da JavaFX** e `Game` nemmeno. Una nuova interfaccia (console, mobile, web) deve fare quattro cose:

1. **Costruire la partita** con `GameFactory`, passando un proprio `GameEventListener`.
2. **Inviare i comandi** a `GameController` (`onAttack`, `onPotion`, `onAbility`, `onEnemyTurn`).
3. **Leggere lo stato** con `GameController.getStatus()`, che restituisce un `GameStatus` di sola lettura.
4. **Far rispondere il nemico** dopo l'azione della giocatrice: quando `isEnemyTurnPending()` è vero, chiamare `onEnemyTurn()` (quando e con quale pausa lo decide l'interfaccia).

Uno schema minimo, per una versione a console:

```java
GameEventListener console =
        event -> System.out.println(new EventTextFormatter().format(event));
Game game = new GameFactory(new LevelFactory(), console).newGame();
GameController controller = new GameController(
        game, new CheckpointManager(game, new JsonGameRepository(Path.of("nox-save.json"))));

controller.start();
controller.onAttack();
if (controller.isEnemyTurnPending()) {
    controller.onEnemyTurn();
}
```

`EventTextFormatter` e `EventAnimationMapper` stanno nel package `controller` e non usano JavaFX, quindi si possono riusare così come sono. Solo il package `view` è specifico di JavaFX. Una versione mobile o web sostituirebbe quel package con il proprio e riuserebbe tutto il resto.

## Riepilogo: che cosa si tocca

| Voglio aggiungere | Si crea | Si modifica |
|---|---|---|
| Un'arma | classe `Weapon`, una `Reward` | `LevelFactory` |
| Un'abilità | classe `PassiveAbility` o `ActiveAbility`, una `Reward` | `LevelFactory` |
| Un boss | sottoclasse di `Enemy`, voce in `sprites.json` | `LevelFactory` |
| Un effetto speciale | valore di `EnemyEffect.Kind` | `EventTextFormatter` |
| Un livello | (eventuale boss e ricompensa) | `LevelFactory`, `LevelFactoryTest` |
| Un evento | record in `GameEvent` | `Game`, `EventTextFormatter`, `EventAnimationMapper` |
| Un altro salvataggio | classe `GameRepository` | `NoxApp` |
| Un'altra interfaccia | nuova vista | solo il punto di avvio |

## Cosa non si estende ancora senza modifiche

Per onestà, ecco i punti in cui l'estensione richiede qualche modifica in più:

- **Testo della vittoria.** Le frasi di vittoria (in `EventTextFormatter` e in `AppNavigator`) citano esplicitamente il Barone dello Shimmer. Cambiare il boss finale significa aggiornare quei testi.
- **Un solo eroe.** `GameFactory` crea sempre Nox. `Game` accetta qualunque eroe che sia anche `PotionHolder`, ma per giocare con un altro personaggio serve una factory diversa.
- **Un solo slot per tipo.** L'eroe ha un'arma, una passiva e una attiva: più abilità attive contemporanee richiedono di cambiare `Hero`, `Game` e la barra dei comandi. È una scelta voluta dal progetto ("niente inventario").
- **Nomi delle animazioni.** `attack` e `ability` sono usati nel codice e devono coincidere con quelli in `sprites.json`. Un'animazione con un altro nome va aggiunta a `EventAnimationMapper`.
- **Livelli nel codice.** Oggi sono definiti in `LevelFactory`: leggerli da file richiede la nuova implementazione di `LevelProvider` descritta sopra.