First of all, we recommend that the new parser should be added in the **rm-core** project at package `org.repositoryminer.parser`. Here we will show how you should implement your parser. Because the complexity and size of required code we will not show a real parser implementation. For a real example check our source code.

The first thing to do is register your parser identifier in the enum `org.repositoryminer.parser.Language`. Below follows an example.

```java
public enum Language { JAVA; }
```

After created an identifier for our parser we need to implement it. We recommend that you put your implementation class at package `org.repositoryminer.parser` alongside `IParser` interface. Below you can see an example implementation.

```java
public class JavaParser implements IParser {
  @Override
  public boolean accept(String filepath) {
    return filepath.endsWith(".java");
  }

  @Override
  public Language getLanguage() {
    return Language.JAVA;
  }

  @Override
  public void scanRepository(String repositoryPath) {
    // DOING SOMETHING HERE
  }

  @Override
  public AST generate(String filename, String source) {
    // DOING SOMETHING HERE
  }
}
```
In the method `getLanguage()` you should return the parser identifer registered before. The method `accept(String filepath)` is used by your parser to say if the file is accepted or not. If necessary you can actually access the file content or do any checking accessing the file through its path in the file system. If your parser can deal with the file return `true` or `false` otherwise.

In the method `scanRepository(String repositoryPath)` ou have the chance to perform any work before the parser starts to deal with the files. This method is executed on per revision (e.g. commit). For each revision the repository snapshot is changed to it, so you can access the repository state at that point and do something that will improve the parsing process. For example, in our java parser this method is used to find all the source folders that existis in the revision, this improve the parsing process in java projects. If your parser does not need nothing like that you can just leave this method with no code.

The method `generate(String filename, String source)` is responsible for parsing the source code. As parameters you will recieve the file name and its content. After processing the source code this method should return our abstract syntax tree that will be used in other steps, like calculating code metrics and detecting code smells.
