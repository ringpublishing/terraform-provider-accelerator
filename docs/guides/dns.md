---
page_title: "Managing a DNS zone"
subcategory: ""
description: |-
  Host a domain's DNS zone in Accelerator and manage its records with Terraform.
---

# Managing a DNS zone

Accelerator can host the DNS zone of a domain whose site it serves. In Accelerator a zone belongs
to the vhost of the same name: the zone `example.com` is part of the vhost `example.com`.

## How records work

A zone has two kinds of records:

- **Records you manage.** `accelerator_dns_zone` owns all of them. Records added in the panel or
  through the API show up in the next plan as changes, and the apply removes them.
- **Records Accelerator adds.** An A and NS record at the apex, an A record for each vhost under the
  zone, an NS record for each sub-zone, and copies of wildcard records. They change as vhosts come
  and go. `accelerator_dns_zone` ignores them; the `accelerator_dns_zone` data source lists them,
  marked `is_virtual`.

So to serve `www.example.com` through Accelerator, create the vhost `www.example.com`. Do not add a
record for it. A record you declare with the same name and type as one Accelerator adds replaces
Accelerator's, like **Override** in the panel.

## Creating a zone

```terraform
terraform {
  required_providers {
    accelerator = {
      # Not in the Terraform Registry yet: see Installing on the provider page.
      source = "ringpublishing/accelerator"
    }
  }
}

# The site's vhosts. The zone is the apex vhost's DNS zone, so it references
# accelerator_vhost.apex: Terraform then creates the vhost before the zone.
resource "accelerator_vhost" "apex" {
  host = "example.com"
}

resource "accelerator_vhost" "www" {
  host = "www.example.com"
}

# Every record of the zone. Accelerator adds its own records for the vhosts
# above (an A record for www, the apex A and NS), so they are not listed here.
resource "accelerator_dns_zone" "example" {
  zone = accelerator_vhost.apex.host

  records = [
    { type = "MX", label = "", data = "10 mail.example.net", ttl = 3600 },
    { type = "TXT", label = "", data = "v=spf1 include:example.net -all", ttl = 3600 },
    { type = "CNAME", label = "docs", data = "example.github.io", ttl = 900 },
  ]
}

# Set these at the domain's registrar to delegate example.com to Accelerator.
data "accelerator_dns_nameservers" "example" {
  zone = accelerator_dns_zone.example.zone
}

output "nameservers" {
  value = data.accelerator_dns_nameservers.example.nameservers
}
```

The zone references `accelerator_vhost.apex`, so Terraform creates the vhost first. Without the
reference Terraform may create the zone first; creating a zone also creates its vhost when there is
none, as the panel does, and `accelerator_vhost` then fails because the vhost already exists. If you
do not manage the apex vhost in Terraform, set `zone = "example.com"` instead.

Every change is a deployment, which usually takes about two minutes and sometimes more than five. Changes to one vhost and its
zone are applied one after another.

## Delegating the domain

Set the nameservers from `accelerator_dns_nameservers` at the domain's registrar. Right after a zone
is created the API may not have them yet: the data source then stops after 10 seconds with
"Nameservers not available yet". Run the plan again later.

## Writing records

Write each record the way the API returns it. Otherwise every plan would show a change, so the plan
fails instead and shows the value to write.

| Part                             | Write                                 | Not                           |
| -------------------------------- | ------------------------------------- | ----------------------------- |
| The apex                         | `label = ""`                          | `"@"`, `"example.com."`       |
| Other names                      | `label = "www"`, relative to the zone | `"www.example.com"`, `"www."` |
| Host names in CNAME, NS, MX, SRV | `"10 mail.example.net"`, lower case   | `"10 Mail.example.net."`      |
| TXT and SPF                      | `"v=spf1 -all"`                       | `"\"v=spf1 -all\""`           |

The panel asks for a trailing dot on MX and SRV values; leave it out in Terraform.

Leave out `ttl` and the record has none, so Accelerator applies its default. The panel always sets
one, 15 minutes unless you choose another.

The plan checks only the form above. Other rules are checked by the API when you apply: which names
and TTLs are allowed, the format of each type's value, and conflicts between records, such as a
CNAME next to other records on the same name. The API reports only the last error it finds, so a
zone with several mistakes can take several applies to fix.

## Adopting a zone from the panel

Import the zone, and its vhost if you want to manage that too, and let Terraform write the
configuration:

```terraform
import {
  to = accelerator_dns_zone.example
  id = "example.com"
}
```

```shell
terraform plan -generate-config-out=generated.tf
```

The generated records are already in the form the plan accepts, and leave out the ones Accelerator
adds. Remove the attributes that are `null`, review the records, then apply: the plan should show
no changes. After that, change the zone in Terraform only.

## Private zones

Set `private = true` to make a zone private: it then resolves only from selected internal networks,
not from the internet. Leave `private` out and the zone keeps whatever it has,
so an import or a records change never makes a private zone public. Creating a private zone
together with a new vhost needs an admin key; with a Space key, create the vhost first.

Saving a zone in the Accelerator panel does not keep it private. If you set `private` in Terraform,
the next plan shows the change and the apply restores it.

## Removing a zone

Destroying `accelerator_dns_zone` removes the zone and its records. The vhost stays. When
`accelerator_dns_zone` created that vhost, Terraform warns: delete the vhost in the panel, or import
it into `accelerator_vhost` to manage it.

Remove the delegation at the registrar first, or the domain stops resolving.

## What is not managed

Which other Spaces may create vhosts under the zone is set in the panel. `accelerator_dns_zone` keeps
it as it is.
