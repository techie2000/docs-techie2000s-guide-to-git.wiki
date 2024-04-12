[Branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches) represent one or more streams of work and allow us to tackle multiple feature requests or bug fixes concurrently.

In Git, `main` (previously `master`) is the main line of development.

```mermaid
---
title: Branches flow
config:
  theme: dark
---
graph LR;

  subgraph Feature branch B

    D1[" "]:::FeatureB;
    D2[" "]:::FeatureB;
    D3[" "]:::FeatureB;

    D1-->D2-->D3;

  end

  subgraph Feature branch A

    C1[" "]:::FeatureA;
    C2[" "]:::FeatureA;
    C3[" "]:::FeatureA;

    C1-->C2-->C3;

  end

  subgraph Main branch

    A[" "]:::Main;
    B[" "]:::Main;
    C[" "]:::Main;
    D[" "]:::Main;
    E[" "]:::Main;
    F[" "]:::Main;
    G[" "]:::Main;

    A-->B-->C-->D-->E-->F-->G;

  end

  C-->C1;
  C3-->F;
  D-->D1;


  classDef FeatureA color:black,fill:#4AFF00,stroke:#00B7EB,stroke-width:1px
  classDef FeatureB color:black,fill:#FFFF00,stroke:#00B7EB,stroke-width:1px
  classDef Main     color:black,fill:#00FFFF,stroke:#00B7EB,stroke-width:1px

```

## Working with Branches

### What Branch am I on?

#### `git branch` 

* `git branch` with no other arguments will tell you what branch you are currently on.

### How do I change to another branch?

#### `git switch`

* The `git switch` command will allow you to transition from once branch to another.

### Creating a New Branch 

#### Based on the Current HEAD

To create a new branch based on your currently checked out (HEAD) branch, use the following command:
`git branch <new-branch>`
Replace <new-branch> with the desired name for your new branch.

#### Based on an Existing One

If you want to base your new branch on a different existing branch, specify that branch’s name as a starting point:
`git branch <new-branch> <base-branch>`

#### From a Specific Commit

To start your new branch based on a specific commit (not a branch), provide the commit hash as the starting point:
`git branch <new-branch> f71ac24d`

#### From a Specific Tag

You can also base your new branch on a specific tag you already have in your repository:
`git branch <new-branch> v1.2`

#### From a Remote Branch

To take a remote branch as the basis for your new local branch, use the --track option:
`git branch --track <new-branch> origin/<base-branch>`

Alternatively, you can achieve this using the checkout command:
`git checkout --track origin/<base-branch>`


#### To do list
- [ ] document `git checkout`, perhaps in the `git switch` area