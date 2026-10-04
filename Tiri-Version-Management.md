## Table of Contents

<!-- toc -->

[Overview](#overview)

[Version Domains](#version-domains)

&nbsp;&nbsp;&nbsp;&nbsp;[Tiri language version](#tiri-language-version) | [Kōtuku build version](#kōtuku-build-version) | [Package version](#package-version)

[Version Format and Comparison](#version-format-and-comparison)

[Source Metadata](#source-metadata)

&nbsp;&nbsp;&nbsp;&nbsp;[Dependencies Declaration](#dependencies-declaration) | [Package Declaration](#package-declaration)

[Versioned Import Syntax](#versioned-import-syntax) | [Resolution Rules](#resolution-rules)

[Installed Package Layout](#installed-package-layout)

&nbsp;&nbsp;&nbsp;&nbsp;[Package Index](#package-index)

[Package Manifest](#package-manifest) | [Remote Acquisition](#remote-acquisition) | [Open Decisions](#open-decisions)

<!-- /toc -->

## Overview

Tiri's version management system evolved from a need for packages to declare the runtime they require and version dependencies on imported libraries.  The system:

- rejects scripts that require a newer Tiri language or Kōtuku build before they begin execution;
- allows importable libraries to publish independently versioned releases;
- resolves imports deterministically from installed packages;
- supports exact versions and bounded version constraints.

Compilation never requires network access.  Acquiring a release from a remote repository is a separate
operation that is described under [Remote Acquisition](#remote-acquisition) and is not yet implemented.

Bytecode compatibility is outside the scope of version management.  Tiri bytecode is tied to the Kōtuku build and must be
regenerated from source when its private format changes.

The resolver, constraint parser and manifest handling live in `src/tiri/packaging/`.  Bundled packages are authored under
`packages/` in the repository and installed beneath the `packages:` volume.

## Version Domains

### Tiri language version

The Tiri language version identifies the source-language contract.  It is exposed to scripts through `_VERSION` and has
the form `major.minor`, for example `1.0`.

A new minor version may add compatible syntax or documented behaviour while preserving valid source written for earlier
minor versions of the same major release.  Intentional source incompatibilities require a new major version.  Fixes that
do not change the advertised language contract are identified by the Kōtuku build rather than by adding a patch component
to `_VERSION`.

### Kōtuku build version

The Kōtuku build version identifies a framework release and has the form `year.month.day`, for example `2026.9.19`.
Month and day components are not zero-padded.  Origo reports this value through `--version`.

In the Kōtuku source, `pkg/version.txt` serves as the build version.  The build generates the constants used by Origo and the
Tiri compatibility checker from that value; the version is not derived independently from the build date.

Setting a Kōtuku requirement is useful when a script depends on a framework API, standard-library correction or other behaviour
that is not represented by the Tiri language version.  A later build is considered chronologically newer, but the build
number does not replace the compatibility policies of individual Kōtuku APIs.

### Package version

The publisher of a Tiri library can define an authoritative package version.  A package may use date-based releases such as `2026.12` or conventional releases such as `2.4.1`,
but it must use one consistent scheme for the lifetime of the package.

## Version Format and Comparison

All version values are strings.  Numeric conversion would make values such as `1.10` and `1.1` indistinguishable and cannot represent versions containing multiple separators.

A valid version consists of one or more decimal integer components separated by full stops:

```text
version   = component ("." component)*
component = "0" | non-zero-digit digit*
```

Leading zeroes, signs, empty components and suffixes are invalid.  Pre-release and build-metadata suffixes are not supported.

Versions are compared component by component as unsigned integers.  At the first differing component, the version with the larger component is newer.  If all shared components are equal, the version with more components is newer.  Therefore:

```text
1 < 1.0 < 1.0.1 < 1.1 < 1.10 < 2
```

Comparison never stops at an unrecognised character.  The complete value must satisfy the grammar before it can be stored
or compared.

## Source Metadata

### Dependencies Declaration

Applications and libraries may declare the versions required to compile and run them:

```tiri
@Dependencies(
   tiri="1.0",
   kotuku=">=2026.9.19"
)
```

Each field is optional.  An omitted field places no requirement on that version domain.  Constraints are strings because
they may contain multiple comparisons.  Every listed comparison must be satisfied.

Invalid operators, commas, suffixes, leading zeroes and trailing text are rejected.  `@Package`, when present, must precede `@Dependencies`; a local `./` or `../` inclusion cannot declare new
requirements.  Tiri libraries enforce their own requirements.

The comparison operators are `<`, `<=`, `>` and `>=`.  Whitespace separates multiple comparisons, and every comparison must be satisfied.  In the `tiri` field, a version without an operator names the language contract expected by the source.  The runtime must have the same major version and an equal or newer minor version.  For example, `tiri="1.0"` accepts Tiri 1.0, 1.1 and later compatible 1.x runtimes, but rejects older runtimes and Tiri 2.x.  Likewise, a Tiri 1.0 runtime rejects `tiri="1.1"`.  An explicit bounded form such as `">=1.0 <2.0"` remains available and has the same result under the current same-major compatibility policy.

This bare-version compatibility rule is specific to the Tiri language domain.  A version without an operator in the
`kotuku` field is exact because a later Kōtuku build is not automatically API-compatible.  Bare package versions are
also exact; versioned imports and package dependencies use explicit operators when they require a range.

Requirements are treated as metadata and do not appear in annotation data.  They emit no `_ANNO` entry, are unavailable through `debug.anno` and survive debug stripping.

### Package Declaration

An importable package declares its canonical name and version:

```tiri
@Package(name="gui", version="2026.12")
```

The declaration is required in every versioned package entry point.  The `name` and `version` identify the owning package
release and must agree with the installed package manifest and package index.  A package that exports multiple
libraries uses the same declaration in every exported entry point, even when an exported import name differs from the
package name.  A mismatch is an installation or integrity error and must not be ignored.

`@Package` must be the first non-comment construct in its compilation unit.  Package names must be able to pass the regex test `[a-z0-9-/]+`.  Versions use the strict decimal-component grammar above.

Ordinary application scripts do not require `@Package`.  Local source inclusions beginning with `./` or `../` belong to
their containing application or package and cannot declare an independent package identity.

## Versioned Import Syntax

A version clause extends a single-item library import:

```tiri
import 'gui'
import 'gui' version "2026.12"
import 'gui' version >= "2026.12" and < "2027.0"
import 'gui' version "2026.12" as tparty
```

The rules are:

- `version "2026.12"` requests that exact package version.
- Comparison operators form a constraint, and every comparison joined by `and` must be satisfied.
- `as` follows the complete version clause.
- Version clauses apply only to single-item imports.  Existing comma-separated import lists remain unversioned.
- Local imports beginning with `./` or `../` do not accept a version clause.

The package resolver reads the import's group from the `packages:index.cfg` snapshot.  An unversioned import selects the highest indexed version.  A versioned import selects the highest version satisfying every comparison.  The selected source must declare that exact version in `@Package`, but the public import name is not assumed to be the owning package name.  For example, the public `gui/columnview` export can select an entry point owned by `gui/view`.

Selection is enforced for source parsing, automatic-cache hits, repeated imports in one compilation and active
runtime-module reuse.  Cache manifests retain the logical name, canonical constraint, selected version, concrete path and
package-managed state.  A changed applicable index entry therefore invalidates the cache before bytecode is linked or
executed.

## Resolution Rules

The following steps detail how package resolution occurs before the selected entry point is parsed:

1. Canonicalise and validate the requested import name.
2. Read the requested import's section from `packages:index.cfg` and collect its version-to-entry-point mappings.
3. Read and validate each candidate release manifest to establish package ownership, requirements and integrity.
4. If the package already has a selected version for this root compilation, require that release to satisfy the
   constraint and provide the requested export.
5. Otherwise, filter installed releases by the constraint and presence of the requested export, then select the highest
   match.
6. Resolve the export to its entry point and verify the manifest, declared package identity and content digest.
7. Record the logical import request, selected package version, entry point and resolution inputs in the compilation
   identity.
8. Parse and initialise the selected entry point through the normal import pipeline.

If the same name and version are found with different content digests, resolution fails instead of silently choosing one copy.

Only one version of a canonical package may be selected within one root compilation.  This selection is shared by every
import name exported by that package.  Repeated imports of the same exported entry point reuse its initialised module;
different entry points remain separate modules from the same selected package release.  If direct or transitive imports
impose incompatible constraints, compilation fails with a diagnostic describing the conflicting dependency chains.  This
restriction avoids ambiguous namespaces, global exports and module-initialiser state.

Version conflicts can often be side-stepped by running the incompatible code in a separate Tiri script object.

## Installed Package Layout

Versioned libraries are stored in the `packages:` filesystem volume.  The volume contains the generated import index,
manifests and concrete package files:

```text
packages:index.cfg
packages:<folder>/<version>/package.json
packages:<folder>/<version>/<entry>.tiri
packages:<folder>/<version>/<additional-export>.tiri
```

The folder name does not need to match the package identity.  The `package.json` manifest is the
authority for package ownership, requirements and payload integrity.

### Package Index

`packages:index.cfg` uses the Kōtuku Config format.  Each group is a public import name, each key is a package version, and
each value is the corresponding entry-point path relative to the `packages:` volume:

```ini
[gui/button]
1.0 = button/1.0/button.tiri

[gui/columnview]
1.0 = view/1.0/columnview.tiri
```

The index exists only to resolve imports.  It does not duplicate repository metadata from `package.json`.  It also does not record a default release.  The resolver compares the listed
version keys using the strict package-version rules and selects the highest release that satisfies the import constraint
and any existing package selection.  File order and lexical key order have no significance.

The Tiri module requires `packages:index.cfg` during initialisation, loads it through the native Config API and publishes
the resolver only after validating the complete semantic map.  An empty index, invalid public name, non-canonical version
or unsafe relative path prevents module initialisation.  Indexed paths cannot contain a volume, absolute path, backslash,
empty component, `.` or `..`, and the selected target must be a readable file beneath `packages:`.

Public imports resolve exclusively through the installed `packages:index.cfg` snapshot.  For example,
`import 'gui/dialog'` selects the highest indexed version of that public export and executes its concrete source file.
A version clause limits that selection.  The index can map several public names to files in one package:

```text
import 'gui/view'       -> packages:view/1.0/view.tiri
import 'gui/columnview' -> packages:view/1.0/columnview.tiri
import 'gui/listview'   -> packages:view/1.0/listview.tiri
```

These are import mappings, not virtual filesystem paths.  Explicit file operations use a concrete versioned path such as
`packages:view/1.0/view.tiri` or an application-owned path.  Application-local imports such as `import './helper'`
continue to resolve beside the importing source.

A development override must contain both the generated index and all versioned payloads.  Install to a staging prefix,
then set the volume to its installed packages directory:

```sh
cmake --build build/agents --config Debug --parallel
cmake --install build/agents --config Debug --prefix "$PWD/build/package-stage"
build/agents-install/origo my-app.tiri --set-volume packages="$PWD/build/package-stage/packages" --log-warning
```

The source `packages/` directory is not an install layout.  Updating an installed package requires publishing its
payloads and index together.

## Package Manifest

Every version directory contains a `package.json` manifest.  The manifest describes one immutable package release.  The
build validates the fields needed for indexing and installation before adding the release's exports to
`packages:index.cfg`; the package loader must perform complete schema and semantic validation before using the release.

The required fields are:

- `schemaVersion`: The package-manifest schema version.  The initial value is `1`.
- `name`: The canonical package name and primary import name.  Names use lower-case ASCII letters and numbers, dashes
  between words, and forward slashes between hierarchical components.
- `version`: The package version described by this manifest.
- `entry`: The relative path of the package's primary Tiri entry point.
- `authors`: The people or organisations principally responsible for the package.  At least one author is required.
- `copyright`: The package's copyright notice.
- `files`: A complete inventory of package payload files, excluding `package.json` itself.

The optional `exports` field lists the package's public import names and their entry-point files.  Each array item is a
single import-name-to-path mapping.  When `exports` is present it must include the primary `name` mapped to `entry`, as
well as any additional libraries exposed by the package.  When it is absent, the manifest implicitly exports only
`name` mapped to `entry`.

Importing the primary name executes the primary entry point.  For a multi-library package this file normally acts as a
convenience loader by importing the package's subsidiary exports in the required order.  The resolver does not
automatically execute every item in `exports`; the primary entry point controls which libraries the shortcut loads.
Consumers can import an individual exported name when they need only that library.

Other optional fields provide a description, licence, homepage, source repository, contributors, keywords, runtime
requirements and package dependencies.  Runtime requirements restate the package's Tiri and Kōtuku constraints so that
compatibility can be checked before source parsing.  Dependency keys are canonical package names and values use the
version-constraint format defined on this page.

For example:

```json
{
  "schemaVersion": 1,
  "name": "gui/sample-widgets",
  "version": "1.2.0",
  "description": "Reusable user-interface widgets for Tiri applications.",
  "entry": "sample-widgets.tiri",
  "exports": [
    {
      "gui/sample-widgets": "sample-widgets.tiri"
    },
    {
      "gui/sample-button": "button.tiri"
    }
  ],
  "authors": [
    {
      "name": "Example Developer",
      "email": "developer@example.com",
      "url": "https://example.com"
    }
  ],
  "contributors": [
    {
      "name": "Example Contributor"
    }
  ],
  "copyright": "Copyright © 2026 Example Developer",
  "license": "MIT",
  "homepage": "https://example.com/sample-widgets",
  "repository": "https://example.com/source/sample-widgets.git",
  "keywords": [
    "gui",
    "widgets"
  ],
  "requires": {
    "tiri": ">=1.0 <2.0",
    "kotuku": ">=2026.9.19"
  },
  "dependencies": {
    "json": ">=1.0 <2.0"
  },
  "files": [
    {
      "path": "sample-widgets.tiri",
      "size": 48210,
      "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
      "mediaType": "application/vnd.kotuku.tiri"
    },
    {
      "path": "button.tiri",
      "size": 9140,
      "sha256": "abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789",
      "mediaType": "application/vnd.kotuku.tiri"
    }
  ]
}
```

The manifest conforms to the following JSON Schema.  It is reproduced here because the schema is not yet published at a
stable project URL that could serve as its schema identifier.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Tiri Package Manifest",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "schemaVersion",
    "name",
    "version",
    "entry",
    "authors",
    "copyright",
    "files"
  ],
  "properties": {
    "schemaVersion": {
      "const": 1
    },
    "name": {
      "$ref": "#/$defs/packageName"
    },
    "version": {
      "$ref": "#/$defs/version"
    },
    "description": {
      "type": "string",
      "minLength": 1
    },
    "entry": {
      "$ref": "#/$defs/tiriPath"
    },
    "exports": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "minProperties": 1,
        "maxProperties": 1,
        "propertyNames": {
          "$ref": "#/$defs/packageName"
        },
        "additionalProperties": {
          "$ref": "#/$defs/tiriPath"
        }
      },
      "uniqueItems": true
    },
    "authors": {
      "type": "array",
      "minItems": 1,
      "items": {
        "$ref": "#/$defs/person"
      },
      "uniqueItems": true
    },
    "contributors": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/person"
      },
      "uniqueItems": true
    },
    "copyright": {
      "type": "string",
      "minLength": 1
    },
    "license": {
      "type": "string",
      "minLength": 1
    },
    "homepage": {
      "type": "string",
      "format": "uri"
    },
    "repository": {
      "type": "string",
      "format": "uri"
    },
    "keywords": {
      "type": "array",
      "items": {
        "type": "string",
        "pattern": "^[a-z0-9]+(?:-[a-z0-9]+)*$"
      },
      "uniqueItems": true
    },
    "requires": {
      "$ref": "#/$defs/runtimeRequirements"
    },
    "dependencies": {
      "type": "object",
      "propertyNames": {
        "$ref": "#/$defs/packageName"
      },
      "additionalProperties": {
        "$ref": "#/$defs/versionConstraint"
      }
    },
    "files": {
      "type": "array",
      "minItems": 1,
      "items": {
        "$ref": "#/$defs/file"
      },
      "uniqueItems": true
    }
  },
  "$defs": {
    "packageName": {
      "type": "string",
      "pattern": "^[a-z0-9]+(?:-[a-z0-9]+)*(?:/[a-z0-9]+(?:-[a-z0-9]+)*)*$"
    },
    "version": {
      "type": "string",
      "pattern": "^(?:0|[1-9][0-9]*)(?:\\.(?:0|[1-9][0-9]*))*$"
    },
    "versionConstraint": {
      "type": "string",
      "pattern": "^(?:(?:<=|>=|<|>)?(?:0|[1-9][0-9]*)(?:\\.(?:0|[1-9][0-9]*))*)(?: +(?:(?:<=|>=|<|>)?(?:0|[1-9][0-9]*)(?:\\.(?:0|[1-9][0-9]*))*))*$"
    },
    "relativePath": {
      "type": "string",
      "pattern": "^(?:[A-Za-z0-9][A-Za-z0-9._-]*/)*[A-Za-z0-9][A-Za-z0-9._-]*$"
    },
    "tiriPath": {
      "allOf": [
        {
          "$ref": "#/$defs/relativePath"
        },
        {
          "type": "string",
          "pattern": "\\.tiri$"
        }
      ]
    },
    "runtimeRequirements": {
      "type": "object",
      "additionalProperties": false,
      "minProperties": 1,
      "properties": {
        "tiri": {
          "$ref": "#/$defs/versionConstraint"
        },
        "kotuku": {
          "$ref": "#/$defs/versionConstraint"
        }
      }
    },
    "person": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "name"
      ],
      "properties": {
        "name": {
          "type": "string",
          "minLength": 1
        },
        "email": {
          "type": "string",
          "format": "email"
        },
        "url": {
          "type": "string",
          "format": "uri"
        }
      }
    },
    "file": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "path",
        "size",
        "sha256"
      ],
      "properties": {
        "path": {
          "$ref": "#/$defs/relativePath"
        },
        "size": {
          "type": "integer",
          "minimum": 0
        },
        "sha256": {
          "type": "string",
          "pattern": "^[0-9a-f]{64}$"
        },
        "mediaType": {
          "type": "string",
          "minLength": 1
        }
      }
    }
  }
}
```

Schema validation is followed by semantic validation that JSON Schema cannot express conveniently:

- `entry` must match exactly one path in `files`.
- When `exports` is present, it must contain exactly one mapping from `name` to `entry`.
- Every export name must be unique across the array, and every exported path must match exactly one path in `files`.
- Every exported entry point must declare the same package `name` and `version` as the manifest.  Internal files reached
  through local imports belong to that package and do not declare an independent identity.
- An import name may be owned by only one canonical package in an effective package-index snapshot.  Conflicting export
  claims prevent index publication.
- Every payload file must appear exactly once in `files`, and no listed path may be missing.
- Paths are relative to the version directory, use forward slashes, and must not escape that directory.
- `size` is the exact uncompressed byte length and `sha256` is the lower-case SHA-256 digest of the file's exact bytes.
- `package.json` is excluded from `files` to avoid a self-reference.  The local import index does not store a manifest
  digest; caches and remote repositories may record one independently.
- `name` must match the primary export, and `version` must agree with the index key.  The physical package folder is not
  used as package identity.
- `requires` must agree with any `@Dependencies` declaration in every exported entry point.
- `dependencies` must cover external library imports reachable from every exported entry point and use the same
  constraints as the source.  Imports of other entry points from the same package release are not package dependencies.
- Dependency constraints must be satisfiable without selecting more than one version of the same package.

Schema validators must enable `email` and `uri` format assertions.  Validation failure prevents installation and index
publication.

## Remote Acquisition

Remote acquisition of packages over the network is not yet implemented.

## Open Decisions

The following details remain to be settled:

- Command-line package installation through the origo executable;
- Remote repository-index schema and its relationship to the installed package config;
- Merge and precedence rules for system, user and development package config;
- Repository signing and trust-root management; and
- Whether a later release should support pre-release versions or side-by-side package versions.
