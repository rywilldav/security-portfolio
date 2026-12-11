# Looting Buckets

## 1. The Ticket

One of the developers wanted an outline on how their app reaches their customer's data. I will be providing a report on the full flow of data between the storage account housing the data and the key vault that houses the secret, including the steps in between.

## 2. Scope & Methodology
**Environment:** Mad Hat Labs - a live Azure training tenant<br>
**Access:** Reader access to the production resource group containing the storage account and vault in question with a scoped Key Vault Secrets User role assignment to read the secret value.<br>
**Tools/Methodology**: Azure Portal Control Plane, Azure Key Vault Data Plane, IAM Auditing

![Infographic of a network packet path](assets/the-chain.svg)

## 3. The Chain
### Stop 01 — The Data
**Resource**: Storage Account (stmadhatlabchap6)<br>
**Type**: StorageV2<br>
**Redundancy**: Geo-Zone Redundant Storage<br>
**Endpoint**: stmadhatlabchap6.blob.core.windows.net

**Configuration Positives**: The storage account has great redundancy using GZRS while utilizing Microsoft's recommended type of <u>StorageV2</u>.

![Screenshot of a storage account's JSON overview dashboard.](images/figure01.png)
<em>Figure 01 - Redacted overview of JSON properties applied to storage account, stmadhatlabchap6.</em>

### Stop 02 — The Key Posture
**Public network access**: Disabled<br>
**Allow storage account key access**: Disabled<br>

With storage account key access set to disabled, the only way to access this particular storage account is through Entra identity.

Investigating the Access Control (IAM) blade of the storage account, I wanted to see what user-assigned managed identities had permissions to this resource. There was <u>one</u> user-assigned identity that had the **Storage Blob Data Contributor** role assigned to it: **id-lab-app-chap6**. This role allows the app to read, write, AND customer data.

![Screenshot of a user-assigned managed identities role assignment on a specific storage account resource.](images/figure02.png)
<em>Figure 02 - Access Control (IAM) dashboard showing a user-assigned managed identity's role assignment on a particular storage account resource.</em>

### Stop 03 — The Network





<!--










-->