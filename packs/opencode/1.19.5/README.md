# opencode 1.19.5: LGPL corresponding source

The Alarion `opencode` pack, version `1.19.5` (sha256
`ca11405a4dca9b564d80e7610e6c54c03f3ad002cd56045bceefd3cef72132cd`), is the unmodified
`opencode-darwin-arm64` release binary of [opencode](https://github.com/anomalyco/opencode/releases/tag/v1.19.5) (MIT). That
binary embeds the Bun runtime, which statically links JavaScriptCore and WTF from Bun's fork of
WebKit, licensed under the GNU Lesser General Public License, version 2.

| Component | Exact version | Source |
|---|---|---|
| Bun | v1.4.4 (tag commit `38afee6c84fcf48c0edb2466aa4b27d287a59c30`) | https://github.com/oven-sh/bun/tree/bun-v1.4.4 |
| WebKit / JavaScriptCore (LGPL-2) | commit `d6375c72affe0f70222cdcb45012b10f0bf3a9d5` | Alarion's copy: https://github.com/alarion-ai/WebKit/tree/alarion-opencode-1.19.5-bun-v1.4.4 (upstream: https://github.com/oven-sh/WebKit/tree/d6375c72affe0f70222cdcb45012b10f0bf3a9d5) |

How these were identified, from the shipped binary: it reports `Bun v1.4.4`, and its embedded
header paths name `webkit-d6375c72affe0f70-macos`. Bun v1.4.4 pins that commit as
`WEBKIT_VERSION` in
[`scripts/build/deps/webkit.ts`](https://github.com/oven-sh/bun/blob/bun-v1.4.4/scripts/build/deps/webkit.ts),
and its prebuilt WebKit for that commit is
[`autobuild-d6375c72affe0f70222cdcb45012b10f0bf3a9d5`](https://github.com/oven-sh/WebKit/releases/tag/autobuild-d6375c72affe0f70222cdcb45012b10f0bf3a9d5).
The scripts that build it are in the Bun repository at that tag.

The Windows pack ships v1.19.5's `opencode-windows-x64` release binary (`opencode.exe`), which
reports the same `Bun v1.4.4 (38afee6c8)` and names `webkit-d6375c72affe0f70-windows-lto`, so the
same Bun and WebKit sources above apply to it.

Alarion did not modify these components. The WebKit source is too large (~13 GB of history) to
copy into this repository, so Alarion keeps it in its own fork,
[`alarion-ai/WebKit`](https://github.com/alarion-ai/WebKit), where the tag
`alarion-opencode-1.19.5-bun-v1.4.4` pins that exact commit independently of upstream. If a link
here stops working, open an issue in this repository.
