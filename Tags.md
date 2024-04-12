Git tags are references that point to specific moments in Git history. Think of them as snapshots — static points in your code history unaffected by future commits or changes. They’re commonly used for marking releases, versions, or standout commits.

```mermaid
---
title: Tagging commits
config:
  theme: dark
---
graph LR;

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

  subgraph Tags

    v1.0:::Version;
    v2.0-beta:::Version;
    v2.0-rc.1:::Version;
    v2.0:::Version;

  end

  v1.0-->C;
  v2.0-beta-->E;
  v2.0-rc.1-->F;
  v2.0-->G;

  classDef Version color:black,fill:#FFFF00,stroke:#00B7EB,stroke-width:1px
  classDef Main    color:black,fill:#00FFFF,stroke:#00B7EB,stroke-width:1px

```

Git supports two types of tags: lightweight (simple pointers) and annotated (associated with additional information like a message and author).


#### To do list
- [ ] document cli for tag creation