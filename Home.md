# Fire Emblem 8 Expansion

Welcome to the project wiki for
[`fireemblem8-expansion`](https://github.com/laqieer/fireemblem8-expansion),
a modern GCC/AAPCS framework for building Fire Emblem: The Sacred Stones
expansions.

> **Documentation policy:** this wiki is a concise navigation portal.
> The versioned Markdown files in the repository are the authoritative
> technical documentation and are checked by CI.

## Quick start

From a repository checkout:

```bash
./scripts/quickstart.sh
```

This installs or verifies the supported modern toolchain, builds the release
ROM, and runs the deterministic boot check. The original agbcc build remains
available only through the explicit archival path.

- [Full quick-start guide](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/quickstart.md)
- [Supported hosts, toolchains, and targets](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/framework-support.md)

## Contributor paths

| Goal | Authoritative guide |
| --- | --- |
| Understand the framework | [Architecture](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/architecture.md) |
| Author characters, classes, items, chapters, and events | [Generated-data tutorial](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/generated_data_tutorial.md) |
| Enable or extend starter mechanics and Threat Range | [Starter features](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/starter_features.md) |
| Author expansion UI text and locale catalogs | [Localization](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/localization.md) |
| Debug or add deterministic runtime scenarios | [Debug tools](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/debugtools.md) and [gba-playtest](https://github.com/laqieer/fireemblem8-expansion/blob/master/tools/gba-playtest/README.md) |
| Contribute code or documentation | [Contribution guide](https://github.com/laqieer/fireemblem8-expansion/blob/master/CONTRIBUTING.md) |
| Perform archival byte-matching work | [Archival decomp guide](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/archival-decomp.md) |

## Supported and archival lanes

- **Supported:** modern `arm-none-eabi` GCC with AAPCS. A bare `make` builds
  and boot-verifies this lane.
- **Archival:** agbcc matching through `make legacy` or
  `./scripts/quickstart.sh --legacy`. It is not a release framework lane.

See the
[documentation index](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/README.md)
for every maintained guide and subsystem reference.

## Legal and release boundary

The build requires no original ROM. A legally obtained `baserom.gba` is
optional and used only for archival disassembly comparison. Do not distribute
ROMs, saves, savestates, patches, generated binary outputs, or unapproved game
assets.

The repository currently publishes source development on `master`; a public
versioned release remains subject to the repository's provenance and human
approval gates.

- [Project governance](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/project-governance.md)
- [Issue resolution policy](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/issue-resolution-policy.md)
