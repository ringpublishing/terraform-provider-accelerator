# CHANGELOG

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.1.1 - 2026-12-29
### Changed
- [@pniewiejski]: The whole-site example and the docs show how to set a certificate, because a vhost without one does not work over HTTPS.
- [@pniewiejski]: New guides: getting started, which builds a site and rolls out a new variant, and importing an existing site.
- [@pniewiejski]: The installation guide has download commands and explains the `gpg` and lock file warnings, and the docs show how to find the Space UUID.
- [@pniewiejski]: Corrected the descriptions of `endpoint_type`, `segmentation_type` after an import, and `is_acc_managed`.
- [@pniewiejski]: The docs explain the scripts Accelerator adds to pages, the server name (SNI) sent to HTTPS origins, the segmentation cookies, and who can reach each endpoint type and private DNS zones, because users could not find these.
- [@pniewiejski]: The changelog is published with each release, and the release description lists what changed.

## 0.1.0 - 2026-12-07
### Added
- [@pniewiejski]: Initial version of the Terraform provider for Ring Accelerator.
- [@pniewiejski]: Releases are published on GitHub with signed checksums, and an installation guide explains how to install them until the provider is in the Terraform Registry.
