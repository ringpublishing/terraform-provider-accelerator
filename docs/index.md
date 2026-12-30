---
page_title: "Provider: Ring Accelerator"
description: |-
  Manages Ring Accelerator configuration of one Ring Space through the Accelerator Public API https://developer.ringpublishing.com/docs/Accelerator/reference/public-api/index.html.
  Every change is deployed to the edge before Terraform continues, which usually takes about two minutes and sometimes more than five.
---

# Ring Accelerator Provider

Manages Ring Accelerator configuration of one Ring Space through the [Accelerator Public API](https://developer.ringpublishing.com/docs/Accelerator/reference/public-api/index.html).

Every change is deployed to the edge before Terraform continues, which usually takes about two minutes and sometimes more than five.

New to the provider? Follow [Getting started](guides/getting-started.md). The other guides cover
[installing](guides/installation.md), [importing an existing site](guides/import.md) and
[DNS zones](guides/dns.md).

## Installing

The provider needs Terraform 1.11 or later, or OpenTofu 1.11 or later.

```terraform
terraform {
  required_version = ">= 1.11"

  required_providers {
    accelerator = {
      source = "ringpublishing/accelerator"
    }
  }
}
```

The provider is not in the Terraform Registry yet. Until it is, each version is a GitHub release
at [github.com/ringpublishing/terraform-provider-accelerator](https://github.com/ringpublishing/terraform-provider-accelerator/releases),
and Terraform installs it from a folder that holds the downloaded zip: see
[Installing the provider](guides/installation.md). From 1.0.0 the provider will be in the
registry under the same address, so the block above will not change.

**Pinning a prerelease.** A version constraint such as `~> 0.1` or `>= 0.1.0` never matches a
prerelease. To use one, pin it exactly, for example `version = "0.1.0-alpha.1"`.

## Authentication

The provider signs in with the
[API key and secret](https://help.ringpublishing.com/docs/ManagementConsole/howto/manage-api-keys.html)
of a Ring Management Console application that has access to the Accelerator module, and manages the Ring Space named by `space_uuid`. Keep the
credentials out of your configuration: set `RING_ACCELERATOR_API_KEY` and `RING_ACCELERATOR_API_SECRET` in
the environment.

To find the Space UUID, list the clients the key may use, with the key and secret as the user name and
password:

```shell
curl -u "$RING_ACCELERATOR_API_KEY:$RING_ACCELERATOR_API_SECRET" \
  https://api.accelerator.dreamlab.pl/0.9/clients
```

The Space UUID is the `ringSpaceUuid` of the client, not its `id` or `ringClientUuid`:

```json
[
  {
    "id": "0123456789abcdef0123456789abcdef01234567",
    "url": "https://api.accelerator.dreamlab.pl/0.9/clients/0123456789abcdef0123456789abcdef01234567",
    "ringClientUuid": "11111111-1111-1111-1111-111111111111",
    "ringSpaceUuid": "00000000-0000-0000-0000-000000000000"
  }
]
```

Set it as `space_uuid` or in `RING_ACCELERATOR_SPACE_UUID`. With `TF_LOG=INFO`, the provider logs the Accelerator client it resolved the
Space to.

```terraform
# Credentials come from the RING_ACCELERATOR_API_KEY and RING_ACCELERATOR_API_SECRET
# environment variables, so they stay out of the configuration.
provider "accelerator" {
  space_uuid = "00000000-0000-0000-0000-000000000000"

  # Optional: the comment every deployment of this configuration carries.
  deployment_comment = "terraform: example-site"
}
```

## A whole site

A site is a vhost, one or more variants, and the traffic split between them. Point your DNS at
the vhost's `cname`, unless the domain's DNS zone is hosted in Accelerator (see DNS zones below).

```terraform
terraform {
  required_providers {
    accelerator = {
      # Not in the Terraform Registry yet: see Installing on the provider page.
      source = "ringpublishing/accelerator"
    }
  }
}

# A whole site: a vhost, two variants and the traffic split between them.
resource "accelerator_vhost" "www" {
  host = "www.example.com"

  # Without a certificate the site works over HTTP only. Copy the ID of one that covers
  # this host from Server Certificates in the Accelerator panel.
  ssl = {
    cert          = "0123456789abcdef0123456789abcdef"
    viewer_policy = "redirectToHttps"
  }
}

resource "accelerator_upstream_variant" "stable" {
  host = accelerator_vhost.www.host
  name = "stable"

  upstreams = {
    primary = {
      type     = "http"
      protocol = "https"
      ips      = [{ host = "origin.example.net", port = 443 }]
      headers  = { host = "origin.example.net" }
    }
  }

  # Terraform moves traffic away before it deletes this variant. To replace the
  # variant, change its name: the new one is created first, so it cannot reuse
  # the old name.
  lifecycle {
    create_before_destroy = true
  }
}

resource "accelerator_upstream_variant" "canary" {
  host = accelerator_vhost.www.host
  name = "canary"

  upstreams = {
    primary = {
      type     = "http"
      protocol = "https"
      ips      = [{ host = "canary.example.net", port = 443 }]
      headers  = { host = "canary.example.net" }
    }
  }

  lifecycle {
    create_before_destroy = true
  }
}

resource "accelerator_vhost_traffic" "www" {
  host = accelerator_vhost.www.host

  traffic = [
    { variant = accelerator_upstream_variant.stable.name, share = 95 },
    { variant = accelerator_upstream_variant.canary.name, share = 5 },
  ]
}

# Point your DNS record for www.example.com at this name.
output "cname" {
  value = accelerator_vhost.www.cname
}
```

Things to know:

- **HTTPS needs a certificate.** A vhost without `ssl` answers over HTTP only, and HTTPS connections
  to it fail. The provider does not manage certificates: add one under **Server Certificates** in the
  Accelerator panel and set its ID in `ssl.cert`. A Let's Encrypt certificate can be issued only for
  a vhost that is already running, with its DNS domain configured in Accelerator: apply without `ssl`
  first, create the certificate in the panel, then add `ssl` and apply again. See
  [SSL and mTLS](https://developer.ringpublishing.com/docs/Accelerator/topics/shield-security/ssl-and-mtls.html).
- **Every change is deployed before Terraform continues**, which usually takes about two
  minutes per resource, and sometimes more than five. Changes to a vhost, its traffic, mirroring, bot control and DNS zone
  are applied one after another, because they share one version; variants are deployed in
  parallel.
- **Timeouts.** Each create, update and delete may take 20 minutes by default; time spent waiting
  for another change to the same vhost does not count. Set a `timeouts` block on a resource to
  change it. A timeout does not undo the change: the API has no failed state, so the deployment
  may still finish. Run `terraform apply` again to finish the change.
- **Development variants.** An upstream variant with `is_development = true` never gets traffic, so it cannot
  be in `accelerator_vhost_traffic`. To see it on the vhost's domain, use **Force as current for
  me** or **Copy link to force** on the variant in the Accelerator panel, or the Accelerator
  bookmarklet; see [Development variant](https://developer.ringpublishing.com/docs/Accelerator/topics/development/development-variant/index.html).
- **Reference variants from `accelerator_vhost_traffic`** (`accelerator_upstream_variant.stable.name`),
  not by literal names, and set `create_before_destroy` on variants. Terraform then creates a
  variant before it gets traffic, and moves traffic away before it deletes a variant.
- **Replacing a variant needs a new name.** A variant name is unique within its vhost, so with
  `create_before_destroy` a replacement under the same name (a tainted variant, or
  `terraform apply -replace`) fails: the new variant cannot be created while the old one exists.
  Run `terraform untaint` to keep the variant, or give it a new name to replace it.
- **Deleting.** Terraform deletes a vhost only once it has no variants left. It refuses, and names them, when some
  remain, for example ones created in the panel. A variant is deleted only once nothing uses it:
  not the traffic, bot control, traffic mirroring, an experiment, emergency or failover. Deleting
  `accelerator_vhost_traffic` empties the vhost's traffic, so the vhost answers 404 until traffic is
  set again; `terraform destroy` therefore takes the site down in order: traffic, variants, vhost.
  Deleting a variant that is still in use fails and names what uses it.
- **Variants removed by Accelerator.** Accelerator can remove variants on its own, for example
  development variants under its retention policy. Set `can_hibernate = true` (*persistent* in the
  panel) to keep one; each vhost allows a limited number. When a variant is gone, the next plan
  creates it again.
- **Terraform overwrites changes made elsewhere.** A change Terraform applies replaces what was
  set in the panel or by another writer, including a change made between the plan and the apply.
  A variant update sends the whole variant as Terraform read it when it planned, so this also
  applies to attributes in `ignore_changes`. The exception is the vhost settings only Accelerator
  administrators can change (the cache bucket, CloudFront and the other `cdn` settings, edge IPs
  and slicing): no resource changes or removes them, even with an admin API key.
- **Variables in variants.** Variant `variables` are referenced as `${var_<key>}`. Inside a Terraform
  string, write `$${var_<key>}`, or Terraform reads it as its own interpolation.
- **Traffic mirroring.** A mirroring target cannot have traffic. Add `depends_on` on
  `accelerator_vhost_traffic` to `accelerator_vhost_traffic_mirroring`. To give a target traffic,
  stop mirroring to it in one apply and give it traffic in the next.
- **Bot control and mirroring set up in the panel.** Import them before you manage them with
  `accelerator_vhost_bot_control` or `accelerator_vhost_traffic_mirroring`: creating either on a
  vhost that already has that setting fails, so the panel's setup is never overwritten. Then edit
  them in Terraform only.
- **DNS zones own their whole record set.** `accelerator_dns_zone` removes records added outside
  Terraform. The records Accelerator adds itself (the apex A and NS, and records for vhosts and
  sub-zones under the zone, marked `is_virtual` by the `accelerator_dns_zone` data source) are
  not part of that set, so an imported zone with no records plans no changes. A zone and its vhost
  are one object in Accelerator: creating a zone also creates its vhost when there is none, as the
  panel does; destroying the zone keeps the vhost, and deleting the vhost deletes the zone. To
  manage both, set `zone = accelerator_vhost.<name>.host`. Write records as the API returns them:
  `""` for the apex, host names without the trailing dot, TXT without quotes.
  Read the nameservers to set at the registrar with `accelerator_dns_nameservers`. The
  [Managing a DNS zone](guides/dns.md) guide covers the details.
- **Emergency and failover.** Terraform refuses to change a vhost or its traffic while emergency or
  failover traffic is active. Turn it off in the Accelerator panel first.
- **Secrets in state.** The API returns origin and bucket keys, and the bot control secret key, in
  plain text, so they are stored in the Terraform state, marked sensitive. Protect your state, and
  prefer role-based access where a resource offers it. Dev-tunnel tokens are never stored.

## Adopting an existing configuration

Terraform can import vhosts and variants made in the Accelerator panel and write their configuration
for you: see [Importing an existing site](guides/import.md).

<!-- schema generated by tfplugindocs -->
## Schema

### Optional

- `api_key` (String, Sensitive) API key of a Ring Management Console application with access to the Accelerator module. Can also be set with the `RING_ACCELERATOR_API_KEY` environment variable.
- `api_secret` (String, Sensitive) Secret of the API key. Can also be set with the `RING_ACCELERATOR_API_SECRET` environment variable.
- `api_url` (String) Base URL of the Public API, including the version. Defaults to `https://api.accelerator.dreamlab.pl/0.9`. Can also be set with the `RING_ACCELERATOR_API_URL` environment variable.
- `deployment_comment` (String) Comment stored on every deployment the provider starts, for example a pipeline run URL.
- `space_uuid` (String) UUID of the Ring Space whose Accelerator configuration the provider manages. Can also be set with the `RING_ACCELERATOR_SPACE_UUID` environment variable.
