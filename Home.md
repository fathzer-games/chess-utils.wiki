Welcome to the chess-utils wiki!

This project provides Chess bot developers with some general utilities (Move comparator, basic evaluators, etc...) to implement a Java chess engine.

Basically, to implement a chess engine, one needs the following:
- A move generator: A class that is able to manage the chess board, make/unmake a move, find the list of (pseudo-)legal moves.
 You can find a lot on the Internet (example: [chesslib](https://github.com/bhlangonijr/chesslib)).
- An implementation of search algorithm, for instance a tree search algorithm like Negamax.
[games-core](https://github.com/fathzer-games/games-core) provides you with a generic game engine library. As it is not dedicated to a particular game, it does not contain any things like evaluation functions. Many classes of this library are designed to work with [games-core](https://github.com/fathzer-games/games-core).
- An evaluation function (A function that gives a score to a chess position), an a priori comparator of moves (usually, move generators does not sort moves, but sorting improves a lot tree search), and some other little things (example: An estimation of how many moves it remains before the end game, to implement a time management strategy).  
**This library provides you with some of these building blocks.**

- Optionally, you will need to:
  - Manage some game output, for instance in the PGN format. PGN builder and parser are not yet available, but see [here](https://github.com/fathzer-games/chess-utils/wiki/SAN-Converter) to learn how this library can help you generate [SAN](https://en.wikipedia.org/wiki/Algebraic_notation_(chess)) move representation.
  - Implement a communication protocol between your engine and a chess user interface.  
 The [jchess-uci library](https://github.com/fathzer-games/jchess-uci) will help you to implement [UCI communication protocol](https://en.wikipedia.org/wiki/Universal_Chess_Interface).
  - Test your move generator. The [chess-test-utils library](https://github.com/fathzer-games/chess-test-utils) will help you to perform extensive tests with minimal efforts. 