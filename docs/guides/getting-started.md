---
page_title: "Getting started"
subcategory: ""
description: |-
  Build a site on Accelerator with Terraform: a vhost, a variant and its traffic, then HTTPS and a gradual rollout.
---

# Getting started

This guide builds the site `www.example.com`, served from `origin.example.net`, then adds HTTPS and
moves users to a new origin step by step. To bring a site that already exists under Terraform, see
[Importing an existing site](import.md).

Every apply deploys straight to Accelerator's edge servers. Try this on a domain that has no users
yet.

## Before you start

You need:

- the provider, [installed](installation.md) on your machine;
- an API key and its secret for the Accelerator module of your Space, from
  [Ring Management Console](https://help.ringpublishing.com/docs/ManagementConsole/howto/manage-api-keys.html);
- the UUID of your Space: see [Authentication](../index.md#authentication).

Put them in the environment, so they stay out of your configuration:

```shell
export RING_ACCELERATOR_API_KEY="<key>"
export RING_ACCELERATOR_API_SECRET="<secret>"
export RING_ACCELERATOR_SPACE_UUID="<Space UUID>"
```

With all three set, the configuration needs no `provider` block.

## 1. Create the site

A site is a vhost, at least one variant, and the traffic that sends users to it. Save this as
`main.tf`:

```terraform
terraform {
  required_version = ">= 1.11"

  required_providers {
    accelerator = {
      # Not in the Terraform Registry yet: see Installing the provider.
      source  = "ringpublishing/accelerator"
      version = "~> 0.1"
    }
  }
}

resource "accelerator_vhost" "www" {
  host = "www.example.com"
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

      # Optional: adds a header to every response, so you can see which variant answered.
      response_headers_override = { "x-variant" = "stable" }
    }
  }

  lifecycle {
    create_before_destroy = true
  }
}

resource "accelerator_vhost_traffic" "www" {
  host = accelerator_vhost.www.host

  traffic = [
    { variant = accelerator_upstream_variant.stable.name, share = 100 },
  ]
}

output "cname" {
  value = accelerator_vhost.www.cname
}
```

```shell
terraform init
terraform apply
```

Terraform creates the vhost, then the variant, then the traffic, and waits for each deployment. The
whole apply can take several minutes.

## 2. Check it and point your DNS

You can test the site before you change any DNS record, by connecting to the `cname` output
directly:

```shell
curl -s -o /dev/null -D - \
  --connect-to "www.example.com:80:$(terraform output -raw cname):80" \
  http://www.example.com/
```

The response has the header `x-variant: stable`. When the site works, point the DNS record of
`www.example.com` at the `cname` output. If the domain's DNS zone is hosted in Accelerator, skip
this: Accelerator adds the record itself ([Managing a DNS zone](dns.md)).

## 3. Turn on HTTPS

So far the site answers over HTTP only. Add a certificate that covers `www.example.com` under
**Server Certificates** in the Accelerator panel, copy its ID, and set it on the vhost:

```terraform
resource "accelerator_vhost" "www" {
  host = "www.example.com"

  ssl = {
    cert          = "0123456789abcdef0123456789abcdef"
    viewer_policy = "redirectToHttps"
  }
}
```

A Let's Encrypt certificate can be issued only once the vhost is running, with its DNS domain
configured in Accelerator. If you already have a certificate, you can set `ssl` in step 1.

## 4. Roll out a new variant

To try a new origin on a few users, add a second variant:

```terraform
resource "accelerator_upstream_variant" "canary" {
  host = accelerator_vhost.www.host
  name = "canary"

  upstreams = {
    primary = {
      type     = "http"
      protocol = "https"
      ips      = [{ host = "canary.example.net", port = 443 }]
      headers  = { host = "canary.example.net" }

      response_headers_override = { "x-variant" = "canary" }
    }
  }

  lifecycle {
    create_before_destroy = true
  }
}
```

and give it 5% of them:

```terraform
resource "accelerator_vhost_traffic" "www" {
  host = accelerator_vhost.www.host

  traffic = [
    { variant = accelerator_upstream_variant.stable.name, share = 95 },
    { variant = accelerator_upstream_variant.canary.name, share = 5 },
  ]
}
```

To check the split, send requests without cookies: each one counts as a new user.

```shell
for i in $(seq 100); do
  curl -s -o /dev/null -D - https://www.example.com/ | grep -i '^x-variant'
done | sort | uniq -c
```

Expect about 95 and 5, not exactly. A user who keeps their cookies, as a browser does, stays on the
same variant: Accelerator stores the user's segment in the `acc_segment` cookie. Raise the canary's
share step by step and keep the order of the list: then users only move from `stable` to `canary`,
never back.

## 5. Remove the old variant

When the canary is ready, do this in one change: set its share to `100`, and delete `stable`'s entry
in `traffic` and its resource. Because of `create_before_destroy`, Terraform moves the traffic first
and deletes the variant after.

## Next steps

- [Things to know](../index.md#a-whole-site) before you manage a live site: how deletes, replacements
  and changes made in the panel work.
- [accelerator_upstream_variant](../resources/upstream_variant.md) has all the settings of a variant:
  caching, proxies, redirects, security headers and more.
- The Terraform state holds secrets, such as origin keys. Keep it in a backend with restricted
  access.
