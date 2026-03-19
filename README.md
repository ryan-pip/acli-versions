# acli-versions

Version tracking repository for the [Atlassian CLI (acli)](https://developer.atlassian.com/cloud/acli/).

Each git tag corresponds to an available version on the Atlassian CDN. Tags are synced automatically every 6 hours from the commit history of [atlassian/homebrew-acli](https://github.com/atlassian/homebrew-acli).

This repository exists to provide a `version_source: github_tag` target for the [aqua](https://aquaproj.github.io/) package registry entry at `acli.atlassian.com`.
