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