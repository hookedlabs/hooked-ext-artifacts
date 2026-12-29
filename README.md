# Artifacts for hooked

A [hooked](https://github.com/hookedlabs/hooked) extension. Install it from the Store tab of the
Extensions page, or with Install from git and `https://github.com/hookedlabs/hooked-ext-artifacts`.
The Artifacts tab itself is drawn by hooked's desktop app, which shows it while this extension is on.

The Artifacts lens of a session in the desktop app (key `6`): the claude.ai artifacts, slides and
designs the session produced, open in place, and a zone of the page sent back to Claude as a
screenshot with a comment. The web dashboard and Android have no lens yet; the extension serves
them the same list when they do.

- **What shows**: what the session's `Artifact` tool wrote, and the claude.ai artifact or design
  links of Claude's replies. A link you pasted, or an artifact the session only read, does not.
- **The tab** appears once the session has an artifact. A new one opens the tab by itself; with
  several, a menu picks one, newest first. Off macOS the lens offers the browser instead.
- **Signing in.** The page keeps its cookies, so you sign in to claude.ai once. "Continue with
  Google" is refused by Google inside an embedded web view: sign in with the e-mail code instead.
- **Comment a zone**: drag over the page, write a comment, and Send gives Claude the cropped picture,
  the comment and the artifact's link.

Contributing: see [AGENTS.md](AGENTS.md).

## Develop

```bash
npm ci && npm test                        # the tests (vitest)
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

## Versions

A release is a tag `vX.Y.Z` on `main`, with the same version in `extension.json`.
