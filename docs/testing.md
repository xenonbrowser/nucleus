# Repository checks

Use the Node version in [.node-version](../.node-version) and the pnpm version in [package.json](../package.json).

```sh
pnpm install --frozen-lockfile
pnpm check
git config core.hooksPath .githooks
```

The repository currently contains documentation and CI configuration. The check uses Git history to
catch whitespace errors in the current commit. Use `git diff --cached --check` before committing.

Add the publisher's first behavior tests with its first implementation. Use local fixtures so CI can run
without contacting list publishers, accessing production credentials or changing any published data.
