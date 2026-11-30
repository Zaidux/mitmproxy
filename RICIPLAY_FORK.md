# Riciplay mitmproxy compatibility distribution

`riciplay-mitmproxy` is a temporary, independently named distribution of the
upstream `mitmproxy` Python package. It exists only to let Riciplay install the
security-fixed Tornado 6.6.1 release while upstream package metadata still caps
Tornado at 6.5.x.

## Provenance

- Upstream project: <https://github.com/mitmproxy/mitmproxy>
- Exact source base: tag `v12.3.1`, commit
  `51c1d6b2d8d3367a773411eb7a3eeccec82b3ea7`
- Compatibility proposal: <https://github.com/mitmproxy/mitmproxy/pull/8566>
- Fork source branch:
  <https://github.com/Zaidux/mitmproxy/tree/releases/riciplay-12.3.1.2>
- Distribution name: `riciplay-mitmproxy`
- Distribution version: `12.3.1.2`
- Import package and console scripts: unchanged (`mitmproxy`, `mitmdump`,
  `mitmweb`)

The fork changes package identity, version, dependency metadata, and these
provenance documents. It carries no proxy runtime-code changes relative to the
listed upstream commit. The MIT license and upstream authorship are preserved.
This policy is included in both source and wheel artifacts; wheels install it
under `share/riciplay-mitmproxy/RICIPLAY_FORK.md` in the installation prefix.

## Why it has a separate distribution name

Publishing a patched artifact as `mitmproxy 12.3.1` would conceal its origin
and cannot be done in the upstream PyPI namespace. The separate name makes the
dependency graph and maintainer explicit. Because both distributions install
the same `mitmproxy` import package and console scripts, they must **not** be
installed together. Riciplay and Riciplay MiniProxy depend on this distribution
by name and do not also depend on upstream `mitmproxy`.

## Maintenance boundary

This is a compatibility fork, not a feature fork.

- Fork revisions use `12.3.1.N` versions and remain traceable to this exact
  upstream release.
- Releases may update dependency metadata or apply an urgent upstream security
  fix required to keep the temporary distribution safe. Any runtime patch must
  be documented with its upstream commit or pull request and retested in full.
- Upstream security advisories and releases are reviewed while Riciplay still
  depends on the fork.
- Unrelated features and downstream-only behavior are out of scope.

## Return to upstream

Riciplay will stop using this distribution once an official PyPI mitmproxy
release supports a non-vulnerable Tornado version at or above 6.6.1 and passes
Riciplay's proxy, MiniProxy, launcher, clean-resolution, and audit gates.

The migration will be a normal Riciplay and MiniProxy metadata release that
replaces `riciplay-mitmproxy` with the official `mitmproxy` distribution. The
fork will then be marked retired and receive no further releases. Existing
artifacts will not be silently replaced or yanked solely because upstream has
caught up, preserving reproducible historical installs.
