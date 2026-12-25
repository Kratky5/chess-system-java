# Chess System in Java

A two-player chess game that runs in the terminal, written in Java with no external libraries.

I built this in October 2023 as a guided course project, to practice object-oriented programming.

## Features

- Full movement rules for every piece
- Check and checkmate detection
- Special moves: castling, en passant and promotion
- Highlights the possible moves of the selected piece
- Shows captured pieces, turn number and current player
- Rejects invalid moves with a clear message

## What I practiced

- Classes, inheritance, abstract classes and polymorphism
- Encapsulation, with the board layer separated from the chess rules
- Custom exceptions
- Lists, matrices and streams

## How to run

You need Java 17 or later and a terminal that supports ANSI colors, such as Git Bash.

```bash
git clone https://github.com/Kratky5/chess-system-java.git
cd chess-system-java
javac -d out $(find src -name "*.java")
java -cp out application.Program
```

Type the source square, press Enter, then type the target square. Example: `e2`, then `e4`.

## Project structure

| Package | Responsibility |
| --- | --- |
| `boardgame` | Generic board, positions and pieces |
| `chess` | Match rules, turns, check and checkmate |
| `chess.pieces` | Movement of each piece |
| `application` | Terminal interface |
