# ezbookkeeping for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for ezbookkeeping 2.2.0,
packaged unmodified from the official upstream Docker image.
Official site: https://ezbookkeeping.mayswind.net
Help / documentation: https://github.com/mayswind/ezbookkeeping
Source repository: https://github.com/fe2131-art/tos-ezbookkeeping
Publisher: fe2131-art

## Package contents

The submitted package (`ezbookkeeping-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `ezbookkeeping-fe2131art.lang`, `ezbookkeeping-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-ezbookkeeping#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-ezbookkeeping (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: OAuth2/OIDC login, AI/LLM recognition and the MCP server are off by default and only contact a provider you configure yourself in data/ezbookkeeping.ini (sending auth requests or the text/receipt images you submit). Exchange-rate lookup (European Central Bank by default) and OpenStreetMap map tiles are fetched when you use those features. SMTP mail and S3/MinIO/WebDAV storage are used only if you configure them. Registration is open until you set enable_register = false in data/ezbookkeeping.ini and restart. Plain HTTP, trusted LAN only. No other third-party API calls, analytics or telemetry.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: OAuth2/OIDC login, AI/LLM recognition and the MCP server are off by default and only contact a provider you configure yourself in data/ezbookkeeping.ini (sending auth requests or the text/receipt images you submit). Exchange-rate lookup (European Central Bank by default) and OpenStreetMap map tiles are fetched when you use those features. SMTP mail and S3/MinIO/WebDAV storage are used only if you configure them. Registration is open until you set enable_register = false in data/ezbookkeeping.ini and restart. Plain HTTP, trusted LAN only. No other third-party API calls, analytics or telemetry.
