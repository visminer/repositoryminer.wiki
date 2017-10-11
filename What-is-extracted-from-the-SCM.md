Here you will find more informations about the data extracted from a SCM. Currently these data are extracted by the **rm-core** project.

### Contributors

Contributors are committers or authors that had contributed to the repository.

* **Name**;
* **Email**;

***

### Reference

A ref is an indirect way of referring to a commit. You can think of it as a user-friendly alias for a commit hash. This is Git’s internal mechanism of representing branches and tags.

* **Name**;
* **Path:** refers to the complete reference name used by the SCM to avoid ambiguity (e.g. refs/heads/master)
* **Type:** refers to the reference type (e.g. tag or branch);
* **Commits:** refers to the list of all commits identifier associated with the reference;

***

### Commits

Stores the current contents of the index in a new commit along with a log message from the user describing the changes.

* **Identifier:** refers to the unique identifier used by the SCM, (e.g. Git call it Name);
* **Message**;
* **Authored Date**;
* **Commit Date**;
* **Parents:** refers to the antecesors commits. Due the Git structure commits like a graph, a commit can have one or more parents. A commit normally has one parent, when a commit has more than one parent it the means that is a merge commit. Root commits generally has no parents.
* **Author:** refers to the author signature (name and email);
* **Committer:** refers to  the committer signature (name and email);
* **Changes:** refers to the changes made in this commit compared to your parent. Where each modified file is represented by a Change. If the commit was originated by a merge then changes are not considered (Check below for more details).

#### Changes

Describes the changes made in a new commit.

* **File Path:** refers to the file path in the current commit;
* **Old File Path:** refers to the file path before the modification, this field is setted when the modification performed was a copy, delete or move;
* **Lines Added:** refers to the number of lines added in the modification, this only applies for text files;
* **Lines Removed:** refers to the number of lines removed in the modification, this only applies for text files;
* **Type:** refers to the type of modification performed in the file, they are: Add, Copy, Modify, Move and Delete;
