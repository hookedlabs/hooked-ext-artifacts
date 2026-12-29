# AGENTS.md for Artifacts

This repository is the `artifacts` extension of [hooked](https://github.com/hookedlabs/hooked). hooked installs it from git and loads it at runtime, with no rebuild and no restart. What it does for a user is in [README.md](README.md); this file is for whoever changes it.

<!-- common:start — the same block in every hookedlabs extension; change it everywhere at once -->
## Contributing

- **Never push to `main`.** Everything lands through a pull request.
- Write all code in English: identifiers, comments, commit messages.
- A PR body is a plain list of the user-visible changes, one line each. Leave out implementation
  details: the diff already shows them.

## Rules every extension follows

The contract (`extension.json`, `ctx`, `tools.cjs`, `settings.json`, `contributes`, declarative
views) is hooked's [docs/extensions.md](https://github.com/hookedlabs/hooked/blob/main/docs/extensions.md).
Read the part you touch before changing it.

- **Import only `node:` modules and the extension's own files.** hooked refuses any other import
  and installs no dependencies: a library is copied into the extension. `devDependencies` are for
  the tests only.
- **Server code reaches hooked through `ctx` only**, never by importing one of hooked's files.
- **The extension runs inside the hooked service**, with access to every session and to the disk.
  Keep background work cheap, and make `stop()` undo what `start()` did.
- **Loops that launch sessions or processes run only in the service** (`ctx.service`), never in a
  dev server next to it.
- **Never mutate `process.env`**: the sessions the service resumes would inherit it.
- Keep the extension's data in its own folder under `ctx.hookedDir`.
- A page is a declarative view (`desktop.view`). Native UI needs code in hooked's apps, which an
  extension cannot bring (see "Code that lives in hooked" below).
- **Settings keys never move** once released. `settings.json` declares them; hooked keeps their
  values on disk while the extension is off or uninstalled.
- **Tools are part of every session's prompt prefix.** A tool's name, description, schema and place
  (`after`), and the text of `instructions(settings)`, stay byte for byte the same: any change costs
  every session launched or resumed afterwards one re-cache. Change them only on purpose, and say so
  in the PR.

## Check and release

```bash
npm test                                  # the tests
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

`HOOKED_CHECKOUT` is a clone of hookedlabs/hooked with `npm ci` done; the check only uses temporary
folders. Where the tests drive hooked's own modules, `npm test` needs it too: the README's Develop
section gives the exact commands. CI runs both on every pull request, and every Monday against hooked's `main`: a red Monday
run means hooked changed under the extension.

A release is a tag `vX.Y.Z` on `main`, with the same `version` in `extension.json`. hooked installs
the newest tag that is not a pre-release (`v2.0.0-rc.1` is one).
<!-- common:end -->

## Code that lives in hooked

The lens is native code of hooked's desktop app, shown while the extension is on:
`desktop/src/artifacts.rs`, `desktop/src/view/artifacts.rs`, and the web view
`desktop/src/webview.rs` (shared with the Browser lens). A session hooked drives only has the
`Artifact` tool because hooked turns it back on (`withTerminalTools` in `server/agent.js`); the CLI
leaves it off for SDK launches otherwise. A change of `/api/artifacts` needs a matching pull request
on hookedlabs/hooked.

## Rules and traps

- **What counts as produced** (`lib/artifacts.js`): what the `Artifact` tool wrote (its structured
  result carries `url` and `title`, or `written.url` for an asset), and the claude.ai artifact or
  design links of Claude's replies (a Markdown label names it when the tool gave no title).
- **A link the user pasted and an artifact the session only read are left out.** An `Artifact` read
  result names no artifact at its top, and it often quotes the URL of the artifact's type, which
  must not open.
- **`/api/artifacts?id=`** answers `{ artifacts: [{ url, title, at }] }`, oldest first. The app asks
  again every time the session moves, so the transcript is read incrementally
  (`server/transcript.js`): only the complete lines appended since the last call.
- Only a session whose provider has the `artifacts` capability (Claude Code's transcripts) has rows;
  another gets an empty list.
- **The lens shows the tab once the list is not empty.** An artifact that appears while the session
  is open opens the tab and becomes the shown one; opening a session that already has some does not
  switch the lens.
- **The page is a real WKWebView** laid over the lens's body, since Rune has no web view. A native
  view covers whatever Rune draws at the same place: it hides while a menu, the palette, a picker or
  a floating window is open. Off macOS the lens offers the browser instead.
- **Comment a zone** freezes the page into a picture (WebKit's snapshot), a drag picks the zone on
  it, and Send crops it in the picture's own pixels (Retina included), uploads it like a pasted
  image and sends it with the comment and the artifact's link.
