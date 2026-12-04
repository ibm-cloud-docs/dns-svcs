---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-04"

keywords:

subcollection: dns-svcs

---

{{site.data.keyword.attribute-definition-list}}

# Why is my custom resolver DNS view not working in {{site.data.keyword.dns_short}}?
{: #troubleshoot-dns-view}
{: troubleshoot}
{: support}

Learn how to resolve a custom resolver DNS view that does not work in {{site.data.keyword.dns_full}} by checking the view expression and the source IP of queries.
{: shortdesc}

A custom resolver that has a forwarding rule with a DNS view configured is not forwarding or resolving a DNS query properly.
{: tsSymptoms}

This issue is frequently encountered when the source IP of the query does not fall within the range specified by the view expression, or the view expression itself is configured incorrectly.
{: tsCauses}

To get the DNS view to work properly, take the following steps.
{: tsResolve}

* Check that the DNS view expression is configured correctly
* Verify that the source IP for the DNS query matches the view expression for which it is configured
* Verify that each of the DNS servers that the view is configured to forward the query to are:
   * reachable from the CR locations
   * set up with the zone information
