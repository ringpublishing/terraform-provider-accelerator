---
page_title: "Installing the provider"
subcategory: ""
description: |-
  Download a release of the provider from GitHub and make Terraform or OpenTofu install it from a folder on your machine or CI runner.
---

# Installing the provider

The provider is not in the Terraform Registry yet. Until it is, each version is published as a
GitHub release at
[github.com/ringpublishing/terraform-provider-accelerator/releases](https://github.com/ringpublishing/terraform-provider-accelerator/releases),
and Terraform installs it from a folder that holds the downloaded zip. Your configuration uses the
same address the registry will use, so it needs no change when the provider moves to the registry.

You need Terraform 1.11 or later, or OpenTofu 1.11 or later.

## 1. Declare the provider

```terraform
terraform {
  required_version = ">= 1.11"

  required_providers {
    accelerator = {
      source  = "ringpublishing/accelerator"
      version = "~> 0.1"
    }
  }
}
```

## 2. Download a release

Each release has these files, with `<version>` without the leading `v` (for example `0.1.0`):

| File                                                     | What it is                                       |
| -------------------------------------------------------- | ------------------------------------------------ |
| `terraform-provider-accelerator_<version>_<os>_<arch>.zip` | The provider for one platform. Do not unpack it |
| `terraform-provider-accelerator_<version>_SHA256SUMS`     | SHA-256 checksums of the zips                    |
| `terraform-provider-accelerator_<version>_SHA256SUMS.sig` | GPG signature of the checksums file              |

Platforms: `<os>` is `linux`, `darwin` (macOS), `windows` or `freebsd`; `<arch>` is `amd64` or
`arm64` (Apple silicon is `darwin_arm64`). Download the zip of every platform that will run
Terraform with your configuration, for example your laptop and your CI runners.

Check the zips before you use them:

```shell
# The checksums must match.
shasum -a 256 --ignore-missing -c terraform-provider-accelerator_0.1.0_SHA256SUMS

# The checksums must be signed by the release key. Import the key once, from
# signing-key.asc in the release repository.
gpg --import signing-key.asc
gpg --verify terraform-provider-accelerator_0.1.0_SHA256SUMS.sig terraform-provider-accelerator_0.1.0_SHA256SUMS
```

On Linux, `sha256sum --ignore-missing -c` does the same as `shasum -a 256`.

## 3. Put the zip where Terraform looks for it

Choose one of the two ways below. Both put the zip, unchanged, in a folder laid out as
`<host>/ringpublishing/accelerator/`, where `<host>` is `registry.terraform.io` for Terraform and
`registry.opentofu.org` for OpenTofu.

### On your own machine: the plugins folder

Terraform and OpenTofu check a plugins folder in your home directory before they go to a
registry, without any configuration. Copy the zip there:

| CLI       | System          | Folder                                                                         |
| --------- | --------------- | ------------------------------------------------------------------------------ |
| Terraform | macOS and Linux | `~/.terraform.d/plugins/registry.terraform.io/ringpublishing/accelerator/`       |
| Terraform | Windows         | `%APPDATA%\terraform.d\plugins\registry.terraform.io\ringpublishing\accelerator\` |
| OpenTofu  | macOS and Linux | `~/.terraform.d/plugins/registry.opentofu.org/ringpublishing/accelerator/`       |
| OpenTofu  | Windows         | `%APPDATA%\terraform.d\plugins\registry.opentofu.org\ringpublishing\accelerator\` |

```shell
mkdir -p ~/.terraform.d/plugins/registry.terraform.io/ringpublishing/accelerator
cp terraform-provider-accelerator_0.1.0_darwin_arm64.zip \
  ~/.terraform.d/plugins/registry.terraform.io/ringpublishing/accelerator/
```

This works only while your CLI configuration (`~/.terraformrc`, `terraform.rc` on Windows, or the
file `TF_CLI_CONFIG_FILE` names) has no `provider_installation` block. If it has one, use the
mirror below instead.

### For a team or CI: a filesystem mirror

Keep the zips in any folder, for example one your CI job fills or a shared drive, and tell
Terraform to install this provider from it. In the CLI configuration file:

```terraform
provider_installation {
  filesystem_mirror {
    path    = "/opt/terraform-mirror"
    include = ["registry.terraform.io/ringpublishing/accelerator"]
  }
  direct {
    exclude = ["registry.terraform.io/ringpublishing/accelerator"]
  }
}
```

The zips then go in `/opt/terraform-mirror/registry.terraform.io/ringpublishing/accelerator/`.
For OpenTofu, write `registry.opentofu.org` instead of `registry.terraform.io`, in the block and in
the folder. Every other provider still comes from the registry.

A CI job can download the release and point Terraform at it like this (a Linux runner):

```shell
VERSION=0.1.0
NAME="terraform-provider-accelerator_${VERSION}"
URL="https://github.com/ringpublishing/terraform-provider-accelerator/releases/download/v${VERSION}"
MIRROR="$RUNNER_TEMP/terraform-mirror"
DEST="$MIRROR/registry.terraform.io/ringpublishing/accelerator"

mkdir -p "$DEST" download
curl -fsSL -o "download/${NAME}_linux_amd64.zip" "$URL/${NAME}_linux_amd64.zip"
curl -fsSL -o "download/${NAME}_SHA256SUMS" "$URL/${NAME}_SHA256SUMS"
(cd download && sha256sum --ignore-missing -c "${NAME}_SHA256SUMS")
mv "download/${NAME}_linux_amd64.zip" "$DEST/"

cat > "$RUNNER_TEMP/terraform.rc" <<EOF
provider_installation {
  filesystem_mirror {
    path    = "$MIRROR"
    include = ["registry.terraform.io/ringpublishing/accelerator"]
  }
  direct {
    exclude = ["registry.terraform.io/ringpublishing/accelerator"]
  }
}
EOF
export TF_CLI_CONFIG_FILE="$RUNNER_TEMP/terraform.rc"
```

In GitHub Actions, write the variable to `$GITHUB_ENV` instead of exporting it, so the next steps
see it.

## 4. Initialize and lock

```shell
terraform init
```

`terraform init` reports the provider as `(unauthenticated)`: Terraform checks signatures only for
providers it downloads from a registry. The checks in step 2 do that job.

`init` writes the checksum of your platform's zip to `.terraform.lock.hcl`. Commit that file. If
the configuration also runs on other platforms, put their zips in the folder and record them all,
or `terraform init` there fails with a checksum error:

```shell
terraform providers lock \
  -fs-mirror="$HOME/.terraform.d/plugins" \
  -platform=darwin_arm64 -platform=linux_amd64 \
  ringpublishing/accelerator
```

With OpenTofu, run `tofu providers lock` with the same options. The command adds to the checksums
already in the lock file.

## Upgrading

Put the new version's zip next to the old one, change the `version` constraint if it excludes the
new version, and run `terraform init -upgrade`. Then lock the other platforms again, as in step 4.

## When the provider is in the Terraform Registry

From version 1.0.0 the provider will be published to the Terraform Registry under the same address,
`ringpublishing/accelerator`. To switch, delete the zips from the plugins folder or remove the
mirror from your CLI configuration, then run `terraform init -upgrade`. The configuration stays as
it is.

## Troubleshooting

| Message from `terraform init`                                                        | Cause                                                                                                                                                                |
| ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `provider registry registry.terraform.io does not have a provider named ringpublishing/accelerator` | Terraform did not find the zip: check the folder path, that the zip is not unpacked or renamed, and that no `provider_installation` block hides the plugins folder |
| `no available releases match the given constraints`                                  | The folder has no zip for your platform, or none whose version matches the `version` constraint                                                                      |
| `the current package ... doesn't match any of the checksums previously recorded`     | The lock file has no checksum for this platform: run `terraform providers lock` for it, as in step 4                                                                  |
