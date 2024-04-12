In Git, commits serve as bundles of updated code, thus they capture a moment in time snapshot of the projects codebase.

Each [commit](https://github.com/git-guides/git-commit) captures changes since the last commit.

A [commit](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits) should have a comment added outlining what changed (and the reason for it).

#### `git commit`

* To perform a commit, use the `git commit` command, and to include a a comment, use the `-m` option, for example `git commit -m "descriptive commit message"`

```mermaid
---
title: Commit flow
config:
  theme: dark
---
graph LR;

  subgraph Feature branch B

    D1:::FeatureB;
    D2:::FeatureB;
    D3:::FeatureB;

    D1-->D2-->D3;

  end

  subgraph Feature branch A

    C1:::FeatureA;
    C2:::FeatureA;
    C3:::FeatureA;

    C1-->C2-->C3;

  end

  subgraph Main branch

    A:::Main;
    B:::Main;
    C:::Main;
    D:::Main;
    E:::Main;
    F:::Main;
    G:::Main;

    A-->B-->C-->D-->E-->F-->G;

  end

  C-->C1;
  C3-->F;
  D-->D1;

  classDef FeatureA color:black,fill:#4AFF00,stroke:#00B7EB,stroke-width:1px
  classDef FeatureB color:black,fill:#FFFF00,stroke:#00B7EB,stroke-width:1px
  classDef Main     color:black,fill:#00FFFF,stroke:#00B7EB,stroke-width:1px

```

Commits are referenced by their cryptographic hash such as [3A124a9a0ee1d8f1e15e833aff432fbb3b02632105](https://github.com/github/gitignore/search?q=hash%3A124a9a0ee1d8f1e15e833aff432fbb3b02632105&type=Commits).

#### `git show`

* Detailed information on the commit can be seen via the `git show` command, e.g. `git show 3A124a9a0ee1d8f1e15e833aff432fbb3b02632105`


***

## I made a mistake in my commit - please HELP!

### How to Undo Commits in Git

Sometimes, you may need to rewrite history! You can undo a commit but there are important considerations:
* If you are "undoing" a commit that exists on the remote, you could (most likely will) create big problems for collaborators. Ideally, never do this :) 
  * [What can go wrong while changing history?](https://github.com/git-guides/git-commit#what-can-go-wrong-while-changing-history)
* Undoing a commit on work that you only have locally is much safer.

#### `git revert`

  * `git revert` is the safest way to change history with Git. Instead of deleting existing commits, git revert looks at the changes introduced in a specific commit, then applies the inverse of those changes in a new commit, effectively acting as an "undo commit" command, **without sacrificing the integrity of your repository's history**.

#### `git commit`

  * While `git commit --amend` does change history, it only changes the most recent commit on your current branch. This can be an extremely useful command for commits that:
    * Haven't been pushed to the remote yet
    * Have a spelling error in the commit message
    * Don't contain the changes that you'd like to contain

#### `git reset`

  * `git reset` is the more dangerous path to take in rewriting history but would be required if a commit included say passwords or other sensitive information and needs to be deleted.
    * **used incorrectly, you may lose work**. By resetting, you move the HEAD pointer and the branch pointer to another point in time - maybe making it seem like the commits in between never happened.
