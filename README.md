# Uno

A command-line Uno game in Java where you play against bots. Written for the object-oriented programming course at Université de Lorraine (2023).

## Design

- Card rules use double dispatch, so each card type decides whether it can be played on another one without `instanceof` chains.
- A singleton factory builds the deck.
- Human and bot players share a common `Joueur` abstraction.
- Rule violations are custom exceptions.
- About 40 JUnit tests cover cards, the deck and game flow.

<p align="center">
  <img src="diagram.png" width="700" alt="UML class diagram">
</p>

## Layout

```
uno/src/cartes/    cards, deck, factory
uno/src/jeu/       game logic, players, bot, entry point (Jeu)
uno/src/erreurs/   exceptions
uno/tests/         JUnit tests
javadoc/           generated documentation
```

## Running it

Open `uno/` as the project root in your IDE and run `src.jeu.Jeu`.

## Stack

Java, JUnit 5, Javadoc, PlantUML.
