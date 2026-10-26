# Memory Hive for iOS

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**The pocket client for Memory Hive.** Record a thought on your phone; it syncs home to
your own Hive when both are on the same network. **The Mac app holds the memory; the phone
is a door into it.** With no Hive of your own to sync to, this app is a well-made notebook.

<p align="center">
  <a href="https://apps.apple.com/app/id6816318170"><b>⬇︎ Pocket client for iPhone / iPad — free</b></a>
  &nbsp;·&nbsp;
  <a href="https://apps.apple.com/app/id6806992983"><b>⬇︎ Memory Hive for Mac</b></a>
</p>
<p align="center"><sub><a href="README.zh.md">中文说明 →</a></sub></p>

<p align="center">
  <img src="docs/screenshots/01-tentacle.png" width="190" alt="Memory Hive — your memories, listed">
  <img src="docs/screenshots/02-save.png" width="190" alt="Catch a thought">
  <img src="docs/screenshots/03-ask.png" width="190" alt="Ask your own Hive">
</p>
<p align="center"><sub>iOS client — UI renders, not device captures.</sub></p>

---

## What is in this repository

**▶ Runnable today — [`tools/hive-import`](tools/hive-import)**

A dependency-free Python CLI: notes → Hive ingest format → optionally send. No telemetry,
your key is never written to disk. This is the one part of this repository you can run.

```bash
python3 tools/hive-import/hive-import.py convert ~/my-notes --dry-run
```

**📖 Reference code — [`Sources/`](Sources)**

The iOS app's UI and utility layer: views and navigation, the design system (theme, icons,
motion, haptics), media pickers, and Simplified Chinese / English localization.
22 Swift files.

⚠️ **Honest note:** `Sources/` is a subset of modules, published to be *read*, not to be
*built*. The Xcode project is not part of this repository, so `xcodebuild` will not produce
a runnable app from this tree alone. To run the real thing, use the App Store link above.

## What is **not** in this repository

🔒 Closed source — the part that connects a phone to a Hive:

- Device **pairing** (QR handshake and one-time pairing codes)
- **Credential** storage and the on-device keychain wrapper
- The authenticated **handshake / authorization** between a device and your Hive
- The **vault boundary** — PIN-derived key wrapping (Argon2id), AES-256 at rest, and the
  rules that seal private vaults from cloud agents

These stay closed so that the security boundary is not something anyone can fork and
quietly weaken.

**The rest is open.** The memory engine itself — the plain SQLite store and the lexical
retrieval — is MIT-licensed and public: [`memory-hive-mcp`](https://github.com/330899935/memory-hive-mcp),
in `src/hive_mcp/store.py`.

## Where the product is documented

The MCP server, its engine, the six tools, `HIVE_MODE` and the honest limits are documented
in **one** place, so there is only one thing to keep current:

→ **[`memory-hive-mcp` README](https://github.com/330899935/memory-hive-mcp)** · [PyPI](https://pypi.org/project/memory-hive-mcp/)

## License

Released under the **MIT License** — see [LICENSE](LICENSE).

## Contact

Questions and bug reports: please [open an issue](https://github.com/330899935/memory-hive-ios/issues).
