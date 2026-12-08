# azure-hub-spoke-vnet-peering
Azure hub-and-spoke network using VNet peering
# Azure Hub-and-Spoke VNet Peering Lab

## Overview
A hub-and-spoke network in Azure built with VNet peering. The lab
verifies connectivity from the hub to each spoke and shows that
spoke-to-spoke traffic does not flow through the hub by default.

## Architecture
- 1 Hub VNet and 2 Spoke VNets (Spoke1, Spoke2)
- Peering: Hub <-> Spoke1 and Hub <-> Spoke2
- 1 Linux VM in each VNet
- NSG rule to allow SSH for administration

## Steps
1. Created the resource group and three VNets
2. Defined a non-overlapping address space for each VNet
3. Deployed a VM in each VNet
4. Added an NSG inbound rule to allow SSH
5. Created peering between the hub and each spoke
6. Tested connectivity with ping and checked the effective routes

## Screenshots

### 1. VNets created
![VNets created](01-vnets-created.png)

### 2. Hub address space
![Hub address space](02-hub-address-space.png)

### 3. VMs running
![VMs running](03-vms-running.png)

### 4. NSG SSH rule
![NSG SSH rule](04-nsg-ssh-rule.png)

### 5. Peering status: Connected
![Peering connected](05-peering-connected.png)

### 6. Ping from hub to both spokes (success)
![Ping hub to spokes](06-ping-hub-to-spokes.png)

### 7. Ping from Spoke1 to Spoke2 (fails)
![Spoke1 to Spoke2 fails](07-ping-spoke1-to-spoke2-fails.png)

### 8. Effective routes
![Effective routes](08-effective-routes.png)
## Key Learnings
- VNet peering is **non-transitive**: Spoke1 cannot reach Spoke2 through the hub by default
- Address spaces of peered VNets must not overlap
- Effective routes show how traffic is actually routed
- To allow spoke-to-spoke traffic, you need a route through a network virtual appliance or Azure Firewall in the hub, or a direct peering between the spokes
- 
