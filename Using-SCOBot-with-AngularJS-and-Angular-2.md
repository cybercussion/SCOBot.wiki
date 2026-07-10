# Using SCOBot with Frameworks & Modules

> **⚠️ Historical pattern below the fold.** This page used to document the AngularJS `$window.SB` global-access workaround. That pattern is **4.x-era**: SCOBot attached top-level globals (`SB`, `scorm`, `SCOBotUtil`) straight onto `window` via a plain `<script>` tag, and needing `$window` to reach them was an Angular 1.x quirk, not a SCOBot design choice. **SCOBot 5.x ships as ES modules with a real `SCOBot` class** — no `$window` indirection needed in any framework. The filename is unchanged so old bookmarks and search hits still land here; see [[Home]] for the current 5.x doc set. The UMD build still supports a script-tag global for non-module setups — see [UMD / script-tag globals](#umd--script-tag-globals-still-supported) below.

## Install: ESM for bundlers and native modules

### npm / bundlers (Vite, Webpack, Rollup, Angular CLI, Create React App, Vue CLI, SvelteKit, ...)

```javascript
import { SCOBot } from '@cybercussion/scobot';

const scobot = new SCOBot({ use_standalone: true });
scobot.initSCO();
```

`SCOBot` is a plain ES class with no framework binding baked in — it drops into any bundler-based app unmodified.

### Native `<script type="module">`, no bundler

```html
<script type="module">
  import { SCOBot } from './node_modules/@cybercussion/scobot/dist/scobot.js';
  const scobot = new SCOBot({ use_standalone: true });
</script>
```

### Import maps

Avoiding both a bundler and relative `node_modules` paths in your markup? An import map aliases the bare specifier:

```html
<script type="importmap">
{
  "imports": {
    "@scobot": "./node_modules/@cybercussion/scobot/dist/scobot.js"
  }
}
</script>
<script type="module">
  import { SCOBot } from '@scobot';
  const scobot = new SCOBot({ use_standalone: true });
</script>
```

This is the exact pattern the [Axiom SCOBot Player 2](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) uses in production. Its import map stays live at runtime — the SCORM build lane uses relative paths so the SCOBot bundle can be copied alongside the SCO into any LMS content directory without a build step resolving the alias away.

## The vanilla Web Component pattern (worked example)

SCOBot doesn't care what renders your content. The cleanest integration we've seen — and the one the reference player is actually built on — is a plain Web Component that owns the `SCOBot` instance for its lifetime and treats `connectedCallback`/`disconnectedCallback` as the connect/exit boundary:

```javascript
import { SCOBot } from '@scobot';

class ScoPlayer extends HTMLElement {
    connectedCallback() {
        this.scorm = new SCOBot({
            use_standalone: true,   // failover to the mock LMS if none is found
            compression: true,      // lz-string-compress cmi.suspend_data
            exit_type: 'suspend',   // safety default; finish() overrides at the end
            happyEnding: false      // gradeIt() is the honest scoring path
        });
        this.scorm.initSCO();
        this.scorm.setTotals({ totalObjectives: '3', scoreMin: '0', scoreMax: '100' });
        // ... render from this.scorm.getBookmark() / getSuspendDataByPageID(...) ...
    }

    disconnectedCallback() {
        // finish() on completion, suspend() otherwise — never leave a live session behind
        this.scorm.suspend();
    }
}
customElements.define('sco-player', ScoPlayer);
```

See the [SCOBot Player 2 Integration Guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) for the real, load-bearing version of this: totals declaration, per-page bookmark/suspend, interaction+objective recording, review-mode write guards, and the full exit decision tree, all wired around a single `SCOBot` instance owned by the top-level player component.

## Angular / React / Vue — the honest short version

We don't maintain framework-specific wrapper packages, and there isn't one true pattern across three frameworks with different lifecycle models. What *is* consistent: wrap `SCOBot` in whatever your framework calls a "service" or a "hook," construct it once, call `initSCO()` once, and terminate on teardown.

- **Angular** — a singleton service (`providedIn: 'root'`) that constructs `SCOBot` and calls `initSCO()` once, then calls `suspend()`/`finish()` from its own teardown hook (or leans on SCOBot's own `beforeunload`/`unload` auto-wiring — see below).
- **React** — a custom hook (`useScorm()`) that creates the `SCOBot` instance once via `useRef` (not `useState` — you don't want a re-render recreating it), inside a `useEffect` with an empty dependency array, returning `scorm.suspend()` as that effect's cleanup.
- **Vue** — a composable that constructs `SCOBot` and calls `initSCO()` in `onMounted`, and calls `suspend()`/`finish()` in `onUnmounted`.

This is pseudocode-level on purpose — hook/lifecycle names shift between framework major versions and we're not chasing that churn in this wiki. The one rule that doesn't change: **construct and `initSCO()` the `SCOBot` instance exactly once**, at the top of your component tree, not once per child component. SCOBot's own `start()` is explicitly non-reentrant (a second call on the same instance no-ops), and a second *instance* just gives you a second, disconnected view of the same session.

## Auto-wiring vs. manual control

SCOBot's constructor wires itself to the browser's `DOMContentLoaded`/`beforeunload`/`unload` events automatically — most content, framework or not, never calls `initialize()`/`terminate()` by hand. Full detail (including why `'loaded'` in source means `DOMContentLoaded`, not the `load` event) is on [[SCORM-SCOBot-Documentation]]'s Lifecycle summary and [[Lifecycle-and-Sessions]]. If your framework already gives you a reliable mount/unmount boundary (as above), calling `initSCO()`/`suspend()`/`finish()` explicitly from there is fine — often clearer than depending on the window-level auto-wiring.

## UMD / script-tag globals (still supported)

If you genuinely can't use `type="module"` or a bundler, the UMD build (`dist/scobot.umd.cjs`) is still there — but it exposes a single namespace object, not a bare global constructor:

```html
<script src="node_modules/@cybercussion/scobot/dist/scobot.umd.cjs"></script>
<script>
  // window.SCOBot is a namespace object bundling all four named exports —
  // unwrap the constructor you need rather than `new`-ing the object itself.
  const { SCOBot } = window.SCOBot;
  const scorm = new SCOBot({ use_standalone: true });
</script>
```

`window.SCOBot` carries four keys — `SCOBot`, `SCOBotBase`, `SCOBotUtil`, `SCOBot_API_1484_11` — mirroring the package's ESM named exports. There's no bare `window.SCOBot()`/`new SCOBot()` shortcut at the top level; if you control the build at all, the ESM forms above avoid this indirection entirely.

## Tooling

- [SCOBot Packager](https://cybercussion.com/scobot/packager) — bundles content and previews it against real SCORM Runtime APIs locally, regardless of which framework produced the HTML/JS.
- [scobot.cybercussion.com](https://scobot.cybercussion.com) — the LMS: upload a package and verify tracking against a real runtime before it ever reaches a customer's LMS.

## Related pages

- [[SCORM-SCOBot-Documentation]] — the full Content API reference
- [[Lifecycle-and-Sessions]] — the auto-wiring and `initSCO`/`exitSCO` call graph in depth
- [[Quick-Start]] — the shortest path from `npm install` to a working SCO
- [SCOBot Player 2 Integration Guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) — the worked Web Component example
