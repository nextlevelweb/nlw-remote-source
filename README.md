# NLW Remote — Corresponding Source

This public source-only repository hosts the corresponding-source release
archives for NLW Remote, a branding derivative of OpenRMM licensed under the
GNU Affero General Public License, version 3 (AGPL-3.0-only). The full GNU
AGPL license text is in [`LICENSE`](LICENSE); upstream copyright and
third-party notices are included in each source archive.

## Published corresponding-source releases

- [NLW Remote 0.14.2-rc3 corresponding source](https://github.com/nextlevelweb/nlw-remote-source/releases/tag/nlw-remote-0.14.2-rc3) — complete
  OpenRMM v0.14.2 upstream source at commit
  `92bae654406fbd98e686dbe95e4c67372ddfb7e1`, the reviewed NLW branding
  overlay (including the compact Dutch/English customer support page with
  installation-code wording), license and notice texts, deterministic build
  instructions, expected output hashes and `MANIFEST.sha256` (2026-12-18).
- [NLW Remote 0.14.2-rc2 corresponding source](https://github.com/nextlevelweb/nlw-remote-source/releases/tag/nlw-remote-0.14.2-rc2) — previous
  reviewed customer-support-page source archive, retained for traceability of
  the earlier deployment; same pinned upstream source.
  OpenRMM v0.14.2 upstream source at commit
  `92bae654406fbd98e686dbe95e4c67372ddfb7e1`, the reviewed NLW branding
  overlay (including the clarified Dutch/English customer support page),
  license and notice texts, deterministic build instructions, expected
  output hashes and `MANIFEST.sha256` (2026-12-18).
- [NLW Remote 0.14.2-rc1 corresponding source](https://github.com/nextlevelweb/nlw-remote-source/releases/tag/nlw-remote-0.14.2-rc1) — previous
  reviewed RC-A source archive, retained for traceability of the initial
  deployment; same pinned upstream source.

Each release attaches the deterministic `.tar.gz` archive and its `.sha256`
file. Verify the current rc3 release with:

```bash
curl -fLO https://github.com/nextlevelweb/nlw-remote-source/releases/download/nlw-remote-0.14.2-rc3/nlw-remote-0.14.2-rc3-source.tar.gz
curl -fLO https://github.com/nextlevelweb/nlw-remote-source/releases/download/nlw-remote-0.14.2-rc3/nlw-remote-0.14.2-rc3-source.tar.gz.sha256
sha256sum -c nlw-remote-0.14.2-rc3-source.tar.gz.sha256
tar -xzf nlw-remote-0.14.2-rc3-source.tar.gz
cd nlw-remote-0.14.2-rc3-source
sha256sum -c MANIFEST.sha256
./REPRODUCE.sh
```

The rc1 and rc2 archives and checksums remain available at their release tags
using the same commands with `rc1` or `rc2`.

The archive contains no production secrets, private keys, customer data,
backups or private deployment configuration. NLW brand assets (the N mark,
white wordmark and favicon) remain NLW-owned and are not licensed for
unrelated third-party reuse; their inclusion here is solely to correspond to
the deployed branded frontend. All other source is provided under AGPL-3.0
and the licenses included in the archive.
