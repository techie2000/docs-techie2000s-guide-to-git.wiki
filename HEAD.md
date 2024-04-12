In Git, the `HEAD` is the most recent commit on the checked out branch.

## What is a Detached HEAD in Git?

A `detached HEAD` is a `HEAD` pointer to a specific commit rather than the most recent commit;

### `git checkout` 

* The `git checkout` command can be used to checkout a specific commit into the working directory using its commit ID. This can be useful if you want to view the state of your project files in a previous commit:
`git checkout 53a3fd2`