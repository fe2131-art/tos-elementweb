# elementweb for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for elementweb 1.12.36-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/element-hq/element-web
Help / documentation: https://element.io/
Source repository: https://github.com/fe2131-art/tos-elementweb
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

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-elementweb#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0-or-later OR GPL-3.0-or-later OR Element Commercial License (multi-licensed; used under AGPL-3.0-or-later) licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-elementweb (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the browser connects to the chosen Matrix homeserver (default matrix.org via https://matrix-client.matrix.org; custom homeserver URLs are allowed), sending login credentials and messages there; the default config also names identity server vector.im, integrations scalar.vector.im and scalar-staging.vector.im, Jitsi meet.element.io and room directory matrix.org. The administrator can change or remove this in config/config.json in the app data folder.

## Licence

Upstream licence: AGPL-3.0-or-later OR GPL-3.0-or-later OR Element Commercial License (multi-licensed; used under AGPL-3.0-or-later)
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the browser connects to the chosen Matrix homeserver (default matrix.org via https://matrix-client.matrix.org; custom homeserver URLs are allowed), sending login credentials and messages there; the default config also names identity server vector.im, integrations scalar.vector.im and scalar-staging.vector.im, Jitsi meet.element.io and room directory matrix.org. The administrator can change or remove this in config/config.json in the app data folder.
