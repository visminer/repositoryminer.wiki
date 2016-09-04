This wikipage has the purpose of laying down the ground rules for providing code commenting to Repository Miner and Visminer projects.

As you comment your code, please, make sure that:

1. You will comment your code in english. Comments must be thorough, as to provide information about what you have done. We aim at enabling collaborative work, so fully detailed comments about your work is highly welcomed;

2. You are going to use the `<h1></h1>` tags to enclose a general description of the purpose of the class. The description will be your top comment line. Here's an example:

   ` <h1>IProgressListener is a mining progress monitoring interface</h1>`

3. After providing a general description, you will rather fill in the details on "**WHY**" you have created the code instead of just simply providing a textual explanation of "**HOW**" your code works;

4. You will use the paragraph tag, `<p>`, between two paragraphs;

5. When needed you will link parts of a comment to other code unities. This can be done by using the `@link` macro. Here's an example:

    `Listeners can be injected through {@link `
    `org.repositoryminer.mining.RepositoryMiner#setProgressListener(IProgressListener)}`

    In this case, the comment line will be linked to the method, setProgressListener, located in the       RepositoryMiner class. After JavaDoc is generated a URI link will be made available to allow navigation to the targeted method.  

6. You will **NOT** use the `@author` macro. Since we encourage collaborative development, several developers are expected to modify your code after you have created it. As collaborative coding escalates It will not make sense to point out only one developer as the author of particular code artifacts; 

7. You will provide a `@since` macro if you are sure about the date that a certain artifact was created. The use of the `@since` macro is **NOT** mandatory;

8. You will write datetimes in north-american format: yyyy-MM-dd hh:mm:ss. That is the case, for instance, with any datetime following the `@since` macro;

9. You will **NOT** use the `@version` macro. We will preferably control code versioning using GITHUB's tagging tools;

10. You will use the `@see` macro to link classes/methods to their extended/implemented/overriden versions, provided that the comments in the supper class/method suffice to the understanding of the rewritten class/method;

11. You will use the `<ul><li><li></ul>` tags to add lists (and items) to your comments. For instance:

    `<ul><li>Mandatory parameters...<li>Optional parameters...</ul>`

12. You will **NOT** comment getter/setter methods unless they play vital roles within the context of a given class/method.   