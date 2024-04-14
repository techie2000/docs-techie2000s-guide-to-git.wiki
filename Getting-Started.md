In Git, the starting point for any project is a `workspace`.

Workspaces can be the result of a `clone` action (from a remote repository) - and which may itself be the result of a `fork` action taken against the upstream master repository.

Alternatively, if starting from a clean slate, a local folder can have `git init` run on it to set up local tracking in Git.


```mermaid
---
title: Workflow
config:
  theme: dark
---
flowchart LR

    subgraph workspace
        sourcecode/files
    end

    subgraph stage

    end

    subgraph lr[local repository]

    end

    subgraph rr[remote repository]

    end

    workspace --> |git add| stage
    stage --> |git reset| workspace
    stage --> |git commit| lr
    lr --> |git push| rr
    rr --> |git fetch| lr
    rr --> |git pull| workspace

```


## Credentials

when you `push`/`pull` to a remote repository, you don't want to be forever entering username/password details (do you?).

Running the `git config --global credential.helper store` command will allow you to setup your credentials once and forget about it going forward.

However, it is important to note that the details are stored in plaintext `.git-credentials` file which may make it unsuitable for you - especially if you are storing your local config on a public repository - don't be giving the world details of your git[hub|lab] username/passwords 🙈.

To check the configuration details you can run `git config --global credential.helper`. Alternatively you take a look at your [.gitconfig](https://github.com/techie2000/dotfiles-yadm/blob/main/.gitconfig) file.

There are many other [configuration options](https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration) that can be set once and forgotten about.