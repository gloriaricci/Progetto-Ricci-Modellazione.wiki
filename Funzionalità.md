# Funzionalità

Questa pagina descrive che cosa fa il gioco dal punto di vista di chi gioca. Come è costruito il codice è spiegato in [[Architettura e responsabilità]].

## Trama e obiettivo

Nox è la protagonista. Per liberare la città dallo Shimmer deve superare cinque livelli e sconfiggere in ciascuno un boss, fino al **Barone dello Shimmer**, il creatore dello Shimmer. Se lo sconfigge vince il gioco. Se la sua vita arriva a zero, la partita finisce con un game over.

## Come funziona un turno

Il combattimento è a turni, in due tempi:

1. **Tocca a Nox.** Sceglie una sola azione: attacco, abilità attiva oppure pozione.
2. **Risponde il nemico.** Dopo una breve pausa, perché si veda la mossa di Nox, il nemico attacca.

Finché il nemico non ha risposto, i pulsanti restano bloccati. Se un'azione di Nox sconfigge il nemico, quest'ultimo non risponde.

Non consumano il turno:
- la pozione **rifiutata** (vita già piena o pozioni finite): il nemico non risponde e Nox può scegliere un'altra azione.

Non fanno avanzare il contatore dei turni delle abilità passive:
- bere una pozione (valgono solo gli attacchi e l'uso dell'abilità attiva).

## I cinque livelli

| Livello | Boss | Vita | Attacco | Ricompensa a fine livello |
|---|---|---|---|---|
| 1 | Collezionista di ossa | 100 | 15 | abilità passiva **Scatto Rapido** |
| 2 | Madre Brassmonkey | 140 | 20 | arma **Spada** |
| 3 | I Gemelli (Gemello 1 e Gemello 2) | 100 ciascuno | 17 | **La Grande Spada dei Templari** e abilità passiva **Cura dei Templari** |
| 4 | Duchessa di Sangue | 220 | 30 | abilità attiva **Furia Shimmer** |
| 5 | Barone dello Shimmer | 300 | 35 | nessuna: vittoria |

Al livello 3 i boss sono due gemelli: si affrontano uno dopo l'altro e, quando il primo muore, arriva subito il secondo. La ricompensa si ottiene solo dopo aver sconfitto entrambi, e tra un gemello e l'altro la vita di Nox non viene ripristinata.

### Poteri speciali dei boss

I boss dei livelli 4 e 5 hanno una meccanica propria, ogni due attacchi:

- **Duchessa di Sangue**: ruba vita e recupera 10 punti vita.
- **Barone dello Shimmer**: con la distorsione temporale ricarica 20 punti vita (mai oltre la sua vita massima).

Gli altri boss attaccano e basta.

## La vita di Nox

La vita massima di Nox cresce a ogni livello e viene **ripristinata del tutto** quando inizia il livello successivo:

| Livello | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Vita massima | 100 | 140 | 180 | 220 | 260 |

Quindi la vita massima parte da 100 e aumenta di 40 a ogni livello.

## Armi e abilità: niente inventario

Nox ha sempre **una sola arma**, **una sola abilità passiva** e **una sola abilità attiva**. Quando ne ottiene una nuova, questa **sostituisce** la precedente. Non esistono inventario né negozio.

Si parte con il **Pugnale**.

### Armi

| Arma | Danno | Quando si ottiene |
|---|---|---|
| Pugnale | 15 | all'inizio |
| Spada | 22 | fine livello 2 |
| La Grande Spada dei Templari | 30 | fine livello 3 |

### Abilità passive (sempre attive)

Non richiedono nessuna azione della giocatrice. Si basano sul numero del **turno di Nox**, che conta gli attacchi e gli usi dell'abilità attiva (non le pozioni) e non si azzera tra un nemico e l'altro.

| Abilità | Effetto | Quando si ottiene |
|---|---|---|
| Scatto Rapido | nei turni pari (il secondo, il quarto...) l'attacco fa **+5 danni** | fine livello 1 |
| Cura dei Templari | ogni terzo turno, prima dell'azione, Nox recupera **15 punti vita** | fine livello 3 (sostituisce Scatto Rapido) |

### Abilità attiva

| Abilità | Effetto | Quando si ottiene |
|---|---|---|
| Furia Shimmer | Nox attacca **due volte di fila**: il danno normale viene inflitto due volte, in un solo turno. **Ogni terzo uso** le costa **5 punti vita** | fine livello 4 |

L'abilità si usa con un pulsante circolare sullo schermo, che compare solo quando Nox ha un'abilità attiva da usare. L'uso consuma il turno come un attacco. Non c'è un limite di usi, ma il contraccolpo ogni tre usi e il fatto che sia l'unica azione del turno ne bilanciano la potenza.

### L'equipaggiamento in ogni livello

| Livello | Arma | Passiva | Attiva |
|---|---|---|---|
| 1 | Pugnale | nessuna | nessuna |
| 2 | Pugnale | Scatto Rapido | nessuna |
| 3 | Spada | Scatto Rapido | nessuna |
| 4 | Grande Spada dei Templari | Cura dei Templari | nessuna |
| 5 | Grande Spada dei Templari | Cura dei Templari | Furia Shimmer |

## Le pozioni

Nox ha **due pozioni di cura per tutta la durata del gioco**: non si ricaricano al cambio di livello. Ciascuna cura **40 punti vita**, mai oltre la vita massima.

Usare una pozione consuma il turno, quindi il nemico risponde. Viene rifiutata, senza consumare né la pozione né il turno, se:
- la vita è già al massimo ("La tua vita è già al massimo.");
- le pozioni sono finite ("Non ci sono più pozioni.").

Sullo schermo le pozioni sono due cerchi: colorati se disponibili, grigi se già usati.

## Salvataggio e ripresa

Il gioco salva un **checkpoint all'inizio di ogni livello** a partire dal secondo, cioè quando si passa al livello successivo. Il checkpoint contiene livello, vita e pozioni. Per i dettagli vedi [[Dati e persistenza]].

- **Inizia a giocare**: riprende dall'ultimo checkpoint, se esiste; altrimenti parte dal livello 1.
- **Ricomincia il gioco**: cancella il salvataggio e riparte dal livello 1 (disattivato se non c'è un salvataggio).
- Se Nox viene sconfitta, il checkpoint resta: tornando al menu e premendo "Inizia a giocare" si ricomincia **dall'inizio del livello** in cui è stata sconfitta, con il nemico a vita piena.
- Se si esce dal gioco a metà livello, si riparte dall'ultimo checkpoint, non dal punto in cui si era arrivati.
- Quando la partita viene vinta, il salvataggio viene cancellato.

Arma e abilità non sono nel salvataggio: vengono ricostruite rigiocando le ricompense dei livelli già superati.

## Le schermate

**Menu**: titolo "Benvenuto nel gioco" e i due pulsanti. Lo sfondo è lo stesso del gioco.

**Schermata di combattimento**
- in alto, il numero del livello;
- a sinistra Nox, a destra il nemico, ciascuno con nome, barra della vita (verde, poi arancione sotto il 50% e rossa sotto il 25%) e sprite animato;
- lo **sfondo** del gioco, uguale per tutti i livelli;
- in basso un **registro** con le ultime tre righe di testo: le nuove arrivano in fondo, le vecchie salgono e sbiadiscono fino a sparire;
- i pulsanti **Attacco**, le **pozioni**, l'**abilità** (quando disponibile) e **Menu**, per tornare al menu.

**Annunci a tutto schermo**: compaiono su sfondo scuro e si chiudono con un clic. Sono tre:
- l'inizio di un livello, con il numero e il nome del boss;
- una ricompensa ottenuta;
- l'arrivo del secondo gemello.

Mentre un annuncio è a schermo i pulsanti sono bloccati e la risposta del nemico aspetta la sua chiusura.

**Fine partita**: schermata **Vittoria!** oppure **GAME OVER**, con il pulsante "Torna al menu".

**Animazioni**: gli sprite hanno un'animazione di riposo continua. Quando qualcuno attacca parte l'animazione di attacco; per Nox c'è anche quella dell'abilità.

**Testi**: tutti i testi usano il font pixelato Press Start 2P. Ogni evento di gioco (attacco, cura, ricompensa, potere speciale di un boss, rifiuto di un'azione) ha la sua frase nel registro.

## Dalle idee iniziali a quello che è stato realizzato

Il progetto è partito da un'idea di gioco con cinque livelli, boss e abilità. Questa tabella riassume dove l'implementazione si discosta dall'idea, o aggiunge qualcosa:

| Idea | Realizzazione |
|---|---|
| Scatto Rapido: "ogni 2 turni +5 di danno" | nei turni pari (2, 4, 6...) l'attacco fa +5 danni |
| Furia Shimmer: "per un breve periodo raddoppia la velocità, due attacchi di fila" | un'azione che infligge due volte il danno in un solo turno; il costo di 5 punti vita scatta ogni terzo uso |
| Se non c'è abilità, un messaggio dice che non si ha ancora un'abilità | il pulsante dell'abilità è nascosto finché non si ottiene la prima abilità attiva |
| Pulsanti del menu "Nuova partita" e "Continua" | "Inizia a giocare" (riprende o parte da zero) e "Ricomincia il gioco" |
| Vita e cure non specificate | vita massima 100 + 40 a ogni livello; pozioni da 40; boss 4 e 5 con recupero di vita ogni due attacchi |
| Nuvolette dei nemici, schermo nero con Madre Brassmonkey, schermate di storia | non realizzati: vedi [[Scelte e limiti]] |
| Uno sfondo diverso per ogni livello | un solo sfondo per tutto il gioco; il codice supporta già sfondi per livello (vedi [[Estensibilità]]) |