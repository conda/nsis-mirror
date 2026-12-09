# NSIS

> [!CAUTION]
> **This repository is archived.** It is frozen and no longer maintained. It is kept as an
> asset host for the `v308` release, which feedstocks still pin. See
> [conda/nsis-mirror#6](https://github.com/conda/nsis-mirror/issues/6) for the rationale.

For NSIS source, use [nsis-dev/nsis](https://github.com/nsis-dev/nsis), which mirrors the
[SourceForge Subversion repository](https://svn.code.sf.net/p/nsis/code/NSIS).

For plugins, see [nsis-community](https://github.com/nsis-community), which is migrating the
plugins previously hosted on the NSIS wiki into individually versioned, buildable releases.
Progress is tracked in [nsis-community/migration-status](https://github.com/nsis-community/migration-status).

## Release assets

The [`v308` release](https://github.com/conda/nsis-mirror/releases/tag/v308) contains the
NSIS 3.08 binaries copied from SourceForge plus six third-party plugins that were re-hosted
here because they were otherwise published as unversioned wiki links. This repository is an
asset host, not a build.

The assets stay at their current URLs, so anything pinning
`https://github.com/conda/nsis-mirror/releases/download/v308/...` keeps working.

NSIS (Nullsoft Scriptable Install System) is a professional open source system to create Windows installers. It is designed to be as small and flexible as possible and is therefore very suitable for internet distribution.

## External Links

   * [Simple tutorial](https://nsis.sourceforge.io/Simple_tutorials)
   * [NSIS Homepage](https://nsis.sourceforge.io/)
   * [User Manual](https://nsis.sourceforge.io/Docs/)
