# Nox

**Nox** è un gioco di ruolo a turni in Java, con interfaccia grafica JavaFX. La protagonista, Nox, attraversa cinque livelli e in ciascuno affronta un boss, fino a sconfiggere il creatore dello Shimmer e a liberare la città.

Il progetto è stato realizzato per il corso di Metodologie di Programmazione (Università di Camerino, AA 2025/26). Questa Wiki è la documentazione del progetto: descrive che cosa fa il gioco, come è organizzato il codice e come si può estendere.

## Il gioco in breve

- 5 livelli, un boss per livello (al livello 3 i boss sono due gemelli, che si affrontano uno dopo l'altro).
- Combattimento a turni: Nox agisce, poi risponde il nemico.
- Nessun inventario e nessun negozio: ogni arma o abilità ottenuta **sostituisce** quella precedente.
- Due pozioni di cura per tutta la durata della partita.
- Abilità passive (sempre attive) e un'abilità attiva, usata con un pulsante.
- Salvataggio automatico a inizio livello: dal menu "Inizia a giocare" riprende dall'ultimo checkpoint.

## Tecnologie

| Strumento | Uso |
|---|---|
| Java 25 | linguaggio |
| JavaFX 25 | interfaccia grafica |
| Gradle (wrapper) | build ed esecuzione: `./gradlew build` e `./gradlew run` |
| Gson | lettura e scrittura dei file JSON (salvataggio e configurazione degli sprite) |
| JUnit 6 | test automatici |

Tutte le classi sono nel package `it.unicam.cs.mpgc.rpg129873`.

## Come è fatto, a colpo d'occhio

Il progetto è diviso in livelli con responsabilità separate:

```
Vista (JavaFX)        →  disegna le schermate e raccoglie i click
      ↓
Controller            →  traduce i comandi in azioni di gioco e gestisce i checkpoint
      ↓
Regole di gioco       →  partita, livelli, eroe, nemici, ricompense (nessuna dipendenza da JavaFX)
      ↓
Persistenza           →  salvataggio del checkpoint (oggi su file JSON)
```

La regola di fondo è che **le regole di gioco non conoscono né la grafica né il salvataggio**. Per questo il gioco può essere esteso, per esempio con un'interfaccia mobile o web, senza toccare la logica.

## Indice della documentazione

| Pagina | Che cosa trovi |
|---|---|
| [[Funzionalità]] | livelli, boss, armi, abilità, pozioni, schermate |
| [[Architettura e responsabilità]] | organizzazione in package, chi fa che cosa, principi SOLID |
| [[Classi e interfacce]] | ogni classe e interfaccia con la sua responsabilità |
| [[Dati e persistenza]] | come sono organizzati i dati e come funziona il salvataggio |
| [[Estensibilità]] | come aggiungere armi, abilità, livelli, salvataggi e nuove interfacce |
| [[Test]] | che cosa è coperto dai test e come lanciarli |
| [[Scelte e limiti]] | decisioni prese e cose lasciate fuori |
| [[Uso dell'AI]] | dichiarazione dettagliata sugli strumenti di AI |
| [[Crediti]] | font, sprite e sfondi |

## Come eseguire il progetto

Le istruzioni sono nel [README del repository](https://github.com/gloriaricci/Progetto-Ricci-Modellazione#readme). Bastano due comandi:

```bash
./gradlew build
./gradlew run
```
