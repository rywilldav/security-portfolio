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
After discovering the custom log table from the night shift, I took a look at the other custom log tabes within this workspace. There is another log table with around a weeks worth of sign-in data, called **LabSigninLogs_CL**.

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


