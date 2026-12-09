# ViVeTool-GUI-OG: component provenance

Maintained by **David Dennison**. This is the conservative fixed edition; see [VERSIONS.md](VERSIONS.md) to distinguish it from Revamped and Remastered, and [CREDITS.md](CREDITS.md) for original authors and license notices.

This repository is a source snapshot assembled from three projects. The original component histories remain separate; this file records their source revisions and the local fixes carried into this combined repository.

| Component | Source | Base revision | Carried changes |
|---|---|---|---|
| ViVe | `https://github.com/davidldennison/ViVe` | `3f8c6a3425983412da1e8b26cd757c3aa17b3f25` | No local source edits in this snapshot. |
| mach2 | `https://github.com/riverar/mach2` | `e20cf4d5f232ecd368ed84a128005fcdec731ca2` | Shared scanner updates: `__descriptor` recognition and cautious ID recovery from matching PDB/image descriptors at candidate offset `+0x8`, conflict handling, per-PDB scan errors, and recursive image matching. The current bundled x64 `mach2.exe` SHA-256 is `5EDD5687C5DAE5D2BCF2E484AD809488C53B48A0C905526AC510EE2D085F4BA6`; it builds and passes `--help`, but this refreshed binary has not been re-run against the full symbol folder. The earlier `C144A44B...` build was the one confirmed by the user against that folder. |
| ViVeTool-GUI | `https://github.com/davidldennison/ViVeTool-GUI` (same base tree as `PeterStrick/ViVeTool-GUI`) | `880ff2369575c0adc5d0752d9ec3104ad6095219` | GUI scaling/layout work, search-result preservation, group-15 reporting, and safer feature-row handling in `SetConfig`. The scanner project bundles the current shared mach2 executable and matching x64 DIA DLL. |

## Scope

- This is the conservative fixed edition: preserve upstream behavior and limit local changes to the verified bug fixes above.
- Keep each component's license and build instructions with its source.
- Larger redesigns, additional scan roots, AI/API lookups, and other network-dependent features belong in the separate Revamped repository.
- No unified installer or release packaging is added in this source snapshot.

## Build evidence

- The GUI and ViVe solutions built successfully in Release configuration from the combined draft.
- Mach2 Release x64 CLI and the OG GUI Release x64 solution build successfully; the bundled Mach2 binary passes `--help`.
- Full-folder scanning has not been repeated with the refreshed `5EDD5687...` binary. The previously user-verified binary was `C144A44B...`.
