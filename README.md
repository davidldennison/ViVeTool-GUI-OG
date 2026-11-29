# ViVeTool-GUI-OG

A conservative combined source repository for ViVe, mach2, and ViVeTool-GUI. It preserves the original tools and adds only the bug fixes and GUI usability work recorded in [UPSTREAMS.md](UPSTREAMS.md).

```text
ViVeTool-GUI-OG/
|-- ViVe/             ViVe command-line tool and library
|-- mach2/            mach2 source, including scanner fixes
`-- ViVeTool-GUI/     GUI source and bundled feature scanner
```

The GUI scanner includes the mach2 executable that successfully scanned the user's symbol folder, along with its matching DIA DLL. The binary provenance and SHA-256 are listed in [UPSTREAMS.md](UPSTREAMS.md).

This fixed edition intentionally excludes experimental redesigns, extra scan paths, AI or API lookups, and other network-dependent features. Those belong in a separate `ViVeTool-GUI-Revamped` repository.

Each component retains its own project files, dependencies, and build instructions. See the component directories and [UPSTREAMS.md](UPSTREAMS.md) for provenance and local changes.
