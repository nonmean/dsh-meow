# dsh-meow

**Hear when DSH needs you — or is done.** A DeepSeek Harness web plugin that
plays a short synthesized meow in the browser at four moments, with an
enable/disable toggle in **Settings → General**.

No audio file ships with the plugin: each meow is generated live with the Web
Audio API, so there is nothing to download and no binary asset to trust.

## Compatibility

Built and verified against **DeepSeek Harness 0.4.0-rc.1** with Cordis
4.3.0 and React 19.3 on macOS. DSH 0.4 requires Node 24.22.3 or newer
(or 26.13.1+), and `engines.node` states the same. It uses only published
extension points — the approval/request and user-questions/request waterfalls,
session/event, the webServer route registry, the slot registry, and the
dsh.client bundle format.

The `@deepseek-ai/dsh-*` `peerDependencies` and `engines.dsh` ranges name the
DSH line this build targets. DSH 0.2 added a boot-time compatibility preflight
that disables a bundle whose declared requirements reject the running version;
since DSH 0.2.1 `engines.dsh` alone decides when it is present, so keep it in
step with the DSH version you run. DSH 0.3 and later run the Web client on React 19, so
the browser bundle is built against the React 19 types and keeps React
external in favor of the shell's module table.

## The four moments

| Moment | Host observation point | Meow character |
|---|---|---|
| Confirmation needed | a prepended listener on the approval/request waterfall | questioning rise, bright |
| Input needed | a prepended listener on the user-questions/request waterfall | softer triangle |
| Something wrong | turn/end with reason error | low and long |
| Task done | turn/end with reason completed | content, slightly higher |

The approval listener is prepended so it fires only when an answerer is
actually consulted: the approval service resolves the never policy before
dispatch, so a session that auto-rejects approvals stays silent. The question
listener is prepended and delegates with next(), so it observes the request
without claiming it from the browser answerer.

## Settings

Open **Settings → General** and find **Meow notification sound** in the
Preferences group. The row is an additive `settings.general.item`
contribution, which DSH 0.3 keeps for plugin rows beside the built-in
preferences. The master switch is the enable/disable control. While it is on,
the row also offers:

- one checkbox per moment (confirmation, input, error, done);
- **Include subagent sessions** — off by default, so a delegated child's turn
  end does not meow;
- a volume slider;
- **Test** to hear the meow immediately.

![The Meow notification sound row in Settings → General](assets/meow-settings.webp)

*The Settings → General row: master switch, one checkbox per moment, the
subagent opt-in, volume, and Test.*

Settings are stored in a plugin-owned file at $DSH_HOME/dsh-meow.json (by
default ~/.dsh/dsh-meow.json), so toggling needs no profile reload.

## Install

Install straight from GitHub (the built lib/ is committed, so no build step
runs on install):

~~~
pnpm dsh plugin --profile web add git+ssh://git@github.com/nonmean/dsh-meow.git
~~~

Or, from a local checkout, point the profile at the directory:

~~~
pnpm dsh plugin --profile web add link:/path/to/dsh_meow
~~~

This appends dsh-meow to the web profile's bundle list and mounts its
cordis.patch.yml host row. The browser half ships through the package.json
dsh.client declaration and needs no separate roster row.

In DSH 0.3 and later you can also install a local checkout from **Plugins → Add
plugin**; the CLI above and the Plugins page both record the same bundle.

Then **restart dsh web** (or reload the page if the profile HMR picked the row
up) and hard-refresh the browser so the new client bundle is fetched. The
Settings row appears under General.

To remove it:

~~~
pnpm dsh plugin --profile web remove dsh-meow
~~~

## How it works

- **Host half** (lib/index.js) observes the four moments, keeps a bounded,
  per-kind-deduplicated queue, and serves three same-origin JSON routes:
  GET /meow/state, POST /meow/state, and GET /meow/events?since=N.
- **Browser half** (lib/client.js) polls /meow/events every 700 ms and plays
  one synthesized meow per queued event, and registers the Settings row. The
  first poll adopts the host cursor without playing, so reloading a page never
  replays an old backlog.
- Routes require the authenticated browser session (the DSH 0.3-and-later default for
  web routes) and refuse cross-site callers (Sec-Fetch-Site: cross-site). An
  unauthenticated request gets 401 before the handler runs.

Browsers block audio until a user gesture. The player resumes its AudioContext
on the first pointer or key event, and only schedules while the context is
running, so a meow plays from the first event after you interact with the page.

## Development

~~~
pnpm build       # tsdown -> lib/index.js + lib/client.js (committed)
pnpm typecheck   # tsc --noEmit
pnpm smoke       # host- and browser-half smoke tests, no DSH runtime needed
~~~

The package declares no runtime dependencies: the Host half resolves the DSH
packages from the running profile, and the browser half takes React from the
shell's module table. For typecheck and build, make `./node_modules` resolve
the running DSH installation's `@deepseek-ai/*`, `react`, `typescript`, and
`tsdown` packages; a symlink to the profile's `node_modules` is enough. DSH
0.4 requires Node 24.22.3+ (or 26.13.1+); `engines.node` states the same.

The browser bundle is emitted in the DSH client module system's lazy-CJS
factory format (window.__ModuleLoader__.load), with only the frozen
platform-module table kept external. lib/ is committed on purpose so the
plugin installs from a checkout or a git URL without a build step.

## Troubleshooting

| Symptom | Fix |
|---|---|
| No sound at all | Click or type in the page once (browser autoplay policy), then Test. |
| Settings row missing | If the Plugins page reports `incompatible-version`, raise `engines.dsh` to the running DSH version. Otherwise restart dsh web and hard-refresh; confirm the bundle is in the web profile's dsh.profile.bundles. |
| Meows too often | Turn off individual moments, or keep Include subagent sessions off. |
| Meows on every tool error | The plugin only meows on a turn that ends in error, not on recoverable tool errors; if a turn ends in error repeatedly, that is the signal. |

## Version history

- **0.4.1** — retargeted to DeepSeek Harness 0.4.0-rc.1 and Cordis 4.3.0.
  `engines.dsh` and the `@deepseek-ai/dsh-*` `peerDependencies` now name the
  0.4.0-rc.1 line, and the Cordis peer names 4.3.0. No source changes were
  needed; the committed bundles rebuild byte-identically and the smoke tests
  pass against the 0.4.0-rc.1 installation.
- **0.4.0** — retargeted to DeepSeek Harness 0.4.0-alpha.1 and Cordis
  4.2.2-alpha.3. The prepended approval and user-questions listeners now pass
  `{ prepend: true }` as the Cordis `EventOptions` object, replacing the removed
  boolean shorthand so they keep observing requests before the browser answerers.
  `engines.dsh` and the `@deepseek-ai/dsh-*` `peerDependencies` now name the 0.4
  line.
- **0.3.0** — retargeted to DeepSeek Harness 0.3.0-rc.1, Cordis 4.2.0,
  React 19.3, and Node 24.22.3+. `engines.dsh` is authoritative for the
  compatibility preflight, the browser build's external platform table matches
  the 0.3 module table (including `zod` and `@tanstack/react-virtual`), and
  the same-origin /meow routes rely on DSH 0.3's authenticated web-route
  default. The Settings row stays an additive `settings.general.item`
  contribution.
- **0.2.0** — retargeted to DeepSeek Harness 0.2.1-alpha.1 and Cordis
  4.0.5-alpha.1. The `@deepseek-ai/dsh-*` `peerDependencies` and
  `engines.dsh` now satisfy the DSH 0.2 compatibility preflight (the earlier
  ranges made the launcher skip the bundle), and the build uses tsdown's
  `deps` API. Rebuilt artifacts are byte-identical.
- **0.1.0** — initial release for DeepSeek Harness 0.1.7-alpha.2.
