# Reporting a vulnerability

Use [GitHub’s private vulnerability report form](https://github.com/emarrero-personal/ha-fpl-published-rates/security/advisories/new) to contact the maintainers about a security issue. Include the integration and Home Assistant versions, what the issue affects, and steps to reproduce it. Keep credentials, account information, and unredacted Home Assistant diagnostics out of reports.

## Dependency updates

Keep the deployed Home Assistant instance and this integration up to date.
Home Assistant manages its own dependencies; updating this repository's test
requirements does not update an installed instance. Home Assistant 2026.11.0
includes Pillow 13.0.0, which fixes the known Pillow vulnerabilities affecting
the 12.3.0 pin in Home Assistant 2026.10.4. Upgrade Home Assistant through its
supported update process rather than installing a different Pillow version into
its environment.

The validation workflow audits runtime, test, and tooling dependencies against
current vulnerability advisories on each push, pull request, and weekly run.
A passing scan covers known package advisories for the resolved dependencies;
it does not establish that every deployed instance or operating system is secure.

## Temporary audit exception

As of 2026-12-21, Home Assistant 2026.12.3 pins `orjson==3.13.0`.
The audit reports PYSEC-2026-4403, PYSEC-2026-4404, PYSEC-2026-4405, and
PYSEC-2026-4406 without fixed versions. We accept these four findings
temporarily so validation can continue while awaiting an upstream fix.

The workflow retains the complete audit output and allows only these advisory
IDs (including aliases) for exactly `orjson==3.13.0`. Other findings, other
versions, and audit errors still fail validation. This exception does not fix
the vulnerabilities. Remove it when Home Assistant adopts a version that
addresses these advisories; review it whenever updating Home Assistant.
