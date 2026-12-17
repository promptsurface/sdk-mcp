# Deprecating `@doclight/mcp` (prepared, not run)

Run this only after `@promptsurface/mcp` is published and installs cleanly. Requires an npm
account with publish rights on the `@doclight` scope and 2FA.

```bash
npm deprecate "@doclight/mcp@*" "Renamed to @promptsurface/mcp. Install @promptsurface/mcp instead: https://www.npmjs.com/package/@promptsurface/mcp"
```

Check afterwards:

```bash
npm view @doclight/mcp deprecated
```

Do not unpublish `@doclight/mcp`: existing lockfiles still resolve it.
