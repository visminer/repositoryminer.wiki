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
	public void calculate(Map<File, Object> filesMap, List<Commit> commits, MetricPersistance persistence) {
		// just a example code
		SoftwareUnit softwareUnit = new SoftwareUnit();
		softwareUnit.setFullName("My project");
		softwareUnit.setName("My project");
		softwareUnit.setParentUnit(null);
		softwareUnit.setType(SoftwareUnitType.PROJECT);
		persistence.saveMetricValue(null, softwareUnit, "1");
	}
}
```

See below the explanation of each property:
* **acronym :** This is the acronym or only the short name of your metric, for example, CC could be the acronym of ciclomatic complexity.
* **description :** This is the description of your metric.
* **name :** This is the name of your metric.
* **type :** This is the type of your metric. The types are in MetricType enum.
* **uid :** This is the unique identifier of yor metric, this identifier is kept in MetricUid enum like explained above.

**3º Step**

Add your metric in the metrics mapping file, the file path is src/main/java/META-INF/metrics.xml. Set your metric as the example below:

```
<metrics>
<!--others metrics-->
<metric id="EXAMPLE">br.edu.ufba.softvis.visminer.metric.ExampleMetric</metric>
<metrics>
```

Where ``id`` is the unique name in MetricUid enum and the value of tag ``<metric>`` is the path of the class that calculate the metric.

That is it. With these only 3 steps your metric is added in VisMiner. But, now let's clarify some points.

Let's understand how metric calculation works. The VisMiner will calculate your metric for each commit (in chronological order) in each repository branch. The method "calculate" is responsible for calculate your metric. This method receives 3 parameters.

The first parameter is a map with the pair file and object(see javadoc: br.edu.ufba.visminer.model.bean). This object can be:

* **null :**  Null is setted when the VisMiner doesn't access file data(see "Files not loaded" in [Miscellaneous](https://github.com/visminer/Visminer/wiki/Miscellaneous)).
* **byte[] :** An array with file bytes is setted when the file doesn't have the extension of a source code file.
* **JavaAST :** An object representing the AST(Abstract Syntax Tree) of source code is setted when the file has extension of source code file. In this moment VisMiner only supports Java, so only .java files will have their AST created.

The map of files will change according the metric type. The metrics type are in MetricType enum. The types could be:

* **SIMPLE** These types of metrics are metrics just affects one file, for example, LOC(Lines of code). For metrics types like these the metric calculation will receive only the files modified in the commit, including the files deleted, but their object are null.

* **COMPLEX** These metrics affects many files, for example, coupling. For metrics like these the metric calculation class will receive all the files in repository state at certain commit. The file map will reflect the state of the repository in certain commit.

The second parameter is the list of all commits until the commit which are being analyzed, for example, if the VisMiner are analyzing the fifth commit this list will contain five elements, the four last commits and the fifth commit that are being analyzed at moment.

The third parameter is interface to help you to access the database without know the "ugly part". With this interface you can save the software units, access metrics values saved in database, save metrics values of software units and others.

It's necessary to save each software entity, even if you do not want to calculate the metrics over it. Keep the software unit hierarchy is important to VisMiner to generate unique ids and maintain data integrity. Don't worry about the metrics saving the same software entity, VisMiner take care of it for you, ensuring that exists only one record in database. Does not send all the software units at the same time, as a tree, for example, save one by one, saving first the parents and after the children and so on. For example, if you want save the software unit "class A", you have to save first the software unit "package A", that contains class A and so on.