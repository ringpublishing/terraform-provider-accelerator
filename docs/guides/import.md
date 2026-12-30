---
page_title: "Importing an existing site"
subcategory: ""
description: |-
  Bring vhosts and variants made in the Accelerator panel under Terraform without changing them.
---

# Importing an existing site

Terraform can import a site made in the Accelerator panel and write its configuration for you. The
import itself changes nothing in Accelerator.

You need the provider [installed](installation.md) and configured, as in
[Getting started](getting-started.md#before-you-start).

## 1. Declare what to import

Next to your `terraform` block, write an `import` block for the vhost, its traffic and each variant:

```terraform
import {
  to = accelerator_vhost.www
  id = "www.example.com"
}

import {
  to = accelerator_vhost_traffic.www
  id = "www.example.com"
}

import {
  to = accelerator_upstream_variant.stable
  id = "www.example.com/stable"
}
```

Use the resource that matches the variant's type in the panel:

| In the panel             | Resource                                       |
| ------------------------ | ---------------------------------------------- |
| Upstream                 | `accelerator_upstream_variant`                 |
| Images                   | `accelerator_images_variant`                   |
| AWS S3                   | `accelerator_aws_s3_variant`                   |
| Redirect                 | `accelerator_redirect_variant`                 |
| Periodic Static Snapshot | `accelerator_periodic_static_snapshot_variant` |
| Static Snapshot          | `accelerator_static_snapshot_variant`          |

If they are set up, also import bot control (`accelerator_vhost_bot_control`) and traffic mirroring
(`accelerator_vhost_traffic_mirroring`) by the vhost name, and the DNS zone (`accelerator_dns_zone`)
by its name. The provider refuses to create bot control or mirroring on a vhost that already has it.

## 2. Generate the configuration

```shell
terraform init
terraform plan -generate-config-out=generated.tf
```

Terraform reads each resource and writes it to `generated.tf`. Nothing is imported or changed yet.

## 3. Review the generated code

- Remove the attributes that are `null`.
- **Fill in the secrets.** Terraform writes `null` for sensitive values, such as an origin key, an S3
  `secret_access_key` or an images `transform_key`. Set them, preferably from variables, or the apply
  would remove them.
- Replace literal names with references: every `host` with `accelerator_vhost.www.host`, and the
  variant names in the traffic with, for example, `accelerator_upstream_variant.stable.name`.
  Terraform needs them to create and delete resources in the right order.
- Add `lifecycle { create_before_destroy = true }` to the variants.
- Consider `lifecycle { prevent_destroy = true }` on the vhost, so a stray `terraform destroy` cannot
  delete a live site.

## 4. Check the plan, then import

```shell
terraform plan
```

The plan must only import: `0 to add, 0 to change, 0 to destroy`. Any other change means that the
code differs from what Accelerator has, and applying it would change the live site. Correct the code
and plan again.

One change is harmless: if you set `segmentation_type = "COOKIE"` yourself, the plan shows it being
added. Accelerator does not store the default, and applying it changes nothing.

```shell
terraform apply
```

From now on, change these resources only in Terraform: the next apply overwrites changes made in the
panel. You can delete the `import` blocks.
