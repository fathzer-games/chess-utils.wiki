This library offers components specifically allowing the implementation of chess engines.

Although is specific to chess, and is partly based on the games-core library, it is agnostic in terms of board representation or movement generators (you can use the generator of your choice).

It is therefore necessary to define bridges between movement generators and the classes of this library, which are for the most part abstract.

- Identifying pieces  
The classes in this library identify the pieces by an integer. A positive one for white pieces, a negative one for black pieces.  
Here are the values: 1-Pawn, 2-Knight, 3-Bishop, 4-Rook, 5-Queen, 6-King. 0 is reserved for empty cells

- Identifying cells
The cell are identified by positive or null integers. they are defined as if looking to the board from white. The first index (0) is square A8 and the last square (63) is H1. //TODO This means that it can be used directly for black, for white you have flip it vertically so you cant take the square XOR 56 for white

- Glue interfaces
  - Board explorer
  - Move data