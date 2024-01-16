This library contains abstract JUnit5 test classes.

To be able to use them, you should first add JUnit 5 dependency to your project's pom.xml.  
```xml
<dependency>
 <groupId>org.junit.jupiter</groupId>
  <artifactId>junit-jupiter</artifactId>
  <version>5.7.2</version>
  <scope>test</scope>
</dependency>
```

Then, subclass the provided classes and implement their abstract methods.  
Do not forget to respect JUnit test class naming conventions in order to have your test class executed.

Here are the detailed test class documentation:
- [AbstractBoardExplorerBuilderTest](AbstractBoardExplorerBuilderTest)
- [AbstractMoveDataTest](AbstractMoveDataTest)