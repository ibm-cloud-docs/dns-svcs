---

copyright:
  years: 2023, 2026
lastupdated: "2026-12-04"

keywords:

subcollection: dns-svcs

---

{{site.data.keyword.attribute-definition-list}}

# Why can't I delete my {{site.data.keyword.dns_full_notm}} instance?
{: #troubleshoot-delete-instance}
{: troubleshoot}
{: support}

Learn how to resolve an error when you delete a {{site.data.keyword.dns_full}} instance because permitted networks still exist in a zone of the instance.
{: shortdesc}

You received an error when you tried to delete your {{site.data.keyword.dns_short}} instance. It might be for the following reason.
{: tsSymptoms}

## A permitted network is still in the zone
{: #permitted-network-still-in-zone}

To delete a service instance, you must first remove all permitted networks from zones within the service instance.

Remove all permitted networks in the zone's instance again.
{: tsResolve}
