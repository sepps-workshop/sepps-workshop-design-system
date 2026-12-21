# Learnings

- Release: a cloud session can push the changelog, meta-version and version commits without the `vX.Y.Z` tag; check for a missing tag before proposing a bump and follow "Tag missing" in the release skill instead of `npm version`.
- Release smoke test: `npm init -y --prefix <dir>` ignores the prefix and rewrites the `package.json` in the current directory; run `npm init` from inside the scratch directory, never from the repo root.
- Selection (2026-10-15, user decision): the selection may lighten the canvas. It is Sunset, text on it needs 3:1, and gate 9 checks its lightness gap. CLAUDE.md's "A lighter selection fails gate 2" is outdated: other overlays still darken.
- Release, tag push (2026-12-20): a cloud session's `git push origin vX.Y.Z` is refused with HTTP 403 (pushing `main` works). It is a permission block, not a flaky connection: don't retry or create the tag via the API; push `main`, then hand the user the signed-tag commands from "Tag missing".
- Release, GitHub release (2026-12-21): creating a release from a cloud session is refused with HTTP 403 ("not permitted for this session type"), via `gh api` as well. Step 8 goes to the user: hand them the `gh release create` command with the notes built from the changelog section. Steps 9's npm checks still work here; the registry can lag a few minutes behind a successful publish.
