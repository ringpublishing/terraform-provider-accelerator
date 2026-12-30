# Terraform provider for Ring Accelerator

Manages Ring Accelerator vhosts, variants, traffic and DNS with Terraform or OpenTofu, through the
Accelerator Public API.

This repository publishes the provider's releases and its user documentation. It holds no source
code.

- **Download:** the [Releases](../../releases) page. Each release has one zip per platform,
  a `SHA256SUMS` file and its GPG signature (`SHA256SUMS.sig`), made with the key in
  [`signing-key.asc`](signing-key.asc).
- **Install:** [installation guide](docs/guides/installation.md). The provider is not in the Terraform
  Registry yet, so Terraform installs it from a folder on your machine or CI runner.
- **Use:** [provider documentation](docs/index.md), with a page for each
  [resource](docs/resources) and [data source](docs/data-sources), and [guides](docs/guides).
- **Changes:** [changelog](CHANGELOG.md), also in the description of each release.

The provider needs Terraform 1.11 or later, or OpenTofu 1.11 or later.

From 1.0.0 the provider will be published to the Terraform Registry under the
same address, `ringpublishing/accelerator`, so your configurations will not need to change.
