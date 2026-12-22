# Find the Anomaly

## 1. The Ticket
I was tasked with investigating a SOC ticket, **SOC-1058**, that mentions suspicious behavior coming from a specific user account within a specific workspace (**law-madhat-lab-chap7**) but not much more in terms of context.

## 2. Scope & Methodology
**Environment:** Mad Hat Labs - a live Azure training tenant<br>
**Access:** Reader access to the specific resource group (**rg-madhat-lab-chap7**) containing the Log Analytics workspace (**law-madhat-lab-chap7**), of which I also have the <em>**Log Analytics Reader**</em> role.<br>
**Tools/Methodology**: Azure Log Analytics, KQL queries

![Infographic of a hunt method used in a simulated account compromise investigation inside a live Azure Log Analytics workspace.](assets/hunt-roadmap.svg)

## 3. The Hunt
### Step 01 — Orient
Since I was unfamiliar with the log tables of this workspace, I decided to get my bearings by running a wide search query that includes the ticket name, **SOC-1058**.

### Query:
```kusto
search "SOC-1058"
```

![Screenshot of a generic search query ran against a Log Analytics workspace.](images/figure01.png)
<em>Figure 01 - Redacted screenshot of a generic search query ran against a Log Analytics workspace.</em>

The search surfaced a handoff record left by the night-shift inside a table I would have not otherwise thought to open, **LabShiftHandoff_CL**. The CaseNote_s column I have left redacted in this case.

### Step 02 — KQL Hunting
After discovering the custom log table from the night shift, I took a look at the other custom log tables within this workspace. There is another log table with around a weeks worth of sign-in data, called **LabSigninLogs_CL**.

I ran a KQL query that was within the time frame of this suspicious activity that returned the number of failed sign-ins by the top 10 resulting UPNs (user principal names).

### Query:
```kusto
LabSigninLogs_CL
| where TimeGenerated > ago(730d)
| where ResultType_d != 0
| summarize FailedSignins = count() by UserPrincipalName_s
| sort by FailedSignins desc
| take 10
```

![Screenshot of a KQL query to filter highest resulting failed sign-in attempts.](images/figure02.png)
<em>Figure 02 - Redacted screenshot of a KQL query filtering failed sign-in attempts.</em>

My query resulted in a user with 60 failed sign-in attempts. 

I then ran a follow-up query with this UPN to see if a successful sign-in had occurred. This query returns all log events within this time period from this specific user and projects their IP address, what App they're trying to authenticate with and most importantly...the result type number.

### Query:
```kusto
LabSigninLogs_CL
| where TimeGenerated > ago(730d)
| where UserPrincipalName_s == "the_upn_from_above"
| project TimeGenerated, ResultType_d, IPAddress_s, AppDisplayName_s
| sort by TimeGenerated asc
```

![Screenshot of a KQL query projecting a specific user's sign-in attempt results.](images/figure03.png)
<em>Figure 03 - Redacted screenshot of a KQL query against a specific user's sign-in results in a custom sign-in log.</em>

Projecting the ResultType_d for this UPN showed many 50126 events, which is the code for InvalidUserNameOrPassword. However, a result type of 0 indicates a **successful sign-in event**. Uh-oh!


## 4. The Gap
### Step 03 — Gap Check

Now that I've confirmed a successful sign-in attempt from our suspicious user, my next question is: **what resources did this user have access to?**

My first resource of which to investigate logs is the local storage account, **stmadhatlabchap7**. Opening up the Diagnostic settings blade, I discovered that all elements of this storage account (blob, queue, table, file) have their Diagnostics status set to <u>Disabled</u>. This means that someone has turned this setting off. It is also a recognized defense-evasion technique **[MITRE ATT&CK T1685: Defense Impairment](https://attack.mitre.org/techniques/T1685/002/)**.

Fortunately for me, disabling logging is a management operation, which left logs. Oh, the irony!

Since our current resource group has a log analytics workspace (LAW), we can query for log ingestions from AzureActivity. I ran a short query to the AzureActivity table to find all operations ending in 'diagnosticsettings/delete'.

### Query:
```kusto
AzureActivity 
| where TimeGenerated > ago(730d)
| where OperationNameValue endswith "diagnosticsettings/delete"
```

![Screenshot of a KQL query to AzureActivity looking for diagnostic setting deletion records.](images/figure04.png)
<em>Figure 04 - Redacted screenshot of a KQL query to AzureActivity looking for diagnostic setting deletion records.</em>

The above query yielded two records showing when storage diagnostic settings were turned off. This means that the security team has lost all logs regarding this storage account, leaving a lack of visibility on:
- Silent Exfiltration
- Data Tampering
- Source IP Addresses
- Authentication Abuse

### Step 04 — Alert Gap

Initially, we queried the LabSigninLogs_CL table and was able to find several records of a failed sign-in, followed once by a successful sign-in, but no one from the team got alerted. Why?

I opened the Alerts blade on the RG (rg-madhat-lab-chap7) and looked at the 'Alert rules'. There was one rule in there, called **alert-failed-signins**.

Looking at the query for the rule, I noticed the bit that set the threshold that would fire the alert. The rule is only set to fire when a SINGLE user exceeds <em>500</em> failed sign-ins. No wonder the team never got notified.

![Screenshot of a KQL query inside an alert rule set to fire when a certain threshold of failed sign-ins occurs.](images/figure05.png)
<em>Figure 06 - Redacted screenshot of a KQL query inside an alert rule set to fire when a certain threshold of failed sign-ins occurs.</em>

If you recall, our suspicious user ended up with 60 records of failed sign-ins, which is a lot, but still not enough to trigger the alert rule.

Had the rule had a threshold of 50 instead of 500, this alert would have fired. As seen below:

![Screenshot of a KQL query inside an alert rule yielding records of 50 or more failed sign-ins from a single user.](images/figure06.png)
<em>Figure 06 - Redacted screenshot of a KQL query inside an alert rule yielding records of 50 or more failed sign-ins from a single user.</em>

## 5. Remediations
1. Re-enable the diagnostic settings so that logging can occur. Important to note that this does NOT retroactively recover missing logs.
2. Enforce logging by adding an assignment to all storage accounts in Azure Policy. If a diagnostic setting is missing, have Azure Policy trigger a 'non-compliant' alert.
3. Add an activity log alert for diagnostic-setting deletes, since this proved to be of high priority in this ticket.
4. Narrow down the scope and threshold of all sign-in alerts to ensure all control-plane rules trigger when suspicious activity occurs.

## 6. The Sign-Off
My general query of a ticket led me from orienting myself in an unfamiliar environment to discovering an attacker's successful sign-in and evasion technique due to gaps in this environment's alert rules.