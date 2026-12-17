# Find the Anomaly

## 1. The Ticket
I was tasked with investigating a SOC ticket, **SOC-1058**, that mentions suspicious behavior coming from a specific user account within a specific workspace (**law-madhat-lab-chap7**) but not much more in terms of context.

## 2. Scope & Methodology
**Environment:** Mad Hat Labs - a live Azure training tenant<br>
**Access:** Reader access to the specific resource group (**rg-madhat-lab-chap7**) containing the Log Analytics workspace (**law-madhat-lab-chap7**), of which I also have the <em>**Log Analytics Reader**</em> role.<br>
**Tools/Methodology**: Azure Log Analytics, KQL queries

![Infographic of a network packet path](assets/hunt-roadmap.svg)

<!-- ## 3. The Hunt -->

<!-- ## 4.  -->