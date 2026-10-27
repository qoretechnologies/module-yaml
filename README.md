# Qore yaml module

**As of Qore 3.0 the `yaml` module and its user modules are delivered with Qore itself. The
`develop` branch of this repository is retired: it holds no code and builds nothing.**

The release branches remain maintained, because Qore and Qorus versions on those release lines
continue to use the module from this repository. Branches are named after the **Qore** release
line they support, not the module version:

| Branch | Qore release line | yaml module version |
| --- | --- | --- |
| `develop` | retired: Qore 3.0 and later ship the module in-tree | none |
| `2.x` | Qore 2.x | 1.0.0 |
| `1.19.x` | Qore 1.19.x | 0.7.3 |
| `1.12.x` | Qore 1.12.x | 0.7.3 |
| `0.9.x` | Qore 0.9.x | 0.7.0 |

Older branches (`0.9.4`, `0.9.3`, `0.8.13`, `0.8.12`, `master`, ...) are kept for reference only.

## Where fixes go

- **Qore 3.0 and later:** fix the module in the
  [Qore repository](https://github.com/qoretechnologies/qore) (see below), on its `develop` branch.
- **Earlier Qore releases:** fix the release branch for the Qore release line (`2.x`, `1.19.x`,
  `1.12.x` or `0.9.x`) in this repository, and make the same fix in the Qore repository if Qore 3.0
  has the same code.
- Do not commit to `develop` here; nothing builds or releases from it.

The GitLab mirror, its CI pipelines and the `github-ci-helper` mirroring branch remain in place to
serve the release branches.

## Where the code went

Everything that was on `develop` is part of the Qore repository, which imported it from this
repository's commit `c84d2f68eb6baf6873bdb7a930a91a817682fe5f` (Qore commit `815346cb64`). Of the
three fixes made here after that commit, `5fc64d8` is in Qore (`29ebdbe2bc`), and `1f632f8` and
`eab28c4` are ported to Qore for its next release.

| What | Where it is now |
| --- | --- |
| `yaml` binary module (`make_yaml()`, `parse_yaml()`, `YamlSaxParser`, `YamlDocumentIterator`, `YamlStreamWriter`) | `modules/yaml/` |
| The twelve user modules listed below | `qlib/` |
| Test suites | `examples/test/modules/yaml/` and `examples/test/qlib/<Module>/` |
| Design notes | `design/yaml-module-migration.md` |

The user modules that moved: `Connect`, `ConnectDataProvider`, `DataStreamClient`,
`DataStreamClientIo`, `DataStreamRequestHandler`, `DataStreamUtil`, `YamlDocumentDataProvider`,
`YamlRpcClient`, `YamlRpcClientIo`, `YamlRpcHandler`, `YamlSchema` and `YamlTagHandler`.

## What this means for you

### On Qore 3.0 and later

- **Nothing to install.** `%requires yaml` works out of the box, and so does every user module
  listed above. Module names and APIs are unchanged.
- **Remove the dependency.** Packages no longer need to require `qore-yaml-module`; Qore's
  `qore-stdlib` package replaces it.
- **Drop the conditionals.** `%try-module yaml` guards are no longer needed: yaml can no longer be
  absent. Use a plain `%requires yaml`.
- LibYAML remains a build and runtime dependency of Qore.

### On earlier Qore releases

Nothing changes. Build and install the module from the branch matching your Qore release line, as
before.

## Licensing

The module source is dual-licensed LGPL 2.1 / MIT and keeps that licensing in the Qore tree; see
the release branches here, and `modules/yaml/` in the Qore repository, for the license texts.
