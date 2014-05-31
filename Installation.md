### Requirements
1. MySQL database installed
2. Git installed, download git [here](http://git-scm.com/downloads)
3. JRE 1.6 or superior installed

### How to install
This tutorial will teach you how to install Visminer in simple steps.

**Step 1:** Visminer is maintained in Github, download or clone our repository in [https://github.com/visminer/Visminer](https://github.com/visminer/Visminer).

**Step 2:** You need to configure the MySql database. 
* First of all, create a database with your prefered name (we suggest Visminer, off course!).
* Then, create a Map<String, String> and put as keys the constants of org.eclipse.persistence.config.PersistenceUnitProperties class. We use JPA and EclipseLink implementation, so we decided to work in this way to have a light database configuration. The configuration values and their supported values can be found [here](https://www.eclipse.org/eclipselink/api/2.0/org/eclipse/persistence/config/PersistenceUnitProperties.html). 
* Below an example how to configure.

````java
Map<String, String> props = new HashMap<String, String>();
props.put(PersistenceUnitProperties.JDBC_DRIVER, "com.mysql.jdbc.Driver");
props.put(PersistenceUnitProperties.JDBC_URL, "jdbc:mysql://localhost/visminer");
props.put(PersistenceUnitProperties.JDBC_USER, "root");
props.put(PersistenceUnitProperties.JDBC_PASSWORD, "1234");
props.put(PersistenceUnitProperties.DDL_GENERATION, "create-tables");
````

In the example above, we have already created a database called visminer. From second to the fifth lines we have respectively JDBC specification, database URL, database user and database password. The last line will make the tables be created automatically, if the tables already exists nothing is going to happen.

* In Visminer project, there is a class called [Main.java] (https://github.com/visminer/Visminer/blob/master/VisMiner/src/Main.java) on default package that has an example of the use of the Map.

**Step 3:** Create a VisMiner object like this:

````java
//ownerRepository = "login of the owner of a specified repository GitHub";
//nameRepository = "name of this specified repository"; 

VisMiner visMiner = new VisMiner(props, "put here the path to your local git repository/.git", ownerRepository, nameRepository);
````

Now your repository will be analyzed and the data saved in your local database. This object will give to you a lot of information about your repository, for example:

````java
System.out.println("My repository is " + visMiner.getRepository().getName());

for(Committer c : visMiner.getCommitters())
   System.out.println("Hi my name is "+c.getName());
````
Check the [documentation](#) for more information.