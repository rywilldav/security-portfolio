# The Network Trace


## 1. The Ticket
Per the App team:

> A new service workload in the **snet-workload** subnet is able to reach a customer-data storage account, but I don't understand how or why? Can someone walk me through the network path? Thanks!


## 2. Scope & Methodology
**Environment:** Mad Hat Labs - a live Azure training tenant<br>
**Access:** Reader access to the production resource group<br>
**Tools/Methodology**: Azure Portal, Network Traffic Tracing (hop by hop)


![Infographic of a network packet path](assets/packet-path.svg)

## 3. The Trace
### Hop 01 The Virtual Network (Vnet) — Where does the traffic originate?
The **snet-workload** subnet resides within the vnet-lab-chap5 virtual network. It lives alongside another subnet reserved for a network appliance (named snet-appliance).

The IP range for **snet-workload** <u>10.60.1.0/24</u> with 250 available IP addresses.

![Screenshot of a subnet's overview inside a Vnet](images/figure01.png)

The next part of the trace will be the attached network security group tied to this subnet.

### Hop 02 The Network Security Group (NSG) — Who is allowed in?
I investigated the NSG tied to the workload subnet, called **nsg-lab-workload**, to see what inbound/outbound traffic rules are applied. There's an inbound rule called **allow-vpn-https**, that allows traffic from only one IP address: <u>203.0.113.50</u>.

The description for the rule states: 
> HQ VPN egress only. Ticket NET-2214

![Screenshot of a network security group's inbound security rules](images/figure02.png)

### Hop 03 The Route — Where do the packets go?
Next, I took a look at the route table inside the subnet, called **rt-lab-workload**. I discovered a user-defined route (UDR) with an address range of 0.0.0.0/0 pointed at a virtual appliance. This rule is common practice and is called 'force tunneling'. It means that any destination IP coming out of the subnet is forced through the appliance for inspection. If the traffic makes it through the appliance, it has a next hop IP of <u>10.60.100.4</u>.

![Screenshot of a subnet's route table overview](images/figure03.png)

### Hop 04 The Private Endpoint — How to reach the storage account with public access disabled?
I found it odd that traffic was reaching the storage account without ever going through the virtual appliance, so my next step was to take a deeper look at the storage account itself, named **stmadhatlabschap5**. I noticed the storage account had public network access disabled with a private endpoint configured, named **pe-lab-storage**. 


![Screenshot of a private endpoint configuration for a storage account](images/figure04.png)

### Hop 05 The Name — How did the app find the private address?
Lastly, since the storage account was configured with a private endpoint, it receives a private DNS zone that is linked to our Vnet. The job of a private DNS zone is to respond with the storage account's privatelink name, which returns the private address I discovered earlier: <u>10.60.1.62</u>. That single address causes the private endpoint's system route to fire; thus bypassing our virtual appliance inspection.

![Screenshot of a private DNS zone recordset](images/figure05.png)

## The Answer
After investigating each hop from the subnet to the storage account, I discovered that because the storage account had a private endpoint configured to a single IP address. A single IP address yields a higher network prefix than the user-defined route (UDR) with an IP range of 0.0.0.0/0, thus giving it's route the higher priority. That higher priority allowed traffic from the subnet to the storage account to bypass the rules set in place to send traffic to the virtual appliance for inspection.

## Security Considerations
While the storage account has public network access disabled, the current configuration still allows outbound traffic from snet-workload to bypass the virtual appliance that is responsible for inspecting packets. Was it the network team's intention to bypass inspection? If not, I would suggest looping them into this ticket thread.