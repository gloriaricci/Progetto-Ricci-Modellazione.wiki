# Uso dell'AI

Questa pagina è la dichiarazione dettagliata sull'uso di strumenti di intelligenza artificiale nel progetto, come richiesto dalla specifica. Una versione breve è nel [README del repository](https://github.com/gloriaricci/Progetto-Ricci-Modellazione#readme).

## Strumenti utilizzati

- **Claude** (Anthropic)
- **Gemini** (Google)

## Per quali attività

| Attività | Come ho usato l'AI | Che cosa ho fatto io |
|---|---|---|
| **Modifiche e rifiniture del codice** | Come supporto per modificare e migliorare il codice del progetto, in particolare nella fase di rifinitura sui principi SOLID e nei controlli finali. | Ho deciso io che cosa fare a ogni passo, ho scelto se accettare o no le modifiche proposte e ho verificato il risultato compilando, lanciando i test e giocando. |
| **Commenti Javadoc** | Per la scrittura della documentazione dei commenti `Javadoc` sulle classi e sulle interfacce. Si tratta solo di commenti: il codice non è stato modificato in questa fase. | Ho approvato la documentazione un gruppo di classi alla volta, e ho controllato che la build continuasse a riuscire. |
| **Utilizzo della grafica** | Come supporto per usare la grafica nel gioco: font pixelato, sfondo e sprite animati (configurazione degli sprite sheet, animazioni, stile dei testi e dei colori). | Gli asset li ho scelti e scaricati io. Per molti sprite ho preparato io le immagini, unendo o ritagliando i frame in un unico sheet. Ho scelto io i colori e l'aspetto delle schermate. |
| **Base per i testi della Wiki** | Per ottenere una prima base dei testi di questa Wiki, a partire dal codice. | Ho letto ogni pagina e l'ho confrontata con il progetto reale, correggendo ciò che non corrispondeva (per esempio la descrizione dello sfondo e dei pulsanti del menu). |

## Che cosa è mio

- **Scrittura del codice iniziale**: scrittura delle basi della maggior parte delle classi modificate e ridefinite poi con l'IA.
- **L'idea del gioco**: la storia di Nox, i cinque livelli, i boss, le armi e le abilità, e la regola di non avere inventario né negozio, sono nei miei documenti di partenza.
- **L'idea della grafica**: lo stile pixelato, le schermate, i pulsanti, le pozioni come cerchi e le schermate di vittoria e game over.
- **Le decisioni di progetto**: i numeri non presenti nell'idea (vita di Nox, cura delle pozioni, recuperi della Duchessa e del Barone) e la scelta di fermarsi con la grafica, che sono documentate in [[Scelte e limiti]].
- **La scelta degli asset** (vedi [[Crediti]]).

## Come ho verificato il lavoro

- Il progetto compila con `./gradlew build` e parte con `./gradlew run`.
- La suite di test ([[Test]]) contiene 136 test, tutti verdi.
- Ho provato il gioco, giocando i livelli, per controllare il comportamento che i test non coprono, cioè le schermate.