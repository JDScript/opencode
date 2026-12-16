# Local patches to the vendored OpenViking sources

Everything under this directory is copied verbatim from `@openviking/opencode-plugin` (version in
`VERSION`), except:

- `config.mjs`: the User-Agent version is read from this package's `package.json`
  (`../../package.json` instead of `../package.json`).
- `shared/pending-queue.mjs`: replay accepts a session filter so old subagent entries are not sent.

Files not copied: `mcp-proxy-core.mjs`, `mcp-proxy-config.mjs` (the v2 host connects to the OpenViking
MCP endpoint directly as a remote server), `uri-guard.mjs` (v1 threw from a tool hook; not possible from a
promise hook), `setup-wizard.mjs`, `debug-log.mjs`.

The `.d.mts` files next to each module are ours: they declare only the exports the host layer uses.

To refresh: copy `lib/shared/*.mjs`, `lib/utils.mjs` and `lib/config.mjs` from the new package, reapply
the patches above, bump `VERSION`, and re-run the tests.
