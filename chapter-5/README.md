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
Next, I took a look at the route table inside the subnet, called **rt-lab-workload**. I discovered a user-defined route (UDR) with an address range of 0.0.0.0/0 pointed at a virtual appliance. This means that any destination IP coming out of the subnet is forced through the appliance. If the traffic makes it through the appliance, it has a next hop IP of <u>10.60.100.4</u>.

![Screenshot of a subnet's route table overview](images/figure03.png)