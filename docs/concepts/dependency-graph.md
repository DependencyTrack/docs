# About the dependency graph

A project's dependency graph shows which components depend on which.
It's useful for tracing how a component ended up in a project,
and easy to over-read as a forecast of what happens when you change one.
This page explains where the graph comes from, what it records, and where its limits are.

## Where the graph comes from

Dependency-Track doesn't compute dependencies.
It takes them from the [`dependencies` section](https://cyclonedx.org/use-cases/software-dependencies/)
of the CycloneDX BOM you upload.
The component in `metadata.component` stands for the project,
and its entry in `dependencies` lists the project's direct dependencies.
Every other entry lists the direct dependencies of one component.
If the BOM lists identical components under different `bom-ref` values,
Dependency-Track stores them as one component and combines their dependencies.

For example, a BOM for `acme-app` might declare two direct dependencies that share a dependency of their own,
and list one more component that nothing depends on:

```mermaid
flowchart LR
    App(["acme-app<br/>(metadata.component)"])
    Web[web-framework]
    Persistence[persistence]
    Util[common-util]
    Legacy[legacy-lib]:::unreachable

    App --> Web
    App --> Persistence
    Web --> Util
    Persistence --> Util

    classDef unreachable stroke-dasharray: 5 5
```

`web-framework` and `persistence` are direct dependencies.
`common-util` is a transitive dependency, with two paths from the project.
No path leads to `legacy-lib`, so the graph can't show it,
as [Completeness depends on the BOM](#completeness-depends-on-the-bom) explains.

Each BOM upload replaces the graph.
The graph is a snapshot of one build, as the tool that generated the BOM saw it.

## The graph shows one resolution

The tool that generates the BOM typically reads the result of dependency resolution:
the lock file, the installed packages, or the resolved build classpath.
The graph records which component versions the package manager picked, and which component pulled in which.

```mermaid
flowchart TB
    subgraph unrecorded ["Not part of the BOM"]
        direction LR
        Inputs["Version ranges, rules,<br/>registry, platform"] --> Manager[Package manager]
    end
    subgraph recorded ["Recorded in the graph"]
        direction LR
        Result["Lock file, installed packages,<br/>or build classpath"] -- BOM generator --> Bom[CycloneDX BOM]
    end
    unrecorded --> recorded
```

It doesn't record why the package manager picked them.
Version ranges in manifests, resolution rules, and the inputs those rules depend on aren't part of the BOM.
They include:

- Version mediation, such as Maven picking the version declared closest to the project.
- Deduplication and hoisting, such as npm sharing one copy of a package between its dependents.
- Overrides and constraints, such as Maven dependency management or npm `overrides`.
- Peer, optional, and platform-specific dependencies that resolve differently in another environment.
- The package versions in the registry when resolution ran. New releases change the result when version ranges allow them.
- The package manager and its version, such as npm, Yarn, and pnpm resolving the same manifest differently.

<!-- vale write-good.TooWordy = NO -->

As a result, the same manifests can resolve to a different graph on another day, on another machine, or with another tool.
[The Surprise of Multiple Dependency Graphs](https://doi.org/10.1145/3723000) measures how often this happens in the npm and PyPI ecosystems.

<!-- vale write-good.TooWordy = YES -->

## Paths show how a component entered the project

The graph answers questions about the build it describes:

- **How is this component introduced?**
  Search for the component on the **Dependency Graph** tab to see every path from the project to it.
  The paths show every direct dependency that leads to the component.
  This is the main use of the tab when you triage a finding or a policy violation.
- **Is this component a direct or a transitive dependency?**
  A component connected to the project itself is a direct dependency, and the graph marks it as one.
  Every other component in the graph is a transitive dependency.

The **Show in dependency graph** icon next to a component opens the tab with that component searched.
It appears on the **Components**, **Audit Vulnerabilities**, and **Policy Violations** tabs, among other places.
If drawing every path would take too long, the tab shows only the shortest path.
Turn on **Shortest path** to see only that path in smaller graphs too.

!!! note "Changed in 5.3.0"
    Before 5.3.0, the **Dependency Graph** tab shows the project's direct dependencies as a tree that you expand level by level.
    It has no search field and no **Shortest path** option.

## The graph doesn't predict changes

A change to your dependencies triggers a new resolution, which uses rules and inputs the BOM doesn't record.
The graph can't answer these questions:

- **Does upgrading a direct dependency fix a transitive finding?**
  The new version may require a different version of the vulnerable component, or the same one.
  The package manager may also keep the old version because another dependent requires it.
- **What disappears if you remove a dependency?**
  Components that look reachable only through it may stay, because removing it can change the outcome of resolution.
- **Does an override take effect, and does the result work?**
  The package manager decides whether an override applies, and only your tests show whether the result works.

Use the paths in the graph to pick candidates for a change.
Then make the change, let the package manager resolve it, and upload a new BOM to see the result.

## Completeness depends on the BOM

The graph is only as complete as the `dependencies` section of the BOM:

- If the BOM doesn't list the direct dependencies of `metadata.component`, the project has no direct dependencies.
  The **Dependency Graph** tab then shows no dependencies, even when components have dependencies of their own.
- If no path in the BOM leads from the project to a component,
  the component appears on the **Components** tab, but the dependency graph can't show it.
- A missing path means the BOM declares none, not that none exists in the build.

Some BOM generators omit the `dependencies` section, or record only direct dependencies.
Check your generator's output before you rely on the graph.
