## How add a new metric

**1º Step**

Set the unique identification of your metric. You only need to create a new constant in the enum MetricUid inside the package br.edu.ufba.softvis.visminer.constant. See the example:

```
public enum MetricUid {
        // follow this template METRIC_NAME(UNIQUE_ID)
	EXAMPLE(1); // this is my example metric
// some code below
```

In ``EXAMPLE(1)`` is used the template METRIC_CODE(METRIC_ID) where METRIC_CODE and METRIC_ID should both be unique, the METRIC_ID is the value used as the id of the metric in database.

**2º Step**

Create a class that implement the interface IMetric, for organization put your metric inside the package br.edu.ufba.softvis.visminer.metric beside IMetric. See the example:

```
@MetricAnnotation(
	acronym = "EXAMPLE",
	description = "This is an example metric",
	name = "Example metric",
	type = MetricType.SIMPLE,
	uid = MetricUid.EXAMPLE		
)
public class ExampleMetric implements IMetric {
	public void calculate(Map<File, Object> filesMap, List<Commit> commits,
MetricPersistancepersistence) {
		// put your metric calculation code here
	}
}
```

**3º Step**

Add your in metric mapping file, the file path is src/main/java/META-INF/metrics.xml. Set your metric as the example below:

```
<metrics>
<!--others metrics-->
<metric id="EXAMPLE">br.edu.ufba.softvis.visminer.metric.ExampleMetric</metric>
<metrics>
```

Where ``id`` is the unique name in MetricUid enum and the value of tag ``<metric>`` is the path of the class that calculate the metric.

That is it. With these only 3 steps your metric is added in VisMiner. But, now let's clarify some points.