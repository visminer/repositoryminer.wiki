## How add a new metric

**1º Step**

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
	public void calculate(Map<File, Object> filesMap, List<Commit> commits, MetricPersistance persistence) {
		// put your metric calculation code here
	}
}
```