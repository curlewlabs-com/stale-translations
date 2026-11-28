# stale-translations

Find the translations that still say what the source text used to say. A small
JSON sidecar beside your catalogs records, for every translated string, a
fingerprint of the source text it was translated from and of the translation
itself. When the source is reworded and the translation is not, the entry is
stale until someone retranslates it or confirms it is still right.

## What it is

A TypeScript library with no runtime dependencies, one module. It is the part
of a staleness tracker that does not depend on your catalog format:

- `hashValue(text)` - the fingerprint: the first 8 hex characters of SHA-256
  over the text's UTF-8 bytes.
- `classifyHashPair(stored, sourceHash, translationHash, locator, fileLabel)` -
  the per-string decision: fresh, stale, or a sidecar value it refuses to read.
- `loadSourceHashes(path)` and `renderSourceHashes(hashes)` - read and write
  the sidecar. Reading validates the whole file before returning it; writing
  sorts it so an unchanged run rewrites the same bytes.
- `updateSourceHashes(existing, pairs, fileLabel)` - one run over your
  catalogs: classifies every (source, translation) pair you name against the
  stored sidecar, and returns the sidecar to write back and the stale pairs.
- `REFRESH_SENTINEL` - the value a reviewer writes to affirm a translation.

You say which strings are translations, which source string each one came
from, where each is stored in the sidecar, and what to do with the stale list.

## Why it exists

A reworded source string leaves its translations quietly wrong. Nothing fails:
the key still exists in every locale, the app still builds, and the
translation still reads well. It just says what the source used to say.

Translation platforms such as Weblate and Crowdin track this inside their own
databases, and some formats carry it in the file: gettext's `msgmerge` marks a
PO entry fuzzy, and Xcode String Catalogs have a needs-review state. If your
translations live as ARB, flat JSON or plain text files edited in a pull
request, none of that applies, and a missing-key check cannot see the problem
because no key is missing.

This keeps the same signal in the repository, as a file a reviewer can read in
a diff:

- **The translation is fingerprinted too**, so editing a translation clears its
  flag with no status field to update.
- **A reviewer can affirm a translation without changing it** by replacing its
  sidecar value with `"refresh"`. The diff shows which entries were affirmed by
  hand.
- **It fails closed.** A hand edit gone wrong (a mistyped `"refresh"`, half a
  hash, a merge conflict marker, a group that is not an object) throws, naming
  the file and the entry. It never reads as "no entry yet", because that would
  clear the flag.
- **A stale result says which source it was translated from** (`staleFrom`), so
  a review verdict can be tied to one exact source change and lapse when the
  source moves again.

## How to use it

Install the GitHub release tarball. Copy the exact npm command from the
[latest release notes](https://github.com/curlewlabs-com/stale-translations/releases/latest).
Your lockfile records the tarball's integrity hash.

```sh
npm install 'https://github.com/curlewlabs-com/stale-translations/releases/download/<tag>/curlewlabs-com-stale-translations-<version>.tgz'
```

Each release's notes give its tarball's SHA-512 integrity, and the tarball has a
GitHub build provenance attestation (`gh attestation verify <file> -R
curlewlabs-com/stale-translations`).

A tracker over one source catalog and its translations:

```ts
import { writeFile } from "node:fs/promises";
import {
  loadSourceHashes,
  renderSourceHashes,
  updateSourceHashes,
} from "@curlewlabs-com/stale-translations";

const SIDECAR = "l10n/translation-hashes.json";

// Your catalogs, loaded however you load them.
const source = new Map([["greeting", "Hi there"]]);
const translations = new Map([["fr", new Map([["greeting", "Bonjour"]])]]);

function* pairs() {
  for (const [locale, messages] of translations) {
    for (const [key, translation] of messages) {
      const sourceText = source.get(key);
      if (sourceText === undefined) continue;
      yield { group: locale, entry: key, source: sourceText, translation };
    }
  }
}

const { updated, stale } = updateSourceHashes(
  await loadSourceHashes(SIDECAR),
  pairs(),
  "translation-hashes.json",
);

await writeFile(SIDECAR, renderSourceHashes(updated));
if (stale.length > 0) {
  console.error(
    `stale: ${stale.map((s) => `${s.group}.${s.entry}`).join(", ")}`,
  );
  process.exitCode = 1;
}
```

Commit the sidecar with the catalogs, and act on the `stale` list: fail the
build on it, as above, or write it to a report you commit beside the sidecar.
The sidecar alone does not show a reword: a stale entry keeps its stored pair,
so the file a run writes after a reword is byte for byte the one before it.

The first run, with no sidecar, records every translation as fresh: the
tracker can only see rewording that happens after it starts. A pair the run
does not name (a removed key or locale) is left out of `updated`, so the
sidecar forgets it. Naming the same group and entry twice in one run throws.

Group and entry names are read as data: a key named `constructor` or
`__proto__` is stored and compared like any other.

### The sidecar

```json
{
  "fr": {
    "farewell": "8f3c09a1:5d41402a",
    "greeting": "refresh"
  }
}
```

The shape is `{ group: { entry: value } }`, with group and entry chosen by your
pairs: locale and message key above, or a platform and a `locale/field` path
for per-field text files. Each value is `"<source hash>:<translation hash>"`,
or `"refresh"`.

### What each entry becomes

| Stored value         | Translation hash | Source hash | Result                                                             |
| -------------------- | ---------------- | ----------- | ------------------------------------------------------------------ |
| none, or `"refresh"` | any              | any         | fresh; both hashes recorded                                        |
| a hash pair          | changed          | any         | fresh; both hashes recorded                                        |
| a hash pair          | unchanged        | changed     | **stale**; the stored pair is kept, so the next run flags it again |
| a hash pair          | unchanged        | unchanged   | fresh                                                              |
| anything else        |                  |             | throws                                                             |

Clearing a stale entry takes one of two things: edit the translation, or
replace its value with `"refresh"` and run the tracker again.

Each entry of `stale` is a copy of the pair you passed, with `staleFrom`, the hash of
the source the translation was made from, and `sourceHash`, the current
source's. Extra fields on your pairs come back with it, so a report can use
your own names for a string without parsing `entry`.

`classifyHashPair` is that decision for one string, if you keep the sidecar
some other way: it returns `{ value, stale, staleFrom? }`, where `value` goes
in the sidecar you write back.

### Errors

`loadSourceHashes` returns `{}` for a missing file and throws for anything else
it cannot read. A container of the wrong shape is reported with the file's
basename. Any other read error is rethrown as the runtime raised it, and a file
that is not JSON throws the parser's `SyntaxError`; neither is sure to name the
file, so a tracker reading several sidecars says which one when it catches
them.
`updateSourceHashes` checks the container it is handed the same way, so a
value you did not read with `loadSourceHashes` is checked too, and throws for
a stored value that is neither a hash pair nor `"refresh"`. Its errors name
`fileLabel` and the string as `group.entry`; pass the sidecar's file name.
`classifyHashPair` throws for the same values, naming the `fileLabel` and
`locator` you pass it.

## Runtime requirements

`node:crypto`, `node:fs/promises` and `node:path`, which Node.js and Bun both
provide. The tests here run on Node.js 24.

## Versioning

Releases are fixed `vMAJOR.MINOR.PATCH` tags with immutable GitHub Releases.
While the version is 0.x, a minor release may change the API; read the release
notes before moving the pin. A change to the hash, its length, the separator or
the sentinel would make every existing sidecar read as stale, so the format is
held fixed.

## Development

```sh
npm ci
npm run typecheck
npm test
```

## Security

See [SECURITY.md](SECURITY.md) to report a vulnerability privately.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT license ([LICENSE-MIT](LICENSE-MIT))

at your option.

### Contribution

By submitting a contribution for inclusion in this project, you agree that it
is dual licensed as above, without any additional terms or conditions.
