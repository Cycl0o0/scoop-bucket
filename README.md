# OpenDeezer Scoop bucket

[![Tests](https://github.com/Cycl0o0/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Cycl0o0/scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/Cycl0o0/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/Cycl0o0/scoop-bucket/actions/workflows/excavator.yml)

Official [Scoop](https://scoop.sh) bucket for the OpenDeezer terminal client.

## Install

```powershell
scoop bucket add opendeezer https://github.com/Cycl0o0/scoop-bucket
scoop install opendeezer/opendeezer
```

The manifest installs the 64-bit Windows TUI as `opendeezer.exe` and exposes
the `opendeezer` command. Releases and checksums come directly from the
[OpenDeezer repository](https://github.com/Cycl0o0/OpenDeezer/releases).

## Update

```powershell
scoop update
scoop update opendeezer
```

The manifest includes checksum-aware autoupdate metadata. Scoop Excavator
periodically checks stable GitHub releases and proposes version updates.

## Issues

Report package problems in this repository. Report OpenDeezer application bugs
in the [main issue tracker](https://github.com/Cycl0o0/OpenDeezer/issues).
