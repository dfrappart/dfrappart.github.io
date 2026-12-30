---
layout: post
title:  "Custom Network Peering"
date:   2026-12-30 18:00:00 +0200
year: 2026
categories: Network Security
---

Hello!

Before the end of the year, I wanted to have a look at the last Azure Vnet peering options.
There's been some new stuff, and I thought looking a bit into it to clarify the topic could not be a bad thing, so here I am 
The agenda today:


1. A rapid review of Vnet peering 
2. Subnet peering
3. IPv6 only peering

## 1. A rapid review of Vnet peering

Before looking to new stuff, I guess it could be useful to do a little reminder of what the peering does, and what we can configure.

To understand peering, we need to go back to the basic Virtual network.

As many already know, the virtual network provides a private address space to which different kind of Azure services can connect and thus be isolated from the outside.

As long as everything fits into one Vnet, it's simple, but usually, we need more than one (Vnet) quite rapidly and that's where we can use peering.

Basically, peering is just connecting Vnets together to somehow extend the private network space of a Vnet. It brings connectivity between 2 peered Vnets.

Fine.

In the real world, there are a bit more behind that.

Technically, a peering is actually a bidirectional connection, so we need to configure the connection on both networks.

![illustration1](/assets/custompeering/custompeering001.png)

Before the peering, A VM Nic in one isolated network should have a route table looking like this.

```bash

➜  ~ az network nic show-effective-route-table -g <resource-group> -n <nic-name> -o table
Source    State    Address Prefix    Next Hop Type    Next Hop IP
--------  -------  ----------------  ---------------  -------------
Default   Active   172.24.0.0/24     VnetLocal
Default   Active   0.0.0.0/0         Internet
Default   Active   10.0.0.0/8        None
Default   Active   127.0.0.0/8       None
Default   Active   100.64.0.0/10     None
Default   Active   172.16.0.0/12     None
Default   Active   25.176.0.0/13     None
Default   Active   25.152.0.0/14     None
Default   Active   25.184.0.0/14     None
Default   Active   25.4.0.0/14       None
Default   Active   25.148.0.0/15     None
Default   Active   198.18.0.0/15     None
Default   Active   25.150.0.0/16     None
Default   Active   25.156.0.0/16     None
Default   Active   25.159.0.0/16     None
Default   Active   40.109.0.0/16     None
Default   Active   192.168.0.0/16    None
Default   Active   104.147.0.0/16    None
Default   Active   157.59.0.0/16     None
Default   Active   40.108.0.0/17     None
Default   Active   104.146.0.0/17    None
Default   Active   23.103.0.0/18     None
Default   Active   20.35.252.0/22    None

```

For reference, the available parameters for the peering are listed in the table below.

| AzureRM argument | Min AzureRM | AzAPI / ARM property | Min ARM API | Meaning and constraints |
| --- | --- | --- | --- | --- |
| `name` | 4.0.0 | `name` | 2016-06-01 | Required peering name, unique within the local VNet. AzureRM replaces the resource if changed. |
| `resource_group_name` | 4.0.0 | `parent_id` | N/A | Required local VNet resource group for AzureRM; AzAPI instead uses the **full local VNet ID** as `parent_id`. AzureRM replaces the resource if changed. |
| `virtual_network_name` | 4.0.0 | `parent_id` | N/A | Required local VNet name for AzureRM; included in the AzAPI parent ID. AzureRM replaces the resource if changed. |
| `remote_virtual_network_id` | 4.0.0 | `remoteVirtualNetwork.id` | 2016-06-01 | Required full resource ID of the remote VNet. AzureRM replaces the peering if changed. |
| `allow_virtual_network_access` | 4.0.0 | `allowVirtualNetworkAccess` | 2016-06-01 | `true` (AzureRM default): allow the local VNet to access the remote VNet through this peering. `false`: block access through this peering. Configure both sides for normal bidirectional connectivity; NSGs and other controls still apply. |
| `allow_forwarded_traffic` | 4.0.0 | `allowForwardedTraffic` | 2016-06-01 | `true`: allow the local VNet to receive traffic forwarded by an appliance in the remote VNet. `false` (AzureRM default): do not allow that forwarded traffic; direct VNet traffic is controlled separately. Configure routing and the forwarding appliance separately. |
| `allow_gateway_transit` | 4.0.0 | `allowGatewayTransit` | 2016-06-01 | Permit the remote VNet to use this VNet's gateway or route server for transit; AzureRM defaults to `false`. The remote side must enable `use_remote_gateways`. |
| `use_remote_gateways` | 4.0.0 | `useRemoteGateways` | 2016-06-01 | Use the remote VNet's gateway or route server; AzureRM defaults to `false`. The remote side must allow gateway transit. Only one peering per local VNet may use a remote gateway, and the local VNet cannot already have its own gateway. |
| `peer_complete_virtual_networks_enabled` | 4.0.0 | `peerCompleteVnets` | 2023-11-01 | Peer the complete VNet address spaces when `true`; AzureRM defaults to `true` and replaces the peering if changed. Set to `false` for selected-subnet peering. |
| `local_subnet_names` | 4.0.0 | `localSubnetNames` | 2023-11-01 | List of existing local subnet **names** selected for subnet peering. |
| `remote_subnet_names` | 4.0.0 | `remoteSubnetNames` | 2023-11-01 | List of existing remote subnet **names** selected for subnet peering. Reverse the local and remote lists on the other peering. |
| `only_ipv6_peering_enabled` | 4.0.0 | `enableOnlyIPv6Peering` | 2023-11-01 | IPv6-only peering; the referenced schemas describe this in terms of subnet peering. AzureRM replaces the peering if changed. See section 3 for whole-VNet CLI guidance and preview prerequisites. |
| — | — | `doNotVerifyRemoteGateways` | 2020-08-01 | Boolean controlling verification of the remote gateway's provisioning state. The API reference provides no default or detailed usage guidance; leave it unset unless the specific scenario is documented and verified. |
| `triggers` | 4.0.0 | — | N/A | Optional map of values whose changes trigger an AzureRM update to sync routes from the remote VNet. For example, track the remote VNet's address-space list. This is Terraform provider behavior, not an ARM property. |

Notice the `allow_virtual_network_access` parameter.

This parameter is actually enabled by default when we create a peering from the portal, as shown on the previous print screen.

Ok, now we create a peering between our 2 vnets.

After the peering, because it's just a Vnet extension, we should see the below result.

```bash

➜  ~ az network nic show-effective-route-table -g <resource-group> -n <nic-name> -o table
Source    State    Address Prefix    Next Hop Type    Next Hop IP
--------  -------  ----------------  ---------------  -------------
Default   Active   172.24.0.0/24     VnetLocal
Default   Active   172.25.0.0/24     VNetPeering
Default   Active   0.0.0.0/0         Internet
Default   Active   10.0.0.0/8        None
Default   Active   127.0.0.0/8       None
Default   Active   100.64.0.0/10     None
Default   Active   172.16.0.0/12     None
Default   Active   25.176.0.0/13     None
Default   Active   25.152.0.0/14     None
Default   Active   25.184.0.0/14     None
Default   Active   25.4.0.0/14       None
Default   Active   25.148.0.0/15     None
Default   Active   198.18.0.0/15     None
Default   Active   25.150.0.0/16     None
Default   Active   25.156.0.0/16     None
Default   Active   25.159.0.0/16     None
Default   Active   40.109.0.0/16     None
Default   Active   192.168.0.0/16    None
Default   Active   104.147.0.0/16    None
Default   Active   157.59.0.0/16     None
Default   Active   40.108.0.0/17     None
Default   Active   104.146.0.0/17    None
Default   Active   23.103.0.0/18     None
Default   Active   20.35.252.0/22    None

```

On a VM's Nic in the peered network, we get the following result.

```bash

➜  ~ az network nic show-effective-route-table -g <resource-group> -n <nic-name> -o table
Source    State    Address Prefix    Next Hop Type    Next Hop IP
--------  -------  ----------------  ---------------  -------------
Default   Active   172.25.0.0/24     VnetLocal
Default   Active   172.24.0.0/24     VNetPeering
Default   Active   0.0.0.0/0         Internet
Default   Active   10.0.0.0/8        None
Default   Active   127.0.0.0/8       None
Default   Active   100.64.0.0/10     None
Default   Active   172.16.0.0/12     None
Default   Active   25.176.0.0/13     None
Default   Active   25.152.0.0/14     None
Default   Active   25.184.0.0/14     None
Default   Active   25.4.0.0/14       None
Default   Active   25.148.0.0/15     None
Default   Active   198.18.0.0/15     None
Default   Active   25.150.0.0/16     None
Default   Active   25.156.0.0/16     None
Default   Active   25.159.0.0/16     None
Default   Active   40.109.0.0/16     None
Default   Active   192.168.0.0/16    None
Default   Active   104.147.0.0/16    None
Default   Active   157.59.0.0/16     None
Default   Active   40.108.0.0/17     None
Default   Active   104.146.0.0/17    None
Default   Active   23.103.0.0/18     None
Default   Active   20.35.252.0/22    None

```

What we can conclude here is that the peering is adding a route between the 2 peered networks, so that connected VMs (or services) can access other connected VMs in the peered network.

If there are NSGs involved, the following default rules apply.

| priority | name | direction | access | protocol | source Port Range(s) | destination Port Range(s) | source Address Prefix(es) | destination Address Prefix(es) |
|-|-|-|-|-|-|-|-|-|
| 65000 | AllowVnetInBound | Inbound | Allow | * |  * |  * |  **VirtualNetwork** |  **VirtualNetwork** |
| 65001 | AllowAzureLoadBalancerInBound | Inbound | Allow | * |  * |  * |  **AzureLoadBalancer** |  * |
| 65500 | DenyAllInBound | Inbound | Deny | * |  * |  * |  * |  * |
| 65000 | AllowVnetOutBound | Outbound | Allow | * |  * |  * |  **VirtualNetwork** |  **VirtualNetwork** |
| 65001 | AllowInternetOutBound | Outbound | Allow | * |  * |  * |  * |  **Internet** |
| 65500 | DenyAllOutBound | Outbound | Deny | * |  * |  * |  * |  * |

The rule `65000` allowing all traffic within the Vnet relies on the `VirtualNetwork` service tag.

The az cli command allows us to get the effective NSG rules on a Nic.

```bash

az network nic list-effective-nsg \
  --resource-group <resource-group> \
  --name <nic-name> \
  --output json

```

And we can filter the output to get the value of the `VirtualNetwork` tag. Before the peering, it shows the below result

```bash

➜  ~ az network nic list-effective-nsg --resource-group <resource-group> \
   --name <nic-name> \
   --output json | jq '.value[0].tagMap.VirtualNetwork'
[
  "168.63.129.16/32",
  "172.21.3.0/24"
]

```

After the peering, the result changes a bit, and we can see that the tag now includes the peered network range.

```bash

➜  ~ az network nic list-effective-nsg --resource-group <resource-group> \
   --name <nic-name> \
   --output json | jq '.value[0].tagMap.VirtualNetwork'
[
  "168.63.129.16/32",
  "172.21.3.0/24",
  "172.21.4.0/24"
]

```

We can check that the traffic is indeed allowed with a run command.

```bash

➜  ~ az vm run-command invoke --resource-group RSG-VM-VNET1 --name avm-vnet1-lin-server1 --command-id RunShellScript --scripts "ping -c 4 172.21.4.132" --query "value[].message" -o tsv
Enable succeeded: 
[stdout]
PING 172.21.4.132 (172.21.4.132) 56(84) bytes of data.
64 bytes from 172.21.4.132: icmp_seq=1 ttl=64 time=2.06 ms
64 bytes from 172.21.4.132: icmp_seq=2 ttl=64 time=0.998 ms
64 bytes from 172.21.4.132: icmp_seq=3 ttl=64 time=0.939 ms
64 bytes from 172.21.4.132: icmp_seq=4 ttl=64 time=2.73 ms

--- 172.21.4.132 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 0.939/1.681/2.725/0.750 ms

[stderr]

```

Funnily, if we set the parameter `allow_virtual_network_access` to false from the portal, we get a warning.

![illustration2](/assets/custompeering/custompeering002.png)


Also, while the route is still added, the `VirtualNetwork` tag is not extended (which makes sense right?).

```bash

➜  ~ az network nic show-effective-route-table -g <resource-group> -n <nic-name> -o
 table
Source    State    Address Prefix    Next Hop Type    Next Hop IP
--------  -------  ----------------  ---------------  -------------
Default   Active   172.21.3.0/24     VnetLocal
Default   Active   172.21.4.0/24     VNetPeering
Default   Active   0.0.0.0/0         Internet
Default   Active   10.0.0.0/8        None
Default   Active   127.0.0.0/8       None
Default   Active   100.64.0.0/10     None
Default   Active   172.16.0.0/12     None
Default   Active   25.176.0.0/13     None
Default   Active   25.152.0.0/14     None
Default   Active   25.184.0.0/14     None
Default   Active   25.4.0.0/14       None
Default   Active   25.148.0.0/15     None
Default   Active   198.18.0.0/15     None
Default   Active   25.150.0.0/16     None
Default   Active   25.156.0.0/16     None
Default   Active   25.159.0.0/16     None
Default   Active   40.109.0.0/16     None
Default   Active   192.168.0.0/16    None
Default   Active   104.147.0.0/16    None
Default   Active   157.59.0.0/16     None
Default   Active   40.108.0.0/17     None
Default   Active   104.146.0.0/17    None
Default   Active   23.103.0.0/18     None
Default   Active   20.35.252.0/22    None

```

```bash

➜  ~ az network nic list-effective-nsg --resource-group <resource-group> \
   --name <nic-name> \
   --output json | jq '.value[0].tagMap.VirtualNetwork'
[
  "168.63.129.16/32",
  "172.21.3.0/24"
]

```

Now, if we try the same run command as before, it fails, which makes sense because the traffic is not allowed by the NSG (and we did get a warning it would not work anyway &#x1F937;&#x1F3FB;&#x200D;&#x2642;&#xFE0F;).

```bash

➜  ~ az vm run-command invoke --resource-group <resource-group> --name <vm-name> --command-id RunShellScript --scripts "ping -c 4 172.21.4.132" --query "value[].message" -o tsv
Enable succeeded: 
[stdout]
PING 172.21.4.132 (172.21.4.132) 56(84) bytes of data.

--- 172.21.4.132 ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3053ms


[stderr]

```

To allow it we would need to specifically allow the traffic with a new inbound rule on the target NSG.

![illustration3](/assets/custompeering/custompeering003.png)

And another outbound rule on the source NSG

![illustration4](/assets/custompeering/custompeering004.png)

And then, the ping should work again.

![illustration5](/assets/custompeering/custompeering005.png)

![illustration6](/assets/custompeering/custompeering006.png)

```bash

➜  ~ az vm run-command invoke --resource-group <resource-group> --name <vm-name> --command-id RunShellScript --scripts "ping -c 4 172.21.4.132" --query "value[].message" -o tsv
Enable succeeded: 
[stdout]
PING 172.21.4.132 (172.21.4.132) 56(84) bytes of data.
64 bytes from 172.21.4.132: icmp_seq=1 ttl=64 time=3.61 ms
64 bytes from 172.21.4.132: icmp_seq=2 ttl=64 time=0.940 ms
64 bytes from 172.21.4.132: icmp_seq=3 ttl=64 time=0.882 ms
64 bytes from 172.21.4.132: icmp_seq=4 ttl=64 time=0.811 ms

--- 172.21.4.132 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3043ms
rtt min/avg/max/mdev = 0.811/1.560/3.610/1.184 ms

[stderr]

```


Ok, I digress and we already spent quite some time on the basic topic &#128517;. So let's move to the next topic.

## 2. Subnet peering


This time we want to peer only a part of the Vnets by selecting the subnets we would like to connect together.

From an API standpoint, we need to set the `peer_complete_virtual_networks_enabled` parameter to false, and then specify the local subnets to connect with the `local_subnet_names` and the remote subnets with `remote_subnet_names`

Also, it's not possible to modify the peering from full network to subnet. It needs to be re-created. That's actually the case when using IaC.

```bash

Terraform used the selected providers to generate the following execution plan. Resource
actions are indicated with the following symbols:
-/+ destroy and then create replacement

Terraform will perform the following actions:

  # azurerm_virtual_network_peering.PeerVnet1ToVnet2 must be replaced
-/+ resource "azurerm_virtual_network_peering" "PeerVnet1ToVnet2" {
      ~ id                                     = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rsg-spoke-vnet1/providers/Microsoft.Network/virtualNetworks/vnet-sbx-vnet11/virtualNetworkPeerings/peer-vnet-sbx-vnet11-to-vnet-sbx-vnet21" -> (known after apply)
      ~ local_subnet_names                     = [
          + (sensitive value),
        ]
        name                                   = (sensitive value)
      - only_ipv6_peering_enabled              = false -> null
      ~ peer_complete_virtual_networks_enabled = true -> false # forces replacement
      ~ remote_subnet_names                    = [
          + (sensitive value),
        ]
        # (7 unchanged attributes hidden)
    }

  # azurerm_virtual_network_peering.PeerVnet2ToVnet1 must be replaced
-/+ resource "azurerm_virtual_network_peering" "PeerVnet2ToVnet1" {
      ~ id                                     = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rsg-spoke-vnet2/providers/Microsoft.Network/virtualNetworks/vnet-sbx-vnet21/virtualNetworkPeerings/peer-vnet-sbx-vnet21-to-vnet-sbx-vnet11" -> (known after apply)
      ~ local_subnet_names                     = [
          + (sensitive value),
        ]
        name                                   = (sensitive value)
      - only_ipv6_peering_enabled              = false -> null
      ~ peer_complete_virtual_networks_enabled = true -> false # forces replacement
      ~ remote_subnet_names                    = [
          + (sensitive value),
        ]
        # (7 unchanged attributes hidden)
    }

Plan: 2 to add, 0 to change, 2 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

```

When the subnet peering is enabled, its configuration is visible from the portal.

![illustration7](/assets/custompeering/custompeering007.png)

![illustration8](/assets/custompeering/custompeering008.png)

A look at the effective routes shows that the routing is limited to the selected subnet

```bash
➜  ~ az network nic show-effective-route-table -g RSG-VM-VNET1 -n nic-vnet1-lin-server1 -o
 table
Source    State    Address Prefix    Next Hop Type    Next Hop IP
--------  -------  ----------------  ---------------  -------------
Default   Active   172.21.3.0/24     VnetLocal
Default   Active   172.21.4.128/26   VNetPeering
Default   Active   0.0.0.0/0         Internet
Default   Active   10.0.0.0/8        None
Default   Active   127.0.0.0/8       None
Default   Active   100.64.0.0/10     None
Default   Active   172.16.0.0/12     None
Default   Active   25.176.0.0/13     None
Default   Active   25.152.0.0/14     None
Default   Active   25.184.0.0/14     None
Default   Active   25.4.0.0/14       None
Default   Active   25.148.0.0/15     None
Default   Active   198.18.0.0/15     None
Default   Active   25.150.0.0/16     None
Default   Active   25.156.0.0/16     None
Default   Active   25.159.0.0/16     None
Default   Active   40.109.0.0/16     None
Default   Active   192.168.0.0/16    None
Default   Active   104.147.0.0/16    None
Default   Active   157.59.0.0/16     None
Default   Active   40.108.0.0/17     None
Default   Active   104.146.0.0/17    None
Default   Active   23.103.0.0/18     None
Default   Active   20.35.252.0/22    None

```

That seems nice.

Network between connected subnets is allowed, as expected (and with the same limit as the previous part)

```bash

➜  ~ az vm run-command invoke --resource-group RSG-VM-VNET1 --name avm-vnet1-lin-server1 --command-id RunShellScript --scripts "ping -c 4 172.21.4.132" --query "value[].message" -o tsv
Enable succeeded: 
[stdout]
PING 172.21.4.132 (172.21.4.132) 56(84) bytes of data.
64 bytes from 172.21.4.132: icmp_seq=1 ttl=64 time=2.08 ms
64 bytes from 172.21.4.132: icmp_seq=2 ttl=64 time=0.817 ms
64 bytes from 172.21.4.132: icmp_seq=3 ttl=64 time=0.824 ms
64 bytes from 172.21.4.132: icmp_seq=4 ttl=64 time=6.02 ms

--- 172.21.4.132 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3039ms
rtt min/avg/max/mdev = 0.817/2.433/6.017/2.131 ms


```

Now we could be tempted to build a subnet peering with Vnet using overlapping ranges, and then try a selective subnet peering.

However, we still get the same error when trying to peer Vnets with overlapping ranges.

![illustration9](/assets/custompeering/custompeering009.png)

What we can do is limit the scope of the peering, and reduce its size to only what is limited.

For example, as per the schema below, we could peer only the subnet dedicated to internal LB for AKS services, and still access the pods behind it.

![illustration10](/assets/custompeering/custompeering010.png)

![illustration11](/assets/custompeering/custompeering011.png)

![illustration12](/assets/custompeering/custompeering012.png)

![illustration13](/assets/custompeering/custompeering013.png)

There are a lot of security related scenario then, but none that allow to bypass Vnet range overlapping in IPv4.

And what about IPv6?

## 3. IPv6 only peering

Soooooo IPv6 &#128517;

To be honest, I've delayed learning about IPv6 for quite some time. Or rather, I did learn some stuff, and then, because it was not as urgent as we may have thought, I forgot.

Today's article is not about IPv6, so we'll try to focus on what's necessary.

Mostly, IT guys not working specifically in Network, or for an ISP, do not come that often across IPv6 topics.

Azure (and most of the Cloud providers) follow this tendency, and we do not really need all that often IPv6.

That being said, Vnets can be configured with multiple network range, including IPv6 ranges. 

It is not possible to have IPv6-only Vnet, only dual stack can be created.

What we can do on the other hand is peer Vnets with overlapping IPv4 range 

![illustration14](/assets/custompeering/vnetpeeringipv6.png)

![illustration15](/assets/custompeering/ipv6vnetconfig.png)

Once the peering is configured.

![illustration16](/assets/custompeering/ipv6peered001.png)

![illustration17](/assets/custompeering/ipv6peered002.png)


We get as before an additional route with the IPv6 range


```bash

➜  ~ az network nic show-effective-route-table \
  --resource-group RSG-VM-VNETIPV61 \
  --name nic-vnetipv61-lin-server1 \
  --output table
Source    State    Address Prefix       Next Hop Type    Next Hop IP
--------  -------  -------------------  ---------------  -------------
Default   Active   172.21.5.0/24        VnetLocal
Default   Active   0.0.0.0/0            Internet
=======================truncated=======================
Default   Active   fd00:d451:ce18::/48  VnetLocal
Default   Active   fd00:95a6:4df::/48   VNetPeering
Default   Active   ::/0                 Internet

```

And the `VirtualNetwork` extension

```bash

➜  ~ az network nic list-effective-nsg --resource-group RSG-VM-VNETIPV61 \
   --name nic-vnetipv61-lin-server1 \
   --output json | jq '.value[0].tagMap.VirtualNetwork'

[
  "168.63.129.16/32",
  "172.21.5.0/24",
  "fd00:95a6:4df::/48",
  "fd00:d451:ce18::/48"
]

```

To ease the manipulation of connected VMs, we added a private DNS zone link with automated registering.

![illustration18](/assets/custompeering/internaldnsvnetlinks.png)

![illustration19](/assets/custompeering/internaldnsautoregisteredrecords.png)

Which allows us to use the hostname when testing connectivity between peered Vnets.

![illustration20](/assets/custompeering/pingipv6.png)

![illustration21](/assets/custompeering/pingipv6output.png)

So IPv6-only peering does the expected job.

But, because, there's still buts in this case &#128527;.

IPv6-only peering is probably one of the few IPv6-only features available. Everything else seems to be dual stack or IPv4 only.
Also, many Azure services are not yet IPv6 ready, including VWAN, Azure Firewall (although there is a previoew for dual stack Azure Firewall) among other things. This is probably coming soon since there is already a parameter for IPv6 peering only.

![illustration22](/assets/custompeering/ipv6vhubnetworkconnection.png)

Ok let's wrap and finish this 2026 year ^^


## 4. Summary

We had a look at the Vnet peering features that are out there, from the not so well known parameters that impact the NSG rules, the granular subnet peering, and the IPv6 only peering.

It's interesting to see that even for such a well known feature, we still have things to consider, from an architecture and security point of view.

Also, specifically for the IPv6 part, we can see that the product is still evolving, and that's also probably due to the slow adoption of IPv6 anywhere (except for the ISP, but well...).

From my perspective, I would like to see all the granularity available with Vnet peering being ported to VWAN/Vhub network connection (which is just a peering to a managed Vnet anyway &#x1F937;&#x1F3FB;&#x200D;&#x2642;&#xFE0F;)

That being said, I'm finished, so until next year &#128526;.

