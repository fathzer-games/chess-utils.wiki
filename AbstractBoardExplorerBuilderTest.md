Once you have implemented a BoardExplorerBuilder, this class allows you to test it with a very few lines of codes.

Let say your BoardExplorerBuilder is named *MyExplorerBuilder*, and your MoveGenerator is named *MyMoveGenerator*.

You first have to implement a method, that probably will be reused in other tests, to convert a [FEN](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation) representation of a chess board to an instance of *MyMoveGenerator*.
Let say this method is *FENUtils#from(String)*.

The following code will allow you to test your MyExplorerBuilder class:  
```java
import com.fathzer.chess.utils.test.AbstractBoardExplorerBuilderTest;

class MyBoardExplorerTest extends AbstractBoardExplorerBuilderTest<MyMoveGenerator> {
	@Override
	protected BoardExplorerBuilder<MyMoveGenerator> getBuilder() {
		return MyExplorerBuilder() {};
	}
	protected MyMoveGenerator toBoard(String fen) {
		return FENUtils.from(fen);
	}
}

```
