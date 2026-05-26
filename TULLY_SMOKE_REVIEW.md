# Tully Smoke Review Fixture

This fork-local file is used to validate Tully pull request review plumbing against Hystrix without opening upstream Netflix pull requests.

Validation goals:

- Confirm that fork-local pull requests trigger signed GitHub webhook deliveries.
- Confirm that Tully can publish a check run, summary comment, and inline review comments through the GitHub App installation.
- Confirm that repeated runs update Tully-owned outputs instead of duplicating them.
