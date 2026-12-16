# Privacy Policy — TOS Applications by Awa

This privacy policy applies to the TOS 7 applications published by Awa (including Flarum, Joomla, Gel, Kaneo, Ghostfolio, Gramps Web, GeoServer, Hermes, Homelable, Hydrodactyl, i18n Blog and related integrations).

## Data we collect

The applications do not collect, transmit or sell personal data. No account, analytics, advertising or telemetry service is used by the applications themselves.

## Data storage

All application data stays on your device:

- Docker applications store data in the application data root under the volume the user selected (for example `/Volume<N>/DockerAppData/<appid>/`).
- Deb applications store runtime data under `/usr/local/<appid>/data/` and logs under `/usr/local/<appid>/logs/`.

## Third-party sharing

No data is shared with third parties. The application only contacts upstream services that you configure yourself (for example a database container on the same device). Optional integrations (SMTP, external APIs) are disabled unless you enable and configure them.

## Retention

Data is retained until you delete it. Uninstalling the application or removing its data directory deletes the stored data.

## Your rights

You can access, export, correct or delete your data directly through the file manager or the application interface. Because no data is held by the developer, there is no separate data-processing request needed.

## Security

Applications run with dedicated non-root users where supported, inside isolated containers or systemd sandboxes with restricted write paths. No credentials are transmitted to the developer.

## Deletion channel

Uninstall the application from the TOS App Center and delete the corresponding data directory (`DockerAppData/<appid>` for Docker applications or `/usr/local/<appid>/data` for Deb applications).

## Contact

For privacy questions, contact: wangzining074@gmail.com
