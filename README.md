Mistral AI Audit Add-on for Splunk

**Download:** [mistral-ai-audit-add-on-for-splunk_110.tgz](https://github.com/zmour/TA-mistral_ai_audit_for_splunk/releases/latest)
Version 1.1.0 - Author: Ali Zemour (ali.zemour@gmail.com)

Collects the Mistral AI organization audit logs (admin API, beta): API keys, members, workspaces and settings through the vendor REST API (https://docs.mistral.ai/api/endpoint/beta/admin/audit-logs). Events are written as JSON (`sourcetype=mistral:audit`); each input keeps a checkpoint so nothing is collected twice, retries 429 and 5xx errors with backoff, and sends every call through the add-on proxy. The API key is stored encrypted in Splunk and never written to events or logs.

INSTALLATION
Install on a heavy forwarder or on the search head (Splunk Cloud: IDM or Victoria search head). Add an account with the vendor API key, set the proxy if needed, then create an input.

USAGE
- `sourcetype=mistral:audit`: audit logs.
- Default interval: 5 minutes for event logs, 1 hour for analytics.

CONFIGURATION
Configuration page (Splunk add-on standard): Account (secrets are stored encrypted in Splunk), Proxy (used by every outbound request), Logging (log level).

SUPPORT
Developer supported: ali.zemour@gmail.com

RELEASE NOTES
1.1.0
- Fixed: the time range and paging are now sent to the API, so busy periods are collected completely.
- New icons.

## License

Apache-2.0. Bundled libraries keep their own license.

## Release notes 1.1.1

- Fixed: the bundled Python libraries now work with both Python 3.9 and Python 3.13. Version 1.1.0 failed to start on Python 3.9.

## Screenshots

The values are samples.

![Inputs](.github/screenshots/1_inputs.png)

![New input](.github/screenshots/2_new_input.png)

![Account](.github/screenshots/3_account.png)

![New account](.github/screenshots/4_new_account.png)

![Proxy](.github/screenshots/5_proxy.png)
