First of all, we recommend that the new metrics should be added at **rm-core** project at package `org.repositoryminer.metric`. In this tutorial we will suppose that we are inside **rm_core** project. In this example we will suppose that we are implementing the metric WMC (Weighted Methods per Class) and some less important pieces of code will be removed to save space.

The first thing to do is to register your metric id in the enum `org.repositoryminer.metric.MetricID` and remember that the metric id should be unique. . Below follows an example.

```java    
public enum MetricID { NOM, CYCLO, WMC; }
```

After created an identifier for our metric we need to implement it. We recommend that you put your implementation class at package `org.repositoryminer.metric` alongside `IMetric` interface. Below you can see our implementation of WMC.

```java
public class AMW implements IMetric {

  private static final MetricID[] REQUIRED_METRICS = {MetricID.WMC, MetricID.NOM};
	
  @Override
  public void calculate(AST ast) {
    for (AbstractType type : ast.getTypes()) {
	  int wmc = (Integer) type.getMetrics().get(MetricID.WMC);
	  int nom = (Integer) type.getMetrics().get(MetricID.NOM);
	  type.getMetrics().put(MetricID.AMW, calculate(wmc, nom));
	}
  }

  public float calculate(int wmc, int nom) {
    if (nom == 0)
	  return 0l;
  return new BigDecimal(wmc * 1f / nom).setScale(2, BigDecimal.ROUND_HALF_UP).floatValue();
  }

  @Override
  public MetricID getId() {
    return MetricID.AMW;
  }

  @Override
  public MetricID[] getRequiredMetrics() {
    return REQUIRED_METRICS;
  }

}
```

Let's explain the example above. First we need to implement the `IMetric` interface, this interface defines how you must implement your metric. In the method `getId()` you must return the metric identifier registered in `MetricID` before. In the method `getRequiredMetrics()` you must return an array with all the metrics that your metric needs, for example, the WMC uses the needs CYCLO (MacCabe's Cyclomatic Complexity) and NOM (Number of Methods). If the metric does not need others to be calculated then this method should returns null or an empty array. In the method `calculate(AST ast)` is where you should implement the metric. Check more details about our Abstract Syntax Tree (AST) here