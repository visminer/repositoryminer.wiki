## Files not loaded

The VisMiner is not going to analyze some files, the main reason is because these files are too heavy and not contribute for metrics calculation. The files with these extensions will not be loaded:

* jar
* mwb
* bak
* jpg
* jpeg
* png
		
## Database configuration

Let's understand some fields in database configuration process. But first we will relate .properties configuration with java code configuration. 

```
jdbc.driver = DBConfig.setDriver()
jdbc.user = DBConfig.setUser()
jdbc.password = DBConfig.setPassword()
jdbc.url = DBConfig.setUrl()
jdbc.tables.generation = DBConfig.setGeneration()
jdbc.logging = DBConfig.setLogging()
```

`jdbc.driver, jdbc.user, jdbc.password, jdbc.url` these fields rescpectivily represents the jdbc driver class, database user, database password and database url.

The `jdbc.tables.generation` field represents the ddl(database definition lenguage) generation strategy, see [DDL generation strategies](http://www.eclipse.org/eclipselink/documentation/2.4/jpa/extensions/p_ddl_generation.htm) for more informations.

The `jdbc.tables.logging` field represents the log level, see [Log levels](https://wiki.eclipse.org/EclipseLink/Examples/JPA/Logging#Log_Levels) for more informations.