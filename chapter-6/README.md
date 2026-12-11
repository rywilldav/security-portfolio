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
**Blob Endpoint**: stmadhatlabchap6.blob.core.windows.net

**Configuration Positives**: The storage account has great redundancy using GZRS while utilizing Microsoft's recommended type of <u>StorageV2</u>.

![Screenshot of a storage account's JSON overview dashboard.](images/figure01.png)
<em>Figure 01 - Redacted overview of JSON properties applied to storage account, stmadhatlabchap6.</em>

### Stop 02 — The Key Posture
**Allow storage account key access**: Disabled<br>

**Observations**: Investigating the Access Control (IAM) blade of the storage account, I wanted to see what user-assigned managed identities had permissions to this resource. There was <u>one</u> user-assigned identity that had the **Storage Blob Data Contributor** role assigned to it: **id-lab-app-chap6**. This role allows the app to read, write, AND customer data.

**Configuration Positives**: With storage account key access set to disabled, the only way to access this particular storage account is through Entra identity.

![Screenshot of a user-assigned managed identities role assignment on a specific storage account resource.](images/figure02.png)
<em>Figure 02 - Access Control (IAM) dashboard showing a user-assigned managed identity's role assignment on a particular storage account resource.</em>

### Stop 03 — The Network
**Public network access**: Disabled<br>
**Private endpoint**: Enabled; <u>pe-lab-storage</u>, resolves to private address **10.70.1.36**.<br>

**Configuration Positives**: It is good practice to keep Public network access disabled while also provisioning a private endpoint instead. This endpoint allows access only to identities within the same Vnet as the storage account. 

![Screenshot of a private endpoint's DNS configuration.](images/figure03.png)
<em>Figure 03 - DNS configuration settings for a private endpoint of a particular storage account.</em>

### Stop 04 — The Secret
**Key vault**: kv-madhat-lab-chap6<br>
**Object types**: Secrets

**Observations**: Inside the key vault for the app's customer data storage account, I discovered the secret the dev mentioned in their ticket. The secret's name is <u>app-db-connection</u>.

**Configuration Positives**: Since Public network access is disabled, storage access keys disabled, and the resource uses a private endpoint configured to a specific Vnet, this secret is only exposed to managed identities scoped to this vault's data plane.

**Configuration Negatives**: One negative I wanted to point out at this point in my trace is that the secret has no expiration date set. While the identity boundary and network controls in place are solid, secrets should still be rotated every once in a while.

![Screenshot of a key vault's secret properties.](images/figure04.png)
<em>Figure 04 - A database connection secret's redacted properties page inside of a storage account key vault.</em>

### Stop 05 — The Loot
Since we all should engage in due diligence, I decided to look at the contents of our main resource group to see if there was anything I overlooked. What I noticed was that there is not one, but TWO, storage accounts in this RG. A second storage account, called **stmadhatlabbackup**.

Upon inspecting this storage account, I observed bad practice in action. 

Per the backup storage account's JSON overview:<br>
**Public network access**: Enabled<br>
**Allow blob public access**: True<br>

![Screenshot of a storage account's JSON overview settings.](images/figure05.png)
<em>Figure 05 - A redacted storage account's JSON overview showing public network access as Enabled and blob public access set to true. Yikes!</em>

With the storage account having public access, I verified access using an Incognito browser tab with the resource's public endpoint (with added query parameters). Below is the result of plugging in that endpoint URL.

![Screenshot of a public facing XML file due to a poorly configured storage account.](images/figure06.png)
<em>Figure 06 - A public facing XML file exposing the URL to a customer database JSON file.</em>

In the same Incognito window, I pasted the URL listed in the above XML file.

![Screenshot of a public facing customer database JSON file.](images/figure07.png)
<em>Figure 07 - A public facing customer database JSON file.</em>

**Observations**: Luckily no user credentials were exposed in this data file, but a lesson needs to be learned here. It appears that someone from the dev team wanted to bypass authentication quickly for testing. They exported the real database and dumped a copy into a new container, flipped the container's access to public and forgot to delete once the test was completed.

**Recommendations**: The best practice in this scenario is to either remove this storage account from the RG completely, or match the security posture of the other storage account; ie: Disable Public network access and set Blob public access to false.