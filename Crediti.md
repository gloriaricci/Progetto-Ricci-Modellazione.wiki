# Crediti

Questa pagina elenca le risorse di terze parti usate nel progetto: il font, la grafica e le librerie.

## Font

| Risorsa | Autore | Licenza |
|---|---|---|
| **Press Start 2P** | CodeMan38 | SIL Open Font License 1.1 |

Il font è nella cartella `src/main/resources/fonts/`, insieme al testo della licenza (`OFL.txt`). Viene applicato a tutte le scritte del gioco.

## Sprite e sfondo

Gli sprite dei personaggi e lo sfondo sono stati **scaricati gratuitamente da internet e da itch.io** e dichiarati liberamente utilizzabili. Per questi asset **non ho a disposizione l'indicazione dell'autore né della licenza**, e per questo non posso citarli per nome.

Gli asset si trovano in `src/main/resources/images/`. Per alcuni sprite ho dovuto **adattare le immagini originali**:

| Personaggio | File nel progetto | Lavorazione |
|---|---|---|
| Nox | `sprites/nox.png` | sprite sheet a griglia usato così com'è |
| Collezionista di ossa | `sprites/boss1.png` | immagine originale con tutte le animazioni |
| Madre Brassmonkey | `sprites/boss2.png` | 14 immagini separate (idle e attacco) unite in un unico sheet |
| Gemello 1 e Gemello 2 | `sprites/boss3a.png`, `sprites/boss3b.png` | un'immagine per gemello, con idle e attacco, assemblate in sheet |
| Duchessa di Sangue | `sprites/boss4.png` | due strisce (idle e attacco) unite in un unico sheet |
| Barone dello Shimmer | `sprites/bossFinale.png` | ritagliato da uno sheet più grande, in cui il boss compare solo da una certa colonna |
| Sfondo | `background.gif` | usato per tutto il gioco |

Le animazioni di ogni sprite sono descritte in `sprites.json` (vedi [[Dati e persistenza]]).

Se un autore riconosce un proprio lavoro, può segnalarlo e l'attribuzione verrà aggiunta.

## Librerie e strumenti

| Libreria | Uso | Licenza |
|---|---|---|
| **JavaFX** (OpenJFX) | interfaccia grafica | GPL v2 con Classpath Exception |
| **Gson** (Google) | lettura e scrittura dei file JSON | Apache 2.0 |
| **JUnit** | test automatici | Eclipse Public License 2.0 |
| **Gradle** | build ed esecuzione | Apache 2.0 |

## Strumenti di AI

Gli strumenti di intelligenza artificiale utilizzati e lo scopo sono dichiarati in [[Uso dell AI]].