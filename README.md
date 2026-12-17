# NLW Remote — Corresponding Source

This public source-only repository hosts the corresponding-source release
archives for NLW Remote, a branding derivative of OpenRMM licensed under the
GNU Affero General Public License, version 3 (AGPL-3.0-only). The full GNU
AGPL license text is in [`LICENSE`](LICENSE); upstream copyright and
third-party notices are included in each source archive.

## Published corresponding-source releases

- [NLW Remote 0.14.2-rc1 corresponding source](https://github.com/nextlevelweb/nlw-remote-source/releases/tag/nlw-remote-0.14.2-rc1) — complete
  OpenRMM v0.14.2 upstream source at commit
  `92bae654406fbd98e686dbe95e4c67372ddfb7e1`, the reviewed NLW branding
  overlay, license and notice texts, deterministic build instructions,
  expected output hashes and `MANIFEST.sha256`.

Each release attaches the deterministic `.tar.gz` archive and its `.sha256`
file. Verify with:

```bash
curl -fLO https://github.com/nextlevelweb/nlw-remote-source/releases/download/nlw-remote-0.14.2-rc1/nlw-remote-0.14.2-rc1-source.tar.gz
curl -fLO https://github.com/nextlevelweb/nlw-remote-source/releases/download/nlw-remote-0.14.2-rc1/nlw-remote-0.14.2-rc1-source.tar.gz.sha256
sha256sum -c nlw-remote-0.14.2-rc1-source.tar.gz.sha256
tar -xzf nlw-remote-0.14.2-rc1-source.tar.gz
cd nlw-remote-0.14.2-rc1-source
sha256sum -c MANIFEST.sha256
./REPRODUCE.sh
```

The archive contains no production secrets, private keys, customer data,
backups or private deployment configuration. NLW brand assets (the N mark,
white wordmark and favicon) remain NLW-owned and are not licensed for
unrelated third-party reuse; their inclusion here is solely to correspond to
the deployed branded frontend. All other source is provided under AGPL-3.0
and the licenses included in the archive.
