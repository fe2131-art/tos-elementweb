# elementweb for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for elementweb 1.12.36,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/element-hq/element-web
Help / documentation: https://element.io/
Publisher: fe2131-art

## Package contents

The submitted package (`elementweb-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `elementweb-fe2131art.lang`, `elementweb-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0-or-later OR GPL-3.0-or-later OR Element Commercial License (multi-licensed; used under AGPL-3.0-or-later) licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the browser connects to the chosen Matrix homeserver (default matrix.org via https://matrix-client.matrix.org; custom homeserver URLs are allowed), sending login credentials and messages there; the default config also names identity server vector.im, integrations scalar.vector.im and scalar-staging.vector.im, Jitsi meet.element.io and room directory matrix.org. The administrator can change or remove this in config/config.json in the app data folder. Root-start exemption: the official vectorim/element-web image defaults to the unprivileged nginx user (uid 101), but the wrapper must seed and apply config/config.json in the TOS app data folder and overwrite /app/config.json, and nginx binds port 80 (upstream documents --user 0 where the runtime requires root for that)

## Licence

Upstream licence: AGPL-3.0-or-later OR GPL-3.0-or-later OR Element Commercial License (multi-licensed; used under AGPL-3.0-or-later)
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the browser connects to the chosen Matrix homeserver (default matrix.org via https://matrix-client.matrix.org; custom homeserver URLs are allowed), sending login credentials and messages there; the default config also names identity server vector.im, integrations scalar.vector.im and scalar-staging.vector.im, Jitsi meet.element.io and room directory matrix.org. The administrator can change or remove this in config/config.json in the app data folder.
