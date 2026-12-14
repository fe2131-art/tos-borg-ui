# borg-ui for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for borg-ui 2.4.12,
packaged unmodified from the official upstream Docker image.
Official site: https://borgui.com/
Help / documentation: https://github.com/karanhudia/borg-ui
Source repository: https://github.com/fe2131-art/tos-borg-ui
Publisher: fe2131-art

## Package contents

The submitted package (`borg-ui-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `borg-ui-fe2131art.lang`, `borg-ui-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-borg-ui#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-borg-ui (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package never contacts the upstream licence service: licence sync is switched off (ENABLE_STARTUP_LICENSE_SYNC=false), so no 30-day trial starts and no trial, entitlement or licence request is sent to license.borgui.com, and the instance runs the free Community plan, which covers the whole backup workflow. Error reporting to the upstream analytics service (t.borgui.com) is switched off by the package (ERROR_REPORTING_ENABLED=false). Usage analytics in the web UI itself starts on and shows an opt-out banner on first login; decline it in Settings > Preferences. The web UI fetches the plan and announcement manifests from updates.borgui.com (public JSON files, no data sent) and falls back to bundled copies when unreachable; no version check against GitHub runs. The server otherwise contacts outside systems only for things you configure yourself: Borg repositories over SSH/SFTP or cloud storage you add, remote machines you add (SSH key deployment and storage checks), notification services via Apprise (100+ services, only the ones you configure), and rclone cloud mirrors if you enable them (a paid Pro feature, not configured here). Repository passphrases are stored encrypted in the app database. Sign in as admin with the password generated on first start into data/private/admin-password.txt in the app data folder (mode 600, never printed to the log); there is no default password. The connection is plain HTTP, so keep port 19214 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Borg UI project.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package never contacts the upstream licence service: licence sync is switched off (ENABLE_STARTUP_LICENSE_SYNC=false), so no 30-day trial starts and no trial, entitlement or licence request is sent to license.borgui.com, and the instance runs the free Community plan, which covers the whole backup workflow. Error reporting to the upstream analytics service (t.borgui.com) is switched off by the package (ERROR_REPORTING_ENABLED=false). Usage analytics in the web UI itself starts on and shows an opt-out banner on first login; decline it in Settings > Preferences. The web UI fetches the plan and announcement manifests from updates.borgui.com (public JSON files, no data sent) and falls back to bundled copies when unreachable; no version check against GitHub runs. The server otherwise contacts outside systems only for things you configure yourself: Borg repositories over SSH/SFTP or cloud storage you add, remote machines you add (SSH key deployment and storage checks), notification services via Apprise (100+ services, only the ones you configure), and rclone cloud mirrors if you enable them (a paid Pro feature, not configured here). Repository passphrases are stored encrypted in the app database. Sign in as admin with the password generated on first start into data/private/admin-password.txt in the app data folder (mode 600, never printed to the log); there is no default password. The connection is plain HTTP, so keep port 19214 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Borg UI project.
