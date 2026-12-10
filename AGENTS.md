# citius-api-python

## About this repo

<!-- Owned by people. Agents propose changes by pull request (factory-knowledge skill). -->

- **Purpose:** Generated Python protobuf messages, type stubs and gRPC stubs for the public Citius API `caas.crypto.v1`, packaged as `citius-api-python` (import name `citius_api`). It is built and published by agile-crypto/api and used by citius-python-sdk.
- **Layout:**
  - `src/citius_api/types/`, `src/citius_api/messages/`, `src/citius_api/services/` - `*_pb2.py`, `*_pb2.pyi` and `*_pb2_grpc.py` for each proto file.
  - `src/citius_api/buf/validate/` - bundled protovalidate descriptors.
  - `src/citius_api/api_pb2.py` - barrel module.
  - `PROVENANCE.json` - source repository, revision and ref, plus hashes of the generated tree.
  - `pyproject.toml` - setuptools package metadata and runtime deps (grpcio, protobuf, googleapis-common-protos).
  - `.github/workflows/` - `verify-generated.yml` and `tag-generated-release.yml`, copied from `api/scripts/templates/`.
- **Build and test:** No Makefile and no unit tests. `.github/workflows/verify-generated.yml` runs on every PR and on push to `main`: it reads `PROVENANCE.json`, checks out api at the recorded revision, runs `buf lint` and `buf generate --template buf.gen.python.yaml`, repackages with `api/scripts/package_python_bindings.py`, fails on any diff (`.github/workflows/verify-generated.yml:111`), then builds the wheel, imports four modules and runs `pip check`. Needs the Buf CLI with network access and Python 3.12 (CI); the package requires Python >= 3.10 (`pyproject.toml:12`).
- **Uses / used by:** No code dependency on other agile-crypto repos; generated from api. Used by citius-python-sdk, which pins a git commit (`citius-python-sdk/pyproject.toml:14`); citius-ui tests also import `citius_api` directly (`citius-ui/tests/test_request_preview.py:16`), installed through the SDK.
- **Pitfalls:** (hard rules: see the conventions skill's rules below)
  - Never edit `src/` or the workflows: CI regenerates the whole tree from api and rejects any drift (`.github/workflows/verify-generated.yml:111`). Change `api/proto/`, `api/scripts/package_python_bindings.py` or `api/scripts/templates/` instead.
  - This package can lag api `main`: it is generated from api `v0.3.0` (`PROVENANCE.json:16`), and `VerifyWithPublicKey` and `ListAllowedAlgorithms` from later api commits are not here yet. Check `PROVENANCE.json` before assuming an RPC exists.
  - The protobuf runtime must be at least 7.36.1: generated modules check it at import (`src/citius_api/messages/encryption_pb2.py:12`; `pyproject.toml:16`).
  - Raw `buf generate` output uses top-level imports (`from messages import ...`); the packager rewrites them under `citius_api.` (`api/scripts/package_python_bindings.py:15`). Do not ship or import unpackaged output.
  - Message classes are built at runtime from descriptors; their fields are only visible in the `.pyi` stubs (e.g. `src/citius_api/messages/encryption_pb2.pyi:12`).
- **Ask the graph:** The graph indexes the `.py` files but not the 28 `.pyi` stubs (`graphify-out/GRAPH_REPORT.md`, "Unclassified"), so it shows services, stubs and servicers, not message fields; read the `.pyi` for those.
  - `graphify query "KeyManagementServiceServicer CreateKey" --budget 1500`
  - `graphify query "CryptoServiceStub Encrypt" --budget 1500`

<!-- factory-console:skills -->
## Project knowledge

- Design goals of Citius-Agent-Project: [citius-plans/DESIGN_GOALS.md](https://github.com/agile-crypto/citius-plans/blob/HEAD/DESIGN_GOALS.md). Read them before you plan, spec or review a change.
- This repo in Citius-Agent-Project: Python messages and gRPC stubs generated from api. Never edited by hand.. Uses `api`. Used by `citius-python-sdk`, `citius-ui`.
- People own the "About this repo" section of this file, outside these markers: purpose, layout, build and test, pitfalls.
- Find your way with the code graph before grepping: `graphify update .`, then `graphify query "..."` (`code-graph` skill). `graphify-out/` is local: never commit it.
- Learned something that will still be true next month? Propose it by a small docs-only pull request: facts about this repo go in "About this repo" (outside these markers, which the console rewrites), goals and decisions in the design goals file. Agent memory holds only short working notes.

## Skills

People and agents working here use these skills, kept in `.agents/skills/`. The factory console
installs and updates them from the project's catalog by pull request; change them there, not in this repo.

- `code-graph`: Use before grepping or reading many files in a repo: build or refresh the repo's graphify knowledge graph and ask it where something is defined, who calls it, what a change affects and how a flow runs; then read only what it points to.
- `factory-knowledge`: Use at the start of every card and whenever you are unsure what a project wants: where the project's design goals, each repo's facts and rules, the card's own history and your notes live, which one wins, and how to change what agents know (by pull request, never by memory).
<!-- /factory-console:skills -->
