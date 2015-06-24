### How add support to a revision control system

It's very simple to add support to another revision control system. First of all you need to implement the interface IRepositorySystem. For better organization put your class in the package br.edu.ufba.softvis.visminer.analyzer.local. Check the javadoc and some commentaries made in the interface to understand how implement.

Second, create a new constant in the enum RepositoryType that represents the revision control system that you are giving support. The enum is located in the package br.edu.ufba.softvis.visminer.constant. Se an example below.

```
public enum RepositoryType {
    GIT(1);
// some code below
```

In the example above, is used the model NAME(ID) where both NAME and ID should be unique. The ID is the same value used in database to identifier the repository type.

The last step is add some code in the SupportedRepository class. This class is in the package  br.edu.ufba.softvis.visminer.analyzer.local. The code that need be added is very simple, it's only necessary to add one more "case" to switch block in the getRepository method, see the example below:

```
public static IRepositorySystem getRepository(String repositoryPath, RepositoryType repositoryType){
    switch(repositoryType){
        // more code
        case GIT : return new GitRepository(repositoryPath);
	default : return null;
    }	
}
```

In the example above, GitRepository is the name of the class that which implement IRepositorySystem. With these 3 steps you can add support to a new version control system.