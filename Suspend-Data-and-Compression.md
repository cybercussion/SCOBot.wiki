# Suspend Data & Compression

## Why this page exists

`cmi.suspend_data` is SCORM's one blob of free-form resume state — a single string field, with a size cap that varies by SCORM version. Everything about *what* goes in it and *how it's encoded* is entirely up to the content. SCOBot gives you a default shape (`{ pages: [] }`), a per-page-ID helper so you're not hand-rolling that JSON yourself, and two optional encoding layers (compression, legacy base64). This page covers the model, the encoding pipeline, and the size limits — verified against `src/core/SCOBot.js` and `src/connector/SCOBotBase.js`.

---

## The model — `settings.suspend_data = { pages: [] }`

```javascript
// SCOBot scoBotDefaults:
suspend_data: { pages: [] }
```

That's the entire shape SCOBot assumes. It's a plain object with one array, `pages`, of `{ id, title, data }` records. Nothing else is reserved — `data` can be anything JSON-serializable your content needs per page.

### `setSuspendDataByPageID(id, title, data)` / `getSuspendDataByPageID(id)`

```javascript
// Store or update a page's state — added if id is new, updated in place otherwise
scobot.setSuspendDataByPageID('page_5', 'Quiz Page', { answered: true, choice: 'b' });
// -> 'true' | 'false'

// Read it back (after start() has restored suspend_data on relaunch)
scobot.getSuspendDataByPageID('page_5');
// -> {answered: true, choice: 'b'}   or   'false' if not found / not connected
```

Both are guarded by `isConnectionActive()`. `setSuspendDataByPageID` does a linear `findIndex` by `id` against `settings.suspend_data.pages` — if found, it replaces that record's `.data` in place; if not, it pushes a new `{ id, title, data }` record. Either way it then calls the lower-level `setSuspendData()` (below) to actually write the whole blob back to the CMI. There's no partial-write path — every per-page update re-serializes and re-writes the entire `suspend_data` object.

### `setSuspendData()` — the low-level write

```javascript
scobot.setSuspendData();   // -> 'true' | 'false'
```

You rarely call this directly (`setSuspendDataByPageID` calls it for you), but it's what actually happens on every suspend-data write:

1. `JSON.stringify(settings.suspend_data)`.
2. Encode per your settings — see below.
3. `setvalue('cmi.suspend_data', <encoded>)`.

The `useJSONSuspendData` option (default `true`) controls whether SCOBot round-trips through `JSON.stringify`/`JSON.parse` at all — turn it off only if you're managing the raw string shape entirely yourself, which also means you lose the `{pages:[]}` model and both per-page helpers.

---

## Encoding — compression, base64, or plain

`start()` (on read) and `setSuspendData()` (on write) both branch on the same two settings, checked in the same order — **`compression` first, then `base64`, then a plain fallback:**

```javascript
// write path (setSuspendData):
if (this.settings.compression) {
    dataToSet = LZString.compressToEncodedURIComponent(cleaned);
} else if (this.settings.base64) {
    dataToSet = window.btoa(encodeURIComponent(cleaned));
} else {
    dataToSet = encodeURIComponent(cleaned);
}
```

```javascript
new SCOBot({
    compression: true   // lz-string compress cmi.suspend_data — the modern default recommendation
});
```

| Option | Default | What it does |
|---|---|---|
| `compression` | `false` | Runs the JSON string through `lz-string`'s `compressToEncodedURIComponent` / `decompressFromEncodedURIComponent`. Checked first — if `true`, `base64` is never consulted. |
| `base64` | **`false`** | Legacy `atob`/`btoa` obfuscation, wrapped in `encodeURIComponent`. **The default flipped from `true` to `false` in 5.x** — if you're migrating older content that relied on the implicit base64 default, set it explicitly now. |

If neither is set, SCOBot falls back to plain `encodeURIComponent` — readable (if verbose) in the LMS's raw data view, no compression, no obfuscation.

**Don't combine `compression` and `base64`.** Source only ever checks one or the other per the `if`/`else if` above — setting both just means `compression` wins silently and `base64` is ignored. There's no combined "compress then base64" path.

On the read side (`start()`, restoring on relaunch), the same three-way branch runs in reverse — decompress, or base64-decode, or plain `decodeURIComponent` — using whatever `compression`/`base64` settings the *current* instance has. **This means the encoding your content uses to write must match the encoding it uses to read**, every session — if you ship a course update that flips `compression` on for a course whose learners already have base64-encoded suspend data sitting on an LMS, existing resumes will fail to decode. Treat compression/base64 settings as effectively permanent for a given course once it's live.

---

## Size limits

Enforced (as a warning only — not a hard block) in `SCOBotBase.setvalue()`, keyed off SCORM version, not off your compression setting:

```javascript
// SCORM 1.2:
if (newName === 'cmi.suspend_data' && v.length > 4096) {
    this.debug('Warning, suspend_data > 4096 chars', 2);
}
// SCORM 2004:
if (n === 'cmi.suspend_data' && v.length > 64000) {
    this.debug('Warning, suspend_data > 64000 chars', 2);
}
```

| SCORM version | Limit | Enforcement |
|---|---|---|
| 1.2 | 4,096 characters | Debug warning only — SCOBot still attempts the write; the real LMS may truncate or reject it |
| 2004 | 64,000 characters | Same — warning only, not a client-side block |

`compression: true` is the practical way to stay under either limit on content with meaningful per-page state — `lz-string` routinely gets JSON payloads well under a quarter of their raw size. If you're targeting 1.2 specifically, budget conservatively; 4,096 characters disappears fast once you're storing per-question state for more than a handful of pages.

---

## Worked example

```javascript
import { SCOBot } from '@cybercussion/scobot';

const scorm = new SCOBot({
    use_standalone: true,
    compression: true   // decided once, at course-build time — see the encoding note above
});

scorm.initSCO();

// On page complete:
scorm.setSuspendDataByPageID(
    currentPage.id,
    currentPage.title,
    { complete: true, answers: currentPage.answers }
);
scorm.setBookmark(String(currentPage.index));
scorm.commit();

// On relaunch — restoring, defensively:
function restorePage(page) {
    try {
        const saved = scorm.getSuspendDataByPageID(page.id);
        if (saved && saved !== 'false') {
            return saved;
        }
    } catch (e) {
        // fall through to a fresh page
    }
    return null;
}
```

---

## Gotchas

- **Never fabricate a legacy shape.** If your course (or a predecessor) predates the Content API and wrote a hand-rolled `cmi.suspend_data` blob — e.g. an old `{ position, progress, interactions }` object with no `.pages` array — `getSuspendDataByPageID()` does **not** null-check against that structure; it assumes `.pages` exists and calls `.find()` on it. Reading a pre-Content-API record will throw, not return `'false'`. The reference player wraps every restore call in its own `try`/`catch` for exactly this reason and falls back to starting fresh on any exception — do the same rather than guessing at what an old blob might contain.
- **The base64 default flip is a real migration hazard.** Content built against an older SCOBot version that never set `base64` explicitly was implicitly running base64-encoded; the same options object against 5.x now runs plain `encodeURIComponent` instead, because the default changed. If a learner mid-course upgrades to a new SCOBot build without you setting `base64: true` (or migrating to `compression: true`) explicitly, their next resume attempt will try to decode a base64 string as if it were plain-encoded and fail.
- **`useJSONSuspendData: false` opts you out of the entire `{pages:[]}` model**, not just the JSON serialization step — the per-page helpers assume the JSON shape exists. Only turn this off if you're bypassing `setSuspendDataByPageID`/`getSuspendDataByPageID` entirely and managing `cmi.suspend_data` yourself via raw `setvalue`/`getvalue`.
- **Size warnings are advisory, not blocking.** SCOBot logs and still attempts the write. The LMS is the actual enforcement point, and different LMSs handle an oversized `cmi.suspend_data` differently (silent truncation, hard rejection, or — rarely — no enforcement at all). Don't rely on the debug warning as your only signal in production; test against your real LMS target.

## Related pages

- [[SCORM-SCOBot-Documentation]] — the full Content API reference (Suspend data summary)
- [[Lifecycle-and-Sessions]] — where `start()` restores suspend data on resume, and the `resume` event
- [[Status-Scoring-and-Progress]] — objective tracking, which usually runs alongside per-page suspend data
- [Axiom SCOBot Player 2 Integration Guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) — the defensive-restore pattern in full
