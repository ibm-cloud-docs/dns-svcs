---

copyright:
  years: 2022, 2026
lastupdated: "2026-12-04"

keywords:

subcollection: dns-svcs

---

{{site.data.keyword.attribute-definition-list}}

# Deleting a linked zone in {{site.data.keyword.dns_full_notm}}
{: #deleting-linked-zone}

Learn how to delete a linked zone in {{site.data.keyword.dns_full}} by using the UI, CLI, or API. Follow the steps for your preferred interface.
{: shortdesc}

## Deleting a linked zone in the console
{: #ui-delete-linked-zone}
{: ui}

To delete a linked zone using the UI, take the following steps:

1. Navigate to the **Zones** section of your {{site.data.keyword.dns_short}} instance, then select the **Linked zones** tab.
1. Click the **Actions** menu ![Actions icon](../icons/action-menu-icon.svg "Actions") of the linked zone you want to delete.
1. Select **Delete linked zone**.


## Deleting a linked zone from the CLI
{: #cli-delete-linked-zone}
{: cli}

To delete a linked zone using the CLI, run the following command:

```sh
ibmcloud dns cross-account linked-zone-delete LINKED_ZONE_ID [-i, --instance INSTANCE] [--output FORMAT]
```
{: pre}

Where:

* **LINKED_ZONE_ID** is the ID of linked zone.
* **-i, --instance value** is the instance name or ID. If not set, the context instance specified by `ibmcloud dns instance-target INSTANCE` is used.
* **--output value** specifies the output format. Currently, `json` is the only supported format.

## Deleting a linked zone with the API
{: #api-delete-linked-zone}
{: api}

To delete a linked zone using the API, follow these steps:

1. Set up your API environment with the correct variables.
1. Store the following values in variables to be used in the API command:
    * `INSTANCE_ID`, which is the unique identifier of a service instance.
    * `LINKED_DNSZONE_ID` which is the unique identifier of a linked zone.
    * `IAM_TOKEN`, which is the IAM authorization token.
1. When all variables are initiated, delete the linked zone:

    ```sh
    curl -X DELETE \
        https://api.dns-svcs.cloud.ibm.com/v1/instances/$INSTANCE_ID/linked_dnszones/$LINKED_DNSZONE_ID \
        -H "Authorization: $IAM_TOKEN"
    ```
    {: pre}
