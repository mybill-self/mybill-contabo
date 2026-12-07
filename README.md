# Contabo for MyBill

Contabo VPS, VDS, storage VPS and object storage through the Contabo API.

This is the official Contabo infrastructure provider for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Contabo website: https://contabo.com

## Server types

Contabo supports VPS, dedicated servers and storage through MyBill.

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Contabo** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Contabo credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Client ID | text | Yes |
| Client Secret | password | Yes |
| API User (email) | text | Yes |
| API Password | password | Yes |

- **Client ID** — Customer Control Panel → API. Shows the Client ID, Client Secret and API user.
- **API Password** — Set on the API page; this is not your login password.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-contabo/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
