This tutorial will show you how add a new metric in Visminer. Let's start.

<h3>1º STEP</h3>
Find the enum Metric, it's in the package org.visminer.constants. First create a new constant, for example:

(({MY_NEW_METRIC(ID)}))

MY_NEW_METRIC represents the acronym of your metric like LOC(Lines of Code) and ID represents a integer that will be the identifier of your metric and must be unique, so check the identifiers already in use and create a new, for example:

(({FAN_IN(6)}))

### **2º STEP**
In the enum Metric find the method `public String getDescription()` then add return text of your metric in the switch. For example:

(({public String getDescription(){}))
    (({switch(this){}))
    (({//others metrics are here}))
    (({case FAN_IN: return "FAN IN"; //this is my new metric}))
    (({}}))
(({}}))

This method is used to return a little description about your metric.

### **3º STEP**
It's time to implement our metric. Create a new class that implement the interface IMetric, is recommended to put your class in the package org.visminer.metric. Let's implement our fan in metric.

(({public class FAN_IN_Metric implements IMetric{}))
    (({private int fanInTotal = 0;// this propriety was create by me to accumulate fan in of all classes}))

    (({public Metrics getId(){}))
        (({return Metrics.FAN_IN;//return the constant created in the first step}))
    (({}}))

    (({public int getAccumulatedValue(){}))
        (({return fanInTotal; /*It's useful to accumulate the metrics value of your classes,}))
        (({for example the LOC of all classes in your project*/}))
    (({}}))

    (({public int calculate(DetailAST ast){}))
       (({int fanIn = 0;}))
       (({/*my logic to calculate fan in metric using an AST created using a class and put the value in }))
       (({variable fanIn*/}))
       (({fanInTotal += fanIn;}))
       (({return fanIn; //return the value caculated above}))
    (({}}))
(({}}))

### **4º STEP**
Finally the last step. Now you will need register your class, find the class SupportedMetrics in the package org.visminer.metric. Look the example:

`public class SupportedMetrics {
	public static List<IMetric> codeMetrics(){
             List<IMetric> metrics = new ArrayList<IMetric>();
             //others metrics
             metrics.add(new FAN_IN_Metric());//my new netric
             return metrics;	
      }
      public static List<IMetric> projectMetrics(){
             List<IMetric> metrics = new ArrayList<IMetric>();
             //others metrics
             metrics.add(new FAN_IN_Metric());//my new netric
             return metrics;
      }
}`

In the method `codeMetrics()` we have metrics that will be calculated class by class and saved automatically in database. In method `projectMetrics()` we have metrics that will be calculated for all classes in project and the result saved in database. Don't worry if you only put your class in `codeMetrics` or `projectMetrics`, the main difference between then is that the first is going to be calculated and saved in database nth times, portraying the state of each class, and the second will be calculated nth times and the result of each calculation is going to be accumulated, so this accumulation will be saved only one time.