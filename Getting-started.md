Select one option to use VisMiner:

* Download the [VisMiner API](https://drive.google.com/file/d/0B3ZpukPc9iTVSkRxdmZCN0FNeVk/view?usp=sharing) and the [VisMiner Dependencies](https://drive.google.com/file/d/0B3ZpukPc9iTVSjFRSDBfTlFUa2s/view?usp=sharing)
* Download the [project](https://github.com/visminer/Visminer) and include it as dependency of your project. ([See here how to do this in Eclipse](http://codyburleson.com/2013/05/21/automatically-build-and-include-one-eclipse-project-into-another/))

### Set up

* See [Prerequisites](https://github.com/visminer/Visminer/wiki/Prerequisites) to check if you have the necessary.
* Create a Java project and include all downloaded jar files as dependencies. Since VisMiner Dependencies are packed, unpack them add the jar files to your project.
* Create a database. In the example, we use a database called "visminer".
* Add the jdbc driver to your selected database as dependency on your Java project.

### How to configure the database access

In this example, we will configure a MySQL database access. Obs. Check the respective values of `driver` and `url`  fields for others databases.

**1º Option: Using .properties file**

Into your project, create a .properties extension file, and give the name you want. In this example, we use the file `config.properties`. Check the example below:

```properties
1 #The file name is config.properties
2 jdbc.driver=com.mysql.jdbc.Driver
3 jdbc.url=jdbc:mysql://localhost/visminer
4 jdbc.user=root
5 jdbc.password=1234
6 jdbc.tables.generation=drop-and-create-tables
7 jdbc.logging=off
```

Change the `user` and `password` fields according to your credentials. 

Create a new java class and use this code:

```java
1 import br.edu.ufba.softvis.visminer.main.VisMiner;
2
3 public static void main(String[] args) {
4     VisMiner visminer = new VisMiner();
5     visminer.setDBConfig("config.properties");
6 }
```

As parameter of `visminer.setDBConfig`, we need to pass the path of the properties file we created early.

To verify if VisMiner is working properly, run the java class you have created. After that, several tables should be created in you database.

**2º Option: Using java code**

Create a new java class and use the code below:

```java
1  import br.edu.ufba.softvis.visminer.main.VisMiner;
2  import br.edu.ufba.softvis.visminer.config.DBConfig;
3
4  public static void main(String[] args) {
5      VisMiner visminer = new VisMiner();
6      DBConfig dbConfig = new DBConfig();
7      dbConfig.setDriver("com.mysql.jdbc.Driver");
8      dbConfig.setUrl("jdbc:mysql://localhost/visminer");
9      dbConfig.setUser("root");
10     dbConfig.setPassword("1234");
11     dbConfig.setGeneration("drop-and-create-tables");
12     dbConfig.setLogging("off");
13     visminer.setDBConfig(dbConfig);
14 }
```

Fields like `driver` and `password` are self explanatory, but check in [Miscellaneous](https://github.com/visminer/Visminer/wiki/Miscellaneous) "Database configuration" if you need more information.

The method `visminer.setDBConfig` should be called just once, while your application is running. VisMiner will keep in memory the information and will manage database connections.

### How to analyse a repository

Create Java class and use the code below:

```java
1  import java.util.ArrayList;
2  import java.util.List;
3
4  import br.edu.ufba.softvis.visminer.constant.RepositoryType;
5  import br.edu.ufba.softvis.visminer.constant.WebRepositoryType;
6  import br.edu.ufba.softvis.visminer.main.VisMiner;
7  import br.edu.ufba.softvis.visminer.model.business.Repository;
8  import br.edu.ufba.softvis.visminer.constant.MetricUid;
9
10  public static void main(String[] args) {
11  
12     VisMiner visminer = new VisMiner();
13     visminer.setDBConfig("config.properties");
14		
15     Repository repository = new Repository();
16     repository.setDescription("VisMiner Repository");
17     repository.setName("visminer");
18     repository.setPath("/home/dev/git/Visminer");
19     repository.setRemoteUrl("https://github.com/visminer/Visminer");
20     repository.setServiceType(WebRepositoryType.GITHUB);
21     repository.setType(RepositoryType.GIT);
22
23     List<MetricUid> metrics = new ArrayList<MetricUid>();
24     metrics.add(MetricUid.EXAMPLE);
25
26     visminer.persistRepository(repository, metrics);
27 }
```
=>  from this point on, UNDER REVIEW.....

`Repository` class and all the others classes that represent repository elements, like commits, committers, issues and others have to be imported from the package `br.edu.ufba.softvis.visminer.model.business`.

The analysis consists in extract information about repository, like committers and their commits, committed files in each commit and so on.

Between lines 5 and 11 we are setting the repository information. All the lines are very clear, but let's look some points. In line 11 we tell what is the revision control system and in line 10 we set the web-based repository hosting service. The lines 9 and 10 are optional.

In line 13 and 14 we configure which metrics we want to calculate. And in line 16 we start the repository analysis, if you want to analyse the repository without calculating any metric just pass the second parameter of `visminer.persistRepository` as `null`.

### How to update a analysed repository

Create a java class and use the code below:

```java
1 public static void main(String[] args) {
2    VisMiner visminer = new VisMiner();
3    visminer.setDBConfig("config.properties");
4		
5    List<MetricUid> metrics = new ArrayList<MetricUid>();
6    metrics.add(MetricUid.EXAMPLE);
7	
8    visminer.refreshRepository("/home/user/git/Visminer", metrics);
9 }
```

The first parameter of `visminer.refreshRepository` is the path of the repository.

If you want reanalyze the repository without calculating any metric just pass the second parameter of `visminer.refreshRepository` as `null`.

The reanalysis is incremental, in other words, the VisMiner will only verify what is new(commits, committers and others) and add these new informations in database.

About the metrics, the metrics passed as parameter will be only calculated for the new commits, so, make sure that metrics are metrics already calculated.

### How to recalculate the metrics

Create a java class and use the code below.

```java
1 public static void main(String[] args) {
2     VisMiner visminer = new VisMiner();
3     visminer.setDBConfig("config.properties");
4		
5     List<MetricUid> metrics = new ArrayList<MetricUid>();
6     metrics.add(MetricUid.EXAMPLE);
7		
8     visminer.calculateMetrics("/home/felipe/git/Visminer", metrics);
9 }
```

Suppose you want calculate a new metric does not calculated before or just recalculate a metric. You need to use the code above, the repository will not be analyzed again, this function will save or update the values of metrics passed as parameter in database.

### How to synchronize with remote repository

Create a java class and use the code below

```java
1 public static void main(String[] args) {
2     VisMiner visminer = new VisMiner();
3     visminer.setDBConfig("config.properties");
4     visminer.connectWithWebRepository("user", "password", "/home/user/git/Visminer");
5 }
```

The method `visminer.connectWithWebRepository` will connect with the remote repository trailer the repository and extract informations about issues and milestones.

### How to retrieve the data

Create a java class and use the code below.

```java
1 public static void main(String[] args) {
2     VisMiner visminer = new VisMiner();
3     visminer.setDBConfig("config.properties");
4     VisMinerRetriever retriever = new VisMinerRetriever();
5     Repository repository = retriever.findRepository("/home/user/git/Visminer");
6 }
```

The class `VisMinerRetriever` is responsible for give you the informations processed by VisMiner. In this example in line 5, we are getting the repository analyzed before by VisMiner, the `repository` object going to permit you navigate through the repository and access its data. Check the javadoc to see the others methods.