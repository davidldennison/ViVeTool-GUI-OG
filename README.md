# ViVeTool-GUI-OG

A conservative combined source repository for ViVe, mach2, and ViVeTool-GUI. It preserves the original tools and adds only the bug fixes and GUI usability work recorded in [UPSTREAMS.md](UPSTREAMS.md).

```text
ViVeTool-GUI-OG/
|-- ViVe/             ViVe command-line tool and library
|-- mach2/            mach2 source, including scanner fixes
`-- ViVeTool-GUI/     GUI source and bundled feature scanner
```

The GUI scanner includes the current shared mach2 build and matching DIA DLL. The earlier binary successfully scanned the user's symbol folder; the refreshed binary and its provenance are documented in [UPSTREAMS.md](UPSTREAMS.md), and its full-folder scan still needs revalidation.

This fixed edition intentionally excludes experimental redesigns, extra scan paths, AI or API lookups, and other network-dependent features. Those belong in a separate `ViVeTool-GUI-Revamped` repository.

Each component retains its own project files, dependencies, and build instructions. See the component directories and [UPSTREAMS.md](UPSTREAMS.md) for provenance and local changes.
