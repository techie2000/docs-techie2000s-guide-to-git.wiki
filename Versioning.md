[Semantic versioning](https://semver.org/) should be used as standard.

The below is taken from https://semver.org/:

##  tl/dr

Given a version number MAJOR.MINOR.PATCH, increment the:

* MAJOR version when you make incompatible API changes
* MINOR version when you add functionality in a backward compatible manner
* PATCH version when you make backward compatible bug fixes
* Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

This can be summarised by :

```mermaid
---
title: Version numbering increment decision tree
config:
  theme: dark
---
flowchart TD

  start[is my change backwards compatible?]:::yn
  functionality[does my change deliver new functionality?]:::yn
  major:::version
  minor:::version
  patch:::version

  start --> |yes| functionality
  start --> |no| major

  functionality --> |yes| minor
  functionality --> |no| patch

  classDef yn      color:black,fill:#4AFF00,stroke:#00B7EB,stroke-width:1px
  classDef version color:black,fill:#FFFF00,stroke:#00B7EB,stroke-width:1px

```

The above is taken from https://codete.com/blog/semantic-versioning-sem-ver-with-conventional-commits which has some good reasoning on why we should use semantic versioning in terms that may be more easily understand than the official https://semver.org/
