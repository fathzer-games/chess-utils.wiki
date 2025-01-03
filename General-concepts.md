This library offers components specifically allowing the implementation of chess engines.

Although is specific to chess, and is partly based on the games-core library, it is agnostic in terms of board representation or movement generators (you can use the generator of your choice).

It is therefore necessary to define bridges between movement generators and the classes of this library, which are for the most part abstract.

## Identifying pieces  
The classes in this library identify the pieces by an integer.  
A positive one for white pieces, a negative one for black pieces.  
Here are the values: 1-Pawn, 2-Knight, 3-Bishop, 4-Rook, 5-Queen, 6-King. 0 is reserved for empty cells

## Identifying cells
The cells are identified by positive or null integers. They are defined as if looking to the board from white. On a standard 8x8 chess board, the first index (0) is square A8 and the last index (63) is H1.

## Glue interfaces  
The following interfaces should be implemented by the user of this library. They are glue between the bard representation library you choose and the classes of this library.
  - Board explorer: A piece iterator that allows to browse a chess board, getting every pieces and their positions.
  - Board explorer builder: A class that builds a board explorer from the native board representation of your choice.
  - Move data: A class that extracts data from the native move representation of your choice (Typically the piece that moves, which cell it starts from and where it arrives. Which piece it captures, is it a promotion, etc...).