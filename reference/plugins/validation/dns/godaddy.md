---
layout: plugin
plugin: 966c4c3d-1572-44c7-9134-5e2bc8fa021d
compatibility: All platforms
examples:
    -
        name: Personal access token
        cmd: '--pat vault://environment/GODADDY_PAT'
    -
        name: Classic key and secret (deprecated)
        cmd: '--apikey vault://environment/GODADDY_API_KEY --apisecret vault://environment/GODADDY_API_SECRET'
---
Use this plugin for DNS-01 validation when GoDaddy hosts your DNS records.

## Personal access token

[Create a GoDaddy personal access token](https://developer.godaddy.com/en/docs/api-users/auth/how-to)
with the `domains.domain:read` and `domains.dns:update` scopes.

* **Interactive setup** — Select GoDaddy for DNS validation. Answer **Yes** when asked
  whether to use a personal access token, then follow the secret prompt.
* **Command line** — Use `--pat` in place of both `--apikey` and `--apisecret`.
  The examples below use the [environment vault](/manual/advanced-use/secret-management).
  Make the variables available to the account that runs renewals.

## Switching an existing renewal

[GoDaddy is deprecating classic keys for the Domains API](https://developer.godaddy.com/en/docs/api-users/auth).
Upgrading simple-acme leaves your existing credentials in place.

1. Open **Manage renewals** and select the renewal.
2. Choose **Edit renewal** > **Validation**.
3. Select GoDaddy and choose the personal access token option.

If a global validation rule covers the domain, it takes precedence. Go to
**More options...** > **Manage global validation options**, select the rule and
choose **Change settings**. Configure GoDaddy with the token and choose **Save and quit**.

For unattended setup, [recreate the renewal](/manual/renewal-management#modification)
with the new credentials. Adding `--pat` to `--renew` cannot change stored settings.

## TXT record cleanup

With a token, the plugin uses Domains v3 to delete each challenge by its record ID,
preserving other TXT records with the same name.

With a classic key and secret, the plugin uses Domains v1. If multiple TXT values
share the name, it skips deletion and logs a warning. Remove only the challenge
value shown in the warning.
