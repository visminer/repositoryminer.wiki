Select one option to use VisMiner:

* Download the API (download)
* Download the project and include as dependency ([Eclipse tutorial](http://codyburleson.com/2013/05/21/automatically-build-and-include-one-eclipse-project-into-another/))

### Preparations

Create a Java project and include VisMiner as dependency. See [Prerequisites](https://github.com/visminer/Visminer/wiki/Prerequisites) to check if you have the necessary.

### How configure database access

In this example we will configure a MySQL database access.

**1º Option: Using .properties file**

Into your project create a .properties extension, give the name you want, in this example We will use the file `config.properties`. Check the example below:

```properties
1 #The file name is config.properties
2 jdbc.driver=com.mysql.jdbc.Driver
3 jdbc.url=jdbc:mysql://localhost/visminer
4 jdbc.user=root
5 jdbc.password=1234
6 jdbc.tables.generation=drop-and-create-tables
7 jdbc.logging=off
```

Create a new java class and use this code:

```java
1 public static void main(String[] args) {
2     VisMiner visminer = new VisMiner();
3     visminer.setDBConfig("config.properties");
4 }
```

As parameter of `visminer.setDBConfig` we need to pass the path of the properties file we create early.

**2º Option: Using java code**

Create a new java class and use the code below:

```java
1 public static void main(String[] args) {
2     DBConfig dbConfig = new DBConfig();
3     dbConfig.setDriver("com.mysql.jdbc.Driver");
4     dbConfig.setUrl("jdbc:mysql://localhost/visminer");
5     dbConfig.setUser("root");
6     dbConfig.setPassword("1234");
7     dbConfig.setGeneration("drop-and-create-tables");
8     dbConfig.setLogging("off");
9     visminer.setDBConfig(dbConfig);
10 }
```

### How analyze a repository

Create Java class and use the code below:

```java
1  public static void main(String[] args) {
2     VisMiner visminer = new VisMiner();
3     visminer.setDBConfig("config.properties");
4		
5     Repository repository = new Repository();
6     repository.setDescription("VisMiner Repository");
7     repository.setName("visminer");
8     repository.setPath("/home/dev/git/Visminer");
9     repository.setRemoteUrl("https://github.com/visminer/Visminer");
10    repository.setServiceType(WebRepositoryType.GITHUB);
11    repository.setType(RepositoryType.GIT);
12
13    List<MetricUid> metrics = new ArrayList<MetricUid>();
14    metrics.add(MetricUid.EXAMPLE);
15
16    visminer.persistRepository(repository, metrics);
17 }
```

Between lines 5 and 11 we are setting the repository information. All the lines are very clear, but let's look some points. In line 11 we tell what is the revision control system and in line 10 we set the web-based repository hosting service. The lines 9 and 10 are optional.

In line 13 and 14 we configure which metrics we want to calculate. And in line 16 we start the repository analysis, if you want analyze the repository without calculating any metric just pass the second parameter of `visminer.persistRepository` as `null`.

### How to update a repository analysis

Create a java class and use the code below:

```java
1 public static void main(String[] args) {
2    VisMiner visminer = new VisMiner();
3    visminer.setDBConfig("config.properties");
4		
5    List<MetricUid> metrics = new ArrayList<MetricUid>();
6    metrics.add(MetricUid.LOC);
7	
8    visminer.refreshRepository("/home/felipe/git/Visminer", metrics);
9 }
```