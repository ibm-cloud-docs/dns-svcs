---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-04"

keywords:

subcollection: dns-svcs

---

{{site.data.keyword.attribute-definition-list}}

# Why can't I add a permitted network in {{site.data.keyword.dns_full_notm}}?
{: #troubleshoot-add-permitted-network}
{: troubleshoot}
{: support}

Unable to add a permitted network in {{site.data.keyword.dns_full}}? Learn how to resolve the issue by making sure that each zone and network combination is unique.
{: shortdesc}

You are unable to add a permitted network.
{: tsSymptoms}

You cannot add duplicate zone and networks combinations.
{: tsCauses}

Verify that you are trying to add unique zone and networks combinations.
{: tsResolve}

For example:

- Create zone1.com with network-1
    - Create zone1.com is successful
    - Add network-1 is successful

- Create duplicate zone1.com with network-1
    - Create zone1.com is successful
    - Add network-1 fails
