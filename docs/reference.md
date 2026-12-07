# Contabo integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: infrastructure provider
- Slug: `contabo`
- Class: `Modules\Providers\Contabo\ContaboProvider`
- Installed path: `modules/providers/contabo/ContaboProvider.php`

## Settings

- `client_id` (text), required — Client ID. Customer Control Panel → API. Shows the Client ID, Client Secret and API user.
- `client_secret` (password), required — Client Secret
- `api_user` (text), required — API User (email)
- `api_password` (password), required — API Password. Set on the API page; this is not your login password.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
