# Vendored copy

This directory is a vendored, unmodified copy of a third-party skill. It is not
maintained here — all changes belong upstream.

- **Upstream:** https://github.com/Yu-0312/editorial-vision-studio
- **Commit:** `0a7365632269aa13f86dd3881086e67c4f320ef3` (2026-08-15)
- **License:** MIT — Copyright (c) 2026 Editorial Vision Studio contributors.
  See [LICENSE](LICENSE), which is retained verbatim.

`VENDORED.md` is the only file added; everything else matches upstream byte for
byte at the commit above.

## Install as a Codex skill

From the root of this repository:

```bash
mkdir -p ~/.codex/skills
cp -R editorial-vision-studio ~/.codex/skills/editorial-vision-studio
```

## Update

Re-copy from upstream and refresh the commit hash above:

```bash
git clone --depth 1 https://github.com/Yu-0312/editorial-vision-studio /tmp/evs
rm -rf editorial-vision-studio
cp -R /tmp/evs editorial-vision-studio
rm -rf editorial-vision-studio/.git
```

Then restore this file.
