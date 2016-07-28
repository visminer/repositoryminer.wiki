This wikipage has the purpose of laying down the ground rules for providing code commenting to Repository Miner and Visminer Dashboard projects.

As you comment your code, please, make sure that:

1. You will comment your code in english;

2. You are going to use the `<h1></h1>` tags to enclose a general description of the purpose of the class. The description will be your top comment line. Here's an example:

   ` <h1>IProgressListener is a mining progress monitoring interface</h1>`

3. After providing a general description, you will fill in the details on "**WHY**" you have created the code. This meaning, you will **NOT** just simply provide a textual explanation of "**HOW**" your code works;

4. You will use the paragraph tag, `<p>`, between two paragraphs. Here's an example:

`it is important to provide a general contract for`
`listeners.`
`<p>`
`Front-end applications can implement the listener to meet specific monitoring`

5. When needed you will link parts of a comment to other code unities. This can be done by using the @link macro. Here's an example:

    `Listeners can be injected through {@link `
    `org.repositoryminer.mining.RepositoryMiner#setProgressListener(IProgressListener)}`

In this case, that particular comment line will be linked to the method, setProgressListener, located in the RepositoryMiner class. After JavaDoc is generated a URI link will be available to allow navigation to the targeted method.  

6. You wil **NOT** use the @author macro, since we target for collaborative coding and in spite of being you the actual author of a specific 



