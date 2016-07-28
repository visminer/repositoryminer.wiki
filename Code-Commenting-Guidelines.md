This wikipage has the purpose of laying down the ground rules for providing code commenting to Repository Miner and Visminer Dashboard projects.

As you comment your code, please, make sure that:

1. You will comment your code in english;

2. Your comments will be thorough on "**WHY**" you have created a particular code. This meaning, you will **NOT** just simply provide a textual explanation/representation of "**HOW**" your code works;

5. When needed you will link parts of a comment to other code unities. This can be done by using the @link macro. Here's an example:

    `Listeners can be injected through {@link `
    `org.repositoryminer.mining.RepositoryMiner#setProgressListener(IProgressListener)}`

The comment line will be linked to the method, setProgressListener, of the RepositoryMiner class. After JavaDoc is generated a URI link will be available to allow navigation to the method.  

6. You wil **NOT** use the @author macro, since we target for collaborative coding and in spite of being you the actual author of a specific 



