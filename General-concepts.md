This library offers components specifically allowing the implementation of chess engines.

Although is specific to chess, and is partly based on the games-core library, it is agnostic in terms of movement generators (you can use the generator of your choice).

It is therefore necessary to define bridges between movement generators and the classes of this library, which are for the most part abstract.

//TODO
- Identifying pieces
- Identifying cells
- Glue interfaces
  - Board explorer
  - Move data