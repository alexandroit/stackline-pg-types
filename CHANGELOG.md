# Changelog

## 1.0.4 - 2026-11-04

- Update development dependency constraints and CI runtimes for reviewed security advisories.
- Preserve the public runtime API; validate the packed package with the existing consumer tests.


## [1.0.1] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


All notable changes are documented in this file.

## 1.0.0 - 2026-08-30

- preserve the public API, parser outputs and TypeScript declarations from
  `pg-types@2.2.0`;
- replace five runtime packages and the archived transitive `xtend` package
  with reviewed, attributed in-tree parser source;
- publish with zero runtime dependencies;
- isolate parser registries with null-prototype dictionaries to prevent
  dangerous format or OID keys from reaching object prototypes;
- provide the `TypeId` runtime value promised by the historical declarations
  without changing the four enumerable root keys;
- anchor malformed timestamp parsing to remove position-by-position regex
  retry behavior;
- add upstream parser fixtures, malicious-input regressions, bounded stress
  tests, TypeScript 3.9/current checks and Node.js runtime coverage;
- add warning-free packed-install, recursive tree, package, license, signature
  and zero-vulnerability release gates.
