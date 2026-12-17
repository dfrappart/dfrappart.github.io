---
layout: post
title:  "When to use Network Security Perimeter"
date:   2026-12-06 18:00:00 +0200
year: 2026
categories: Network Security
---

Hi!

Back to some (Azure) network stuff today &#128526;.

We'll have a look today at Azure Network Security Perimeters.

Yes it' been out there for quite some time, and I wanted to write about it since forever. Anyway... &#128517;

The agenda today:


1. Network Security perimeters concepts
2. Testing Network Security Perimeters
3. Reflecting on NSP use cases

## 1. Network Security perimeters concepts

The name seems to say it all, network security perimeter should be about perimeter-based security right?

Somehow it is ^^.

So the idea is to propose another way of securing Azure PaaS with a network perimeter. There have been ways to secure a PaaS instance since forever, being the resource firewall or the private endpoint.  We could also add the service endpoints, but at the end we manage those in the same place as the resource firewall accept list so one could argue that it's the same &#x1F937;&#x1F3FB;&#x200D;&#x2642;&#xFE0F;

How is it working though?

First things first, we take a Network Security Perimeter (NSP) and put some PaaS resources inside it.

![illustration1](/assets/nsp/nsp001.png)

Inside the perimeter, all resources can access each other. Resources (or anything else for that matter) outside of the perimeter cannot access the resources inside.

And the resources inside cannot access anything outside the perimeter.

However, the network remain public, so it does not replace a private endpoint strategy.

If we need to allow some traffic, inbound or outbound, it is possible to manage inbound and outbound rules.

About the compatible resources, it's important to get an idea of which are compatible with NSPs. That's documented and the table below offers a summary.

| Azure service | NSP-compatible resource types / resources | Public cloud | Azure Government | Azure Bleu |
|---|---|---|---|---|
| Azure Monitor | Data collection endpoints (`Microsoft.Insights/dataCollectionEndpoints`), scheduled query rules (`Microsoft.Insights/ScheduledQueryRules`), action groups (`Microsoft.Insights/actionGroups`), and Log Analytics workspaces (`Microsoft.OperationalInsights/workspaces`) | Generally available | Not available | Unconfirmed |
| Azure AI Search | Search services (`Microsoft.Search/searchServices`) | Generally available | Not available | Unconfirmed |
| Azure App Configuration | Configuration stores (`Microsoft.AppConfiguration/configurationStores`) | Public preview | Not available | Unconfirmed |
| Azure Cosmos DB | Database accounts (`Microsoft.DocumentDB/databaseAccounts`) | Public preview | Not available | Unconfirmed |
| Azure Event Hubs | Namespaces (`Microsoft.EventHub/namespaces`) | Generally available | Not available | Unconfirmed |
| Azure Key Vault | Vaults (`Microsoft.KeyVault/vaults`) | Generally available | Generally available | Unconfirmed |
| Azure SQL Database | SQL servers (`Microsoft.Sql/servers`) | Public preview | Not available | Unconfirmed |
| Azure Storage | Storage accounts (`Microsoft.Storage/storageAccounts`) | Generally available | Generally available | Unconfirmed |
| Azure OpenAI Service | Cognitive Services accounts with the `OpenAI` kind | Public preview | Not available | Unconfirmed |
| Microsoft Foundry | Cognitive Services accounts, including the `AIServices` kind | Generally available | Generally available | Unconfirmed |
| Azure Service Bus | Namespaces (`Microsoft.ServiceBus/namespaces`) | Generally available | Not available | Unconfirmed |
| Azure Event Grid | Domains (`Microsoft.EventGrid/domains`) | Public preview | Not available | Unconfirmed |

Because I'm currently interested in sovereignty, I tried to find information regarding Bleu, the french sovereign Azure. And at this point it does not seem to be available, just so you know...

So now we want to get an idea of how we use the access rules. 
Those access rules are part of the object available with the security perimeter. At this point we just overviewed the network security perimeter as a simple resource. It's actually a little more complex than this.

We have the perimeter, and profiles that are associated to the perimeter. Those profiles are the link between the perimeter, the resources associated to the perimeters, and the access rules. Which make it looks like this.

![illustration2](/assets/nsp/nsp002.png)

The table below summarizes all this.

| Object | Role |
|---|---|
| **Perimeter** (`Microsoft.Network/networkSecurityPerimeters`) | The boundary. Network policy permits intra-perimeter access; the service's authentication and authorization requirements still apply. |
| **Profile** | A set of access rules. A perimeter can have several profiles. |
| **Access rules** | *Inbound*: allowed IP prefixes, subscription IDs, or service tags. *Outbound*: allowed FQDNs. |
| **Resource association** | Links a PaaS resource to a profile, with an **access mode**. |
| **Access mode** | `Transition` (formerly `Learning`, which is still used by the API): evaluate NSP rules first, then fall back to the resource firewall and trusted access behavior when no NSP rule allows the request. `Enforced`: only NSP rules apply to public access. |
| **Diagnostic logs** | One consistent log stream (`NSPAccessLogs`) for all associated resources. |

*We added the diagnostic logs on the table, because it's an essential part of how we use NSPs.*

There is another feature that we should mention before trying (to break &#128520;) stuff, which is called perimeter link. The documentation is available [here](https://learn.microsoft.com/en-us/azure/private-link/perimeter-links-overview), and the service is in preview for now. Also, not all services are compatible with the feature.

The perimeter link allows, as its name implies, to link together NSPs so that resources associated with both perimeters can communicate together without managing additional rules. Kind of like Vnet peered together that are automatically able to make their connected assets communicate through the extension of the `virtualnetwork` service tag.
An example could be ... No I said we would have a look at the use cases in a dedicated part so no spoiler &#128527;.

Ok let's test (and break?) stuff.

## 2. Testing Network Security Perimeters

### 2.1. Checking communication in the NSP

Our first test is to check that the services can access each other when associated to the same NSP profile. To get started, we'll add no access rule, and configure the NSP Profile in transitioning mode.

To have some traffic, we'll configure the storage account to use a key vault key in the Key Vault associated to the same NSP.

![illustration3](/assets/nsp/nsp003.png)

At this point, no rule is added so only the internal traffic is allowed by default.
We are in `Learning` mode though.

The below KQL request gives us information on the intra-NSP traffic

```bash

NSPAccessLogs
| where TimeGenerated > ago(24h)
| where TrafficType == "Intra-Perimeter"

```

![illustration4](/assets/nsp/nsp004.png)

We can clearly identify that we have mainly Key operations.

```bash

NSPAccessLogs
| where TimeGenerated > ago(24h)
| where TrafficType == "Intra-Perimeter"
| summarize count() by OperationName

```

![illustration5](/assets/nsp/nsp005.png)

Now let's have a look at the NSP traffic management.

### 2.2. Learning vs Enforced

NSPs, or rather resources associated to NSP, can be configured either in `Learning` or `Enforced` mode.

That means, in Transitioning mode, the traffic is evaluated, but not blocked. The PaaS instance Firewall kicks in then.
On the other hand, the traffic is blocked by default if we set the mode to `Enforced`.

When navigating to the portal we can view the effective configuration of one associated resource.

![illustration6](/assets/nsp/nsp006.png)

![illustration7](/assets/nsp/nsp007.png)

In Learning mode, the traffic is not blocked, but logged. Let's see some of this traffic.

Using the following request, we can see the traffic originating from my IP to the Key Vault and the Storage Account.

```bash

NSPAccessLogs
| where TimeGenerated > ago(4h)
| where TrafficType != "Intra-Perimeter"
| where ResultDirection contains "Inbound"

```

![illustration8](/assets/nsp/nsp008.png)

![illustration9](/assets/nsp/nsp009.png)

![illustration10](/assets/nsp/nsp010.png)

Let's switch to Enforced mode.

![illustration11](/assets/nsp/nsp011.png)

I tried to access both the key vault and the storage account.

The upload failed on the storage, and the list object is not working anymore, as expected.

![illustration12](/assets/nsp/nsp012.png)

![illustration13](/assets/nsp/nsp013.png)

Let's have a look at the logs.

```bash

NSPAccessLogs
| summarize count() by MatchedRule

```

We have new hits on new rules.

![illustration14](/assets/nsp/nsp014.png)

Looking into the deny rules, we can see traffic originating from outside the perimeter is now blocked, again as expected.

![illustration15](/assets/nsp/nsp015.png)

![illustration16](/assets/nsp/nsp016.png)

Internal perimeter traffic is still allowed, even if we can find a few deny hits originating from the storage account to the key vault.

![illustration17](/assets/nsp/nsp017.png)

While it may feel strange, the matched rule is somehow clear. A `DenyIfNotPerimeterAccess` seems to indicate that the traffic is denied if not originating from the perimeter. Looking further in the log entry, we can see that the storage attempts to access the key vault through its public FQDN. Also, the message is not that clear since we have `Nsp outbound evaluation was attempted, and this attempt may or may not be denied by KV` as a `ResultDescription`.

Now, if we want to correlate those events with the logs on the key vault, we can try the following requests.

```bash

AZKVAuditLogs 
| where TimeGenerated > ago(1h)
| summarize count() by CallerIpAddress

```

```bash

AZKVAuditLogs 
| where TimeGenerated > ago(1h)
| where CallerIpAddress == "<source_ip>"

```

We can find traffic originating from the storage account.

![illustration18](/assets/nsp/nsp018.png)

![illustration19](/assets/nsp/nsp019.png)

Ok fine, but now I would like to get access to my resources, so I'll add access rules.

### 2.3. Adding access rules

So let's summarize again.

Inside the perimeter, everything is allowed. In Learning mode, everything is allowed, but once we move to Enforced, we need to work on the flows that should be allowed.

For that we can use access rules. 

Those rules can be used to define inbound or outbound traffic.

We saw in the first section that inbound rules can define traffic based on IPs, Service tags or subscriptions.
We'll start with an IP based access rule

![illustration20](/assets/nsp/nsp020.png)

```bash

NSPAccessLogs
| where TimeGenerated > ago(30m)
| where TrafficType != "Intra-Perimeter"
| where ResultDirection contains "Inbound"
| where MatchedRule contains "myip"

```

![illustration21](/assets/nsp/nsp021.png)

Ok. Now let's consider an Azure SQL server that need to access the Key Vault. This server is not associated to the perimeter, for some reason.
In `Enforced` mode, we need to manage its access through another access rule.

![illustration22](/assets/nsp/nsp022.png)

To get started, we'll create an inbound access rule that allows the service tag `sql`

![illustration23](/assets/nsp/nsp023.png)

If the server is configured with TDE, we should see some traffic on the NSP.

```bash

NSPAccessLogs
| where TimeGenerated > ago(30m)
| where TrafficType != "Intra-Perimeter"
| where ResultDirection contains "Inbound"
| where MatchedRule contains "sql"

```

![illustration24](/assets/nsp/nsp024.png)

We could move further and associate the SQL server to its own NSP. Then we should add another outbound rule on this NSP to allow access to the Key Vault.

Let's do this.

![illustration25](/assets/nsp/nsp025.png)

![illustration26](/assets/nsp/nsp026.png)

![illustration27](/assets/nsp/nsp027.png)

As long as the resource is associated to the NSP in `Learning` mode, we will see the outbound traffic allowed with a default rule.

```bash

NSPAccessLogs
| where TimeGenerated > ago(30m)
| where TrafficType != "Intra-Perimeter"
| where ResultDirection contains "Outbound"

```

![illustration28](/assets/nsp/nsp028.png)

We can see that the rule allow an fqdn corresponding to the key vault domain, so we can add the proper outbound access rule.

![illustration29](/assets/nsp/nsp029.png)

Once the mode is changed to  `Enforced`, we should see the same flows, but with a different matched rule.

![illustration30](/assets/nsp/nsp030.png)


Now, while the outbound rule is quite granular, the one on the NSP to which the key vault is associated that allows sql access is way too wide.
So let's see if there is a possibility to change that.


### 2.4. Linked NSPs

The idea is to work in a way that is similar to the intra perimeter traffic, which is allowed.

There are chances that we may have more than one NSP (mmore on that in the next part), so could we allow traffic between NSP?

The answer is yes (surprised? &#128539;)

To achieve this, somehow as for the peering between vnets, we will use a (currently preview) feature called the NSP link.

As the name implies, we create a link between NSPs and the traffic between those is considered Intra-NSP, as we said, like for peered vnet.

![illustration31](/assets/nsp/nsp031.png)


Because it's in preview, we need to check a little more thoroughly the documentation, and we can find in the ARM documentation the reference that we are looking for.

```go

resource "azapi_resource" "NspLink" {
  for_each  = local.NspLinkEnabledInstances
  type      = "Microsoft.Network/networkSecurityPerimeters/links@2026-03-01"
  name      = "nsp-link-${each.key}"
  parent_id = azurerm_network_security_perimeter.SecurityPerimeterKvSta[each.key].id
  body = {
    properties = {
      autoApprovedRemotePerimeterResourceId = azurerm_network_security_perimeter.SecurityPerimeterSql[each.key].id
      description                           = "Link between NSP KvSta and SQL perimeters"
      localInboundProfiles = [
        azurerm_network_security_perimeter_profile.SecurityPerimeterProfileKvSta[each.key].name
      ]
      remoteInboundProfiles = [
        azurerm_network_security_perimeter_profile.SecurityPerimeterProfileSql[each.key].name
      ]
    }
  }

  depends_on = [
    azurerm_network_security_perimeter_association.KvNspAssociation,
    azurerm_network_security_perimeter_association.SqlNspAssociation,
    azurerm_network_security_perimeter_association.StaNspAssociation,
  ]
}

```

Once we configured the link, we get automatically new rules on the linked NSPs.

![illustration32](/assets/nsp/nsp032.png)

![illustration33](/assets/nsp/nsp033.png)

![illustration34](/assets/nsp/nsp034.png)

![illustration35](/assets/nsp/nsp035.png)

Using a query to check for cross NSP traffic, we can see the access to the key vault from the sql server.

```bash

NSPAccessLogs
| where TrafficType == "Cross-Perimeter"

```

![illustration36](/assets/nsp/nsp036.png)

And that's it for the tests. Let's move on and discuss use case.


## 3. Reflecting on NSP use cases

To this point, we saw the concepts of NSPs, and also how it works through a bunch of tests.

Now the interesting part, to determine when we could, or should, use those.

At the end that's the title of the article right &#128513;.

Network security perimeters come in a landscape where there are already quite a lot of options to secure PaaS instances.

The table below aims to position NSPs in comparison to other options.

| Capability | IP allow list (resource firewall) | Basic service endpoint | Private endpoint | **NSP alone** |
|---|---|---|---|---|
| Where configured | On each resource | VNet subnet + resource VNet rule | NIC in your VNet + DNS | Once on the perimeter, applied to many resources |
| Traffic path | Public endpoint | Azure backbone to the PaaS public endpoint | Private IP in your VNet | Public endpoint, governed centrally |
| Inbound control | Per-resource IP list | Resource-side subnet/VNet rule | Private IP reachable; public access can be disabled | IP prefixes, subscriptions, or service tags per profile |
| **Outbound control from the PaaS** | None | None | Limited | **Yes** – outbound FQDN rules |
| **Private connectivity** | No | No | **Yes** | No |
| Consistent NSP logging | No | No | Private endpoint access is logged separately | **Yes** |
| Rollout safety | Resource-specific | Resource-specific | Resource-specific | NSP `Transition` mode |
| Cost / complexity | Usually simplest | Free | Private endpoint + DNS + cost | Check current pricing |
| Works for on-prem clients | Public endpoint/IP rules | No | Yes, with private connectivity such as VPN/ExpressRoute and DNS | Yes, with public IP rules |

The main takeaway here would be that NSP is not a replacement of the private endpoint. While the latter removes public path, the former governs it. A most interesting point is that it does include the outbout traffic, something that is absolutely not included with private endpoint.

Which leads us to use case.

The main, and basic use case is to bring more governance and control on outbound traffic. 

In details, we can use, as we did for our tests, NSP to secure access to a key vault. Said key vault being in turn used for all CMK scenarios. Then, through the use of the access rule, we can consider using access rules allowing specific subscription (which is one of the only rule we did not test but the concept is not that difficult &#128526;). Another option is to define NSP per subscription, and then manage NSP link when necessary. For the scenario of CMK management, it would mean linking the appropriate Subscription's NSPs to the Key vault NSP. Remember that we do get logs for all those flows.

Now about limitation, to this day, not all services can be associated to NSPs which severely limit the previously considered scenarios. Hopefully, it will evolve in the right direction.

That'll be all, let's wrap this


## 4. Summary

The aim of this article was to get a solid understanding of the NSPs and their usage.

We saw the different modes (`Learning` vs `Enforced`), and how to manage flows with access rule.

Something that I did not show is the caution that should be applied when moving from `Learning` to `Enforced`. If the proper rules are not define, it may break stuff (Yes it did happen to me &#128517;). That could be another takeaway. Go before to Learning, test throughly, then only move to Enforced.

Another thing that I omitted is the Standard Service Endpoint. I may come to this another time, but to be honest, the article is already quite long.

So that will be all. See you soon.

