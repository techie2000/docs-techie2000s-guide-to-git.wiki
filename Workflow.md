Git workflow sees the logical transition of your files between stages:

```mermaid
---
title: Workflow
config:
  theme: default
---
graph

    subgraph remote
        r1[ ]:::node
        r2[ ]:::node
        r3[ ]:::node
    end

    subgraph local


        subgraph wd[working directory]
            wd1[ ]:::node
        end

        subgraph staging
            stg1[ ]:::node
        end

        subgraph stsh[stash]
            stsh1[ ]:::node
        end

        subgraph rbt[remote branch<br><br>tracking]
            rbt1[ ]:::node
        end

        subgraph lr[local repository]
          lr1[ ]:::node
        end

    end

    r1   --> |git fetch| rbt1
    rbt1 --> |git merge| wd1

    stg1 --> |git reset| wd1

    r2--> |git pull| wd1

    wd1--> |git add| stg1
    stg1--> |git commit| lr1
    lr1--> |git push| r3

    wd1--> |git stash| stsh1
    stsh1 --> |git stash apply| wd1
    stsh1 --> |git stash pop| wd1

  classDef node     color:black,fill:yellow,stroke:black,stroke-width:1px

  style local  fill:cyan;
  style remote fill:pink;

  style lr      fill:green;
  style rbt     fill:purple;
  style staging fill:green;
  style stsh    fill:purple;
  style wd      fill:green;

```

```mermaid
---
title: Workflow
config:
  theme: dark
---
sequenceDiagram

    official upstream/master->>+my origin/master: fork
    my origin/master->>+my local master: clone
    official upstream/master->>+my local master: pull
    my local master->>+my local feature: branch
    my local feature->>+my local feature: add/rm/mv/commit
    my local feature->>+my origin/feature: push
    my origin/feature->>+official upstream/master: pull request

```

## Working directory

* The `working directory` is where you create, modify or delete files in a project. As such it's the current status of file on your local development machine.


## Staging area

* The `staging` area is a holding-bay/pre-commit area where you prepare all the changes ahead of actually committing them to the repository.

### `git add`

* `git add` will add a file to staging.

### `git rm`

* `git rm` will unstage a file that you previously did a `git add` on.


## Local repository

* The local repository is where Git stores your commited changes. You may review the projects history from here, or indeed revert to a previous point in history. As such it's a bit like a giant archive 🗄️. However, it's your personal archive ONLY. That is until you `push` the commit(s) to the remote repository 

## Remote repository

* The remote repository is a centralised Git storage. Other's can see your code changes and collaborate.


#### To do list
- [ ] document `git push`
- [ ] document `git pull`