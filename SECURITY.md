# Security policy

This policy applies to every Darg Labs repository that does not have its own `SECURITY.md`.

## Reporting a vulnerability

Please report vulnerabilities privately through **GitHub private vulnerability reporting**: open the affected repository, go to the **Security** tab and choose **Report a vulnerability** (the URL is `https://github.com/darg-labs/<repository>/security/advisories/new`). Only maintainers can see the report.

Do not put vulnerability details in public issues, pull requests or discussions.

Please include:

- the repository, the affected component and the commit you tested
- steps to reproduce, ideally with a minimal configuration, scenario or seed
- the impact you expect
- a suggested fix, if you have one

We acknowledge reports on the advisory thread, keep you updated while we investigate, and credit you in the published advisory unless you prefer to stay anonymous.

## Supported versions

Most Darg Labs projects are research software without tagged releases. Fixes land on the default branch (`main`), so please reproduce issues there before reporting.

## Scope

In scope: code, configuration, CI workflows and dependency pins in Darg Labs repositories.

Out of scope: vulnerabilities in upstream dependencies themselves (please report those upstream; we will still bump affected pins), and third-party projects that are only linked from our curated lists.
