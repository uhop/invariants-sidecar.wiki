# invariants-sidecar

[![Build status][ci-img]][ci-url] [![NPM version][npm-img]][npm-url]

[ci-img]: https://github.com/uhop/invariants-sidecar/actions/workflows/tests.yml/badge.svg
[ci-url]: https://github.com/uhop/invariants-sidecar/actions/workflows/tests.yml
[npm-img]: https://img.shields.io/npm/v/invariants-sidecar.svg
[npm-url]: https://npmjs.org/package/invariants-sidecar

`invariants-sidecar` turns library-declared invariants into **verified data**: a static-land **dictionary completer** (derive `map`, `ap`, … from a minimal base per the derivation lattice) with a **law/consistency property-test generator** targeting [tape-six-fast-check](https://github.com/uhop/tape-six-fast-check)'s `t.prop()`, and a **sidecar-artifact toolchain** — discovery for an installed package, a strict frontmatter discriminator, a parser that yields inert data, an explicit check compiler, call-site guards via [tape-six-invariant](https://github.com/uhop/tape-six-invariant), and a `verified: ci`-gated `apodictum` oracle bridge. Zero runtime dependencies; claims are verified, never trusted.

```js
import {complete, makeLawTests, makeConsistencyTests, runLaws} from 'invariants-sidecar';

const {module: M, derived, consistency} = complete(Maybe); // minimal base in, full module out

test('Maybe laws', async t => {
  await runLaws(t, makeLawTests(M, opts));
  await runLaws(t, makeConsistencyTests(Maybe, opts));
});
```

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/invariants-sidecar)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Finvariants-sidecar&type=wikis).

# Documentation

- **[Release notes](Release-notes)** &mdash; detailed per-release change history.

See the [README](https://github.com/uhop/invariants-sidecar#readme) for installation, usage, the sidecar format, and the API; `llms.txt` / `llms-full.txt` in the package carry the machine-readable reference.
