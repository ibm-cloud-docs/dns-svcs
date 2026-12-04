---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-04"

keywords:

subcollection: dns-svcs

---

{{site.data.keyword.attribute-definition-list}}


# Why can't I add a VPC as a permitted network in {{site.data.keyword.dns_short}}?
{: #troubleshoot-cse-enabled}
{: troubleshoot}
{: support}

Learn how to resolve the error that occurs when you add a VPC as a permitted network in {{site.data.keyword.dns_full}} and the VPC lacks cloud service endpoints (CSE).
{: shortdesc}

You are unable to add a permitted network to a VPC.
{: tsSymptoms}

By default, only VPCs created on or after 10/09/2019 are enabled to use DNS Services.
{: tsCauses}

For VPCs created as a permitted network before that date, review [Enabling Cloud Service Endpoints](/support/pages/node/1086243) to contact IBM Support and get the VPC CSE enabled. You are then able to add this VPC for your DNS zone.
{: tsResolve}
