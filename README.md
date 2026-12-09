# ViVeTool-GUI-OG

Maintained by **David Dennison**. This is the conservative fixed distribution: a combined source repository for ViVe, mach2, and ViVeTool-GUI. It keeps the original tools and carries targeted fixes and the small usability changes recorded in [UPSTREAMS.md](UPSTREAMS.md).

This edition intentionally stays separate from **ViVeTool-GUI-Revamped**, which adds feature-discovery tools, and **ViVeTool-Remastered**, which is the modernization and compatibility workbench. See [VERSIONS.md](VERSIONS.md) to choose between them and [CREDITS.md](CREDITS.md) for upstream attribution and license notes. Original authorship and license notices remain intact.

```text
ViVeTool-GUI-OG/
|-- ViVe/             ViVe command-line tool and library
|-- mach2/            mach2 source, including scanner fixes
`-- ViVeTool-GUI/     GUI source and bundled feature scanner
```

The GUI scanner includes the current shared mach2 build and matching DIA DLL. The earlier binary successfully scanned the user's symbol folder; the refreshed binary and its provenance are documented in [UPSTREAMS.md](UPSTREAMS.md), and its full-folder scan still needs revalidation.

This fixed edition intentionally excludes experimental redesigns, extra scan paths, AI or API lookups, and other network-dependent feature interpretation. Those belong in the separate Revamped or Remastered workstreams.

The inherited automatic application-update check is disabled until the OG distribution has its own published and verified release feed. The existing online build-list lookup remains a separate upstream data feature.

Each component retains its own project files, dependencies, and build instructions. See the component directories and [UPSTREAMS.md](UPSTREAMS.md) for provenance and local changes.
