---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-04"

keywords:

subcollection: dns-svcs
---

{{site.data.keyword.attribute-definition-list}}

# Backing up and restoring {{site.data.keyword.dns_full_notm}} data
{: #backup-restore}

Learn how {{site.data.keyword.dns_full}} backs up your data daily, and how to restore a deleted service instance within the seven-day data retention period.
{: shortdesc}

You can also take your own backups, if needed. For IBM and customer responsibilities related to High Availability and Disaster Recovery, refer to [Understanding your responsibilities when using {{site.data.keyword.dns_full_notm}}](/docs/dns-svcs?topic=dns-svcs-responsibilities-dns-svcs#responsibilities-dns-svcs).

## Backing up {{site.data.keyword.dns_short}} data
{: #backup-data}

{{site.data.keyword.dns_short}} takes point-in-time backups of all data and saves it in the **Dallas** and **Washington, D.C.** regions. 

## Restoring a deleted service instance
{: #restoring-a-deleted-service-instance}

After you delete an instance of {{site.data.keyword.dns_short}}, you can restore the deleted service instance within the data retention period of seven days. After the seven-day period expires, the service instance is permanently deleted.

To view which service instances are available for restoration, use the `ibmcloud resource reclamations` command. To restore a deleted service instance, use the `ibmcloud resource reclamation-restore` command.

Learn more about [managing resources](/docs/account?topic=account-manage_resource).
{: note}
