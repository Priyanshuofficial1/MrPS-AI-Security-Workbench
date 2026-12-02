# MrPS AI Security Workbench

**An offline-first security workbench for AI applications, agents, MCP servers, and their software supply chains.**

This MrPS project is built on the Apache-2.0-licensed [Nox scanner](https://github.com/Nox-HQ/nox). The upstream scanner remains credited to Nox-HQ; this repository is a branded downstream workbench layer, not a claim that the upstream engine was authored by MrPS.

## Capabilities inherited from Nox

- AI application security checks, including prompt-injection and agent/MCP hardening surfaces.
- Secrets, dependency, infrastructure-as-code, and container scanning.
- SARIF, SBOM, and AI inventory outputs.
- Offline-first operation and MCP integration.

Refer to the upstream documentation and command help for the exact supported checks and limitations.

## Build requirements

The upstream `go.mod` currently declares Go **1.27.4**. Build with that toolchain or a newer compatible version:

```bash
go version
go build ./cmd/nox
```

Do not treat a successful clone or static inspection as a successful build.

## Project status

MrPS project identity and documentation layer customized. Compilation is pending a Go 1.27.4+ toolchain.

## Attribution and license

Nox is distributed under Apache License 2.0. Its original `LICENSE` and upstream notices are preserved. See `MRPS.md` for the downstream customization boundary.
