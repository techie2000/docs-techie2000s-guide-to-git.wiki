# Branches

In Git, `main` (previously `master`) is the main line of development.

[Branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches) represent one or more streams of work and allow us to tackle multiple feature requests or bug fixes concurrently.

```mermaid
graph LR;

  subgraph Feature B
    D1[" "]-->D2[" "]-->D3[" "];
  end

  subgraph Feature A
    C1[" "]-->C2[" "]-->C3[" "];
  end

  subgraph Main
    A[" "]-->B[" "]-->C[" "]-->D[" "]-->E[" "]-->F[" "]-->G[" "];
  end

  C-->C1;
  C3-->F;
  D-->D1;

  %%{init:{'themeCSS': '.node.A, .node.B, .node.C, .node.D, .node.E, .nodeF, .node.G { fill: green; }; .node.C1, .node.C2, .node.C3 .node.D1, .node.D2, .node.D3, { fill: yellow; }'}}%%
