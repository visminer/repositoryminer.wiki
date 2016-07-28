This wikipage has the purpose of laying down the ground rules for providing code commenting to Repository Miner and Visminer Dashboard projects.

As you comment your code, please, make sure that:

1. You will comment your code in english;

2. You are going to use the `<h1></h1>` tags to enclose a general description of the purpose of the class. The description will be your top comment line. Here's an example:

   ` <h1>IProgressListener is a mining progress monitoring interface</h1>`

3. After providing a general description, you will rather fill in the details on "**WHY**" you have created the code instead of just simply providing a textual explanation of "**HOW**" your code works;

4. You will use the paragraph tag, `<p>`, between two paragraphs;

5. When needed you will link parts of a comment to other code unities. This can be done by using the `@link` macro. Here's an example:

    `Listeners can be injected through {@link `
    `org.repositoryminer.mining.RepositoryMiner#setProgressListener(IProgressListener)}`

    In this case, the comment line will be linked to the method, setProgressListener, located in the       RepositoryMiner class. After JavaDoc is generated a URI link will be made available to allow navigation to the targeted method.  

6. You will **NOT** use the `@author` macro. Since we encourage collaborative development, several developers are expected to modify your code after you have created it. As collaborative coding escalates It will not make sense to point out only one developer as the author of any particular code artifact; 

7. You will provide a `@since` macro if you are sure about the date that a certain artifact was created. However, this is not mandatory;

8. You will **NOT** use the `@version` macro. We will preferably control code versions using GITHUB's tagging tools;


