First of all, we recommend that the new code smells should be added in the **rm-core** project at package `org.repositoryminer.codesmell`. In this example we will implement the code smell Brain Class.

The first thing to do is to register your code smell id in the enum `org.repositoryminer.codesmell.CodeSmellID` and remeber that the code smell id should be unique. Below follows an example.

```java
public enum CodeSmellID { BRAIN_CLASS, BRAIN_METHOD; }
```

After created an identifier for our code smell we need to implement it. We recommend that you put your implementation class at package `org.repositoryminer.codesmell` alongside `ICodeSmell` interface. Below you can see our implementation of Brain Class.

```java
public class BrainClass implements ICodeSmell {

  private static final MetricID[] REQUIRED_METRICS = { MetricID.WMC, MetricID.TCC, MetricID.LOC };
  private static final CodeSmellID[] REQUIRED_CODESMELLS = { CodeSmellID.BRAIN_METHOD };

  private int wmcThreshold = 47;
  private float tccThreshold = 0.5f;
  private int brainMethodThreshold = 1;
  private int locThreshold = 195;

  public BrainClass() {}

  public BrainClass(int wmcThreshold, float tccThreshold, int brainMethodThreshold, int locThreshold) {
    this.wmcThreshold = wmcThreshold;
    this.tccThreshold = tccThreshold;
    this.brainMethodThreshold = brainMethodThreshold;
    this.locThreshold = locThreshold;
  }

  @Override
  public void detect(AST ast) {
    for (AbstractType type : ast.getTypes()) {
      int wmc = (Integer) type.getMetrics().get(MetricID.WMC);
      float tcc = (Float) type.getMetrics().get(MetricID.TCC);
      int loc = (Integer) type.getMetrics().get(MetricID.LOC);
      int nbm = 0;

      for (AbstractMethod method : type.getMethods())
        if (method.getCodeSmells().contains(CodeSmellID.BRAIN_METHOD))
          nbm++;

      if (detect(nbm, loc, wmc, tcc))
        type.getCodeSmells().add(CodeSmellID.BRAIN_CLASS);
    }
  }

  public boolean detect(int nbm, int loc, int wmc, float tcc) {
    boolean exp1 = nbm > brainMethodThreshold && loc >= locThreshold;
    boolean exp2 = nbm == brainMethodThreshold && loc >= (2 * locThreshold) && wmc >= (2 * wmcThreshold);
    boolean exp3 = wmc >= wmcThreshold && tcc < tccThreshold;
    return (exp1 || exp2) && exp3;
  }

  @Override
  public CodeSmellID getId() {
    return CodeSmellID.BRAIN_CLASS;
  }

  @Override
  public MetricID[] getRequiredMetrics() {
    return REQUIRED_METRICS;
  }

  @Override
  public CodeSmellID[] getRequiredCodeSmells() {
    return REQUIRED_CODESMELLS;
  }

  /*** THRESHOLDS GETTERS AND SETTERS ***/
}
```

First we need to implement the `ICodeSmell` interface, this interface defnes how you must implement your code smell. In the method `getId()` you must return the code smell identifier registered in `CodeSmellID` before.

In the method `getRequiredMetrics()` you must return an array with all the metrics identifiers that your code smell depends on. If the code smell does not need metrics to be detected then this method should return null or an empty array.

In the method `getRequiredCodeSmells` you must return an array with all the code smells identifiers that your code smell depends on. If the code smells does not needs others code smells then this method should return null or an empty array.

In the method `detect(AST ast)`is where you should implement the code smell. If a code smell exists then you should put the code smell identifier inside the AST in the correspondent element. You can access the values of metrics and detected code smells in the AST through their identifers.

The elements that we allow you to save code smells has a set called `codeSmells`, they are: **Classes** and **Methods**. Inside this set use the code smell identifier. To acess the metrics values use their identifers in the map `metrics` in the following elements: **Files**, **Classes** and **Methods**.

Other important point is, to ensure that metrics values and detected code smells will be in the AST you must return theses metrics and code smells identifiers in the methods `getRequiredMetrics` and `getRequiredCodeSmells`, respectively. To know more about the supprted metrics and code smells check the pages [Available Metrics](https://github.com/visminer/RepositoryMiner/wiki/Available-Code-Metrics) and [Available Code Smells](https://github.com/visminer/RepositoryMiner/wiki/Available-Code-Smells).

After implment the code smell we need to add it to the code smell factory. Access the class `org.repositoryminer.codesmell.CodeSmellFactory`, then add the new code smell to the switch-case in the method `getCodeSmell(CodeSmellID id)`. Check the example below.


```java
public class CodeSmellFactory {
  public static ICodeSmell getCodeSmell(CodeSmellID id) {
    switch (id) {
    case BRAIN_CLASS: return new BrainClass(); // our code smell
    case BRAIN_METHOD: return new BrainMethod();
    /*** Others code smells goes here ***/
    }
  }
}
```

That's all, after implement your code smell you can call it at RepositoryMiner class.
