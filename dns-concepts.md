---

copyright:
  years: 2019, 2026
lastupdated: "2026-12-04"

keywords: permitted networks

subcollection: dns-svcs

---

{{site.data.keyword.attribute-definition-list}}

# Understanding DNS concepts for {{site.data.keyword.dns_full_notm}}
{: #dns-concepts}

Learn key DNS concepts and definitions that apply to {{site.data.keyword.dns_full}}, including DNS zones, permitted networks, and resource record types.
{: shortdesc}


## DNS zones
{: #what-is-zone}

A DNS zone is a collection of resource records, which belongs to a single parent instance. All resource records have the zone's domain name as a suffix. You can create, update, delete, get, and list the DNS Zones by using `curl` commands.

See [Managing DNS zones](/docs/dns-svcs?topic=dns-svcs-managing-dns-zones) to learn more about how to manage DNS zones.

## Permitted networks
{: #permitted-networks}

Permitted networks are the VPCs that can perform name resolution on the DNS Zone. It is used as an access control mechanism to guarantee that only the VPC that has been added as a permitted network can perform name resolution on the DNS zone.

See [Managing permitted networks](/docs/dns-svcs?topic=dns-svcs-managing-permitted-networks) to learn more.

## Resource records (RR)
{: #what-are-resource-records}

Resource records (RR) are entries in the DNS zone files. The most common type is an A record that provides a mapping between a name and an IPv4 address.

{{site.data.keyword.dns_short}} supports the following types of resource records:

### A (IPv4 Address Record)
{: #record-type-a}

Provides a mapping of a host to an IPv4 address.

### AAAA (IPv6 Address Record)
{: #record-type-quad-a}

Provides a mapping of a host to an IPv6 address.

### CNAME (Canonical Name)
{: #record-type-cname}

Provides a way to alias a hostname to another hostname or Canonical Name (CNAME).

### PTR (Pointer)
{: #record-type-pointer}

Enables reverse DNS lookup, from an IP address (IPv4 or IPv6) to a hostname

### MX (Mail Exchange)
{: #record-type-mx}

This record specifies the SMTP mail server for the DNS zone.

### SRV (Service Location)
{: #record-type-srv}

This record specifies the location of one or more of the servers for a specific protocol and domain.

### TXT (Text)
{: #record-type-tx}

This record is used to hold descriptive text for a given name.

### NS (Name Server)
{: #record-type-ns}

You cannot create this type of record in DNS zone, but you can query for your DNS zone. The data that is returned is statically defined and cannot be changed.

### SOA (Start of Authority)
{: #record-type-soa}

You cannot create this type of record in DNS zone, but you can query for your DNS zone. The data that is returned is statically defined and cannot be changed.
