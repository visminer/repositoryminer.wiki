### Requirements
1. MySQL database installed
2. Git installed, download git [here](http://git-scm.com/downloads)
3. JRE 1.6 or superior installed

### How to install
This tutorial teachs you how to install Visminer in simple steps.

**Step 1:** Visminer is maintained in GitHub, download or clone our repository in [https://github.com/visminer/Visminer](https://github.com/visminer/Visminer).

**Step 2:** You need to configure the MySql database. 
* First of all, create a database with your preferred name (we suggest Visminer, off course!).
* Then, create a Map<String, String> and put, as keys, the constants of org.eclipse.persistence.config.PersistenceUnitProperties class. We use JPA and EclipseLink implementation. We decided to work in this way to have a light database configuration. The configuration values and their supported values can be found [here](https://www.eclipse.org/eclipselink/api/2.0/org/eclipse/persistence/config/PersistenceUnitProperties.html). 
* Below an example how to configure.

````java
Map<String, String> props = new HashMap<String, String>();
props.put(PersistenceUnitProperties.JDBC_DRIVER, "com.mysql.jdbc.Driver");
props.put(PersistenceUnitProperties.JDBC_URL, "jdbc:mysql://localhost/visminer");
props.put(PersistenceUnitProperties.JDBC_USER, "root");
props.put(PersistenceUnitProperties.JDBC_PASSWORD, "1234");
props.put(PersistenceUnitProperties.DDL_GENERATION, "create-tables");
````

In the example above, we have already created a database called visminer. From second to the fifth lines we have respectively: JDBC specification, database URL, database user and database password. The last line is an option used to create the tables automatically. If the tables already exists nothing will happen.

* In Visminer project, there is an example class called [Main.java] (https://github.com/visminer/Visminer/blob/master/VisMiner/src/Main.java) on default package that has an example using the Map.

**Step 3:** Create a VisMiner object like this:

````java
Map<Integer, String> api_cfg_local = new HashMap<Integer, String>(3);
api_cfg_local.put(VisMiner.LOCAL_REPOSITORY_PATH,"/path to git repository/.git");
api_cfg_local.put(VisMiner.LOCAL_REPOSITORY_NAME, "repository name");
api_cfg_local.put(VisMiner.LOCAL_REPOSITORY_OWNER, "repository owner");
/*
* To Work with GitHub Milestones and issues 
* you need to setup the "api_cfg_remote" parameters. 
* However, this is optional. So, the next parameters are not mandatory. 
* All parameters of "api_cfg_remote" can be set to null 
* or just let them unset.
*/
Map<Integer, Object> api_cfg_remote = new HashMap<Integer, Object>(3);
api_cfg_remote.put(VisMiner.REMOTE_REPOSITORY_LOGIN, "remote repository user");
api_cfg_remote.put(VisMiner.REMOTE_REPOSITORY_PASSWORD, "remote repository password");
/*
* Object that implements the GitHub interface Connection. 
* This object is some GitHub remote repository.
*/
api_cfg_remote.put(VisMiner.REMOTE_REPOSITORY_GIT, new GitHub());		
VisMiner visMiner = new VisMiner(props, api_cfg_local, api_cfg_remote);
````
Observation: repository name and repository owner are used like unique key to identify a repository, so the same repository with name and owner different will be considered other repository in visminer database.

Now your repository will be analyzed and the data saved in your local database. This object will give you a lot of information about your repository, for example:

````java
System.out.println("My repository is " + visMiner.getRepository().getName());

for(Committer c : visMiner.getCommitters())
   System.out.println("Hi my name is "+c.getName());
````
Check the [documentation](#) for more information.

### Troubleshoot

If you have problem executing VisMiner, verify if git is integrated with your system command line interface (CLI). To verify this, access the CLI and type "git", you must see something like this

![CLI screen](http://blog.caelum.com.br/wp-content/uploads/2012/01/instalacao-linux-2.png)

If a screen like above does not appear, it means that git is not integrated with CLI. Check how to integrate for each operating system.

**Windows**

Install git normally, but in the "Adjusting your PATH environment" screen select the second option, see the image below:

![git installation in windows](http://wiki.team-mediaportal.com/@api/deki/files/3808/=Git_Setup_-_Run_from_Windows_Command_Prompt.PNG)

**MacOS**

You can install git normally. After install git download git in the official site [(Click here to download)](http://git-scm.com/downloads)(you will need download it if you installed git by homebrew). Open the package and you see this.

![git package](http://ykyuen.files.wordpress.com/2011/06/mac_install_git_osx_1.png)

Copy the file "setup git PATH for non-terminal programs.sh" to another place, for example "home" folder and execute this command `sudo bash /home/setup git PATH for non-terminal programs.sh` and logoff.
For last, install the XCode [(Click here to download)](https://itunes.apple.com/br/app/xcode/id497799835?mt=12), after this logof again. 

**Linux**

In Linux platform we didn't find any problem, so just install git on your Linux distribution normally. 