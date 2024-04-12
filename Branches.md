# Branches

In Git, `main` (previously `master`) is the main line of development.

[Branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches) represent one or more streams of work and allow us to tackle multiple feature requests or bug fixes concurrently.

```mermaid
graph LR;
  A-->B-->C-->D-->E-->F-->G;
  B-->B1-->B2-->B3-->F;
  D-->D1-->D2-->D3;

  %%{init:{'themeCSS': '.node.A, .node.B, .node.C, .node.D, .node.E, .nodeF, .node.G { fill: green; }; .node.B1, .node.B2, .node.B3 .node.D1, .node.D2, .node.D3, { fill: yellow; }'}}%%