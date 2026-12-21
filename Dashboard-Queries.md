# Dashboard SPL Queries

All nine searches are extracted from Dashboard-Source.json and use the global time range. Only formatting is adjusted.

## 1. Total Failed Logins

**Purpose:** Counts failed logon events (4625).

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625
| stats count as Failed_Logins
```

## 2. Total Successful Logins

**Purpose:** Counts successful logon events (4624).

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4624
| stats count as Successful_Logins
```

## 3. Failed Login Rate (%)

**Purpose:** Calculates failed events as a percentage of all matching authentication events, rounded to two decimal places.

```spl
index=* sourcetype="WinEventLog:Security"  (EventCode=4624 OR EventCode=4625)
| stats count as Total_Logins count(eval(EventCode=4625)) as Failed_Logins
| eval Failed_Login_Rate=if(Total_Logins>0,round((Failed_Logins/Total_Logins)*100,2),null())
| table Failed_Login_Rate
```

## 4. Suspicious Logins Count

**Purpose:** Counts successful logons matching the five-minute correlation threshold.

```spl
index=* sourcetype="WinEventLog:Security" (EventCode=4624 OR EventCode=4625)
| eval target_account=mvindex(Account_Name,-1)
| where isnotnull(Source_Network_Address) AND Source_Network_Address!="-"
| sort 0 _time
| streamstats time_window=5m count(eval(EventCode==4625)) as Failed_Attempts by target_account Source_Network_Address host
| where EventCode=4624 AND Failed_Attempts>=5
| stats count as Suspicious_Logins
```

## 5. Failed Login Trend

**Purpose:** Aggregates failed logons into daily time buckets.

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625
| timechart span=1d count as Failed_Logins
```

## 6. Top 5 Accounts by Failed Logins

**Purpose:** Ranks up to five accounts by failed logons, using the last Account_Name value.

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625
| eval target_account=mvindex(Account_Name,-1)
| stats count as Failed_Logins by target_account
| sort -Failed_Logins
| head 5
```

## 7. Top 5 Source IPs by Failed Logins

**Purpose:** Ranks up to five source addresses by failed logons, excluding null and dash values.

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625
| where isnotnull(Source_Network_Address) AND Source_Network_Address!="-"
| stats count as Failed_Logins by Source_Network_Address
| sort -Failed_Logins
| head 5
```

## 8. Failed Logins by Logon Type

**Purpose:** Groups failed logons by logon type.

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625
| stats count as Failed_Logins by Logon_Type
| sort -Failed_Logins
```

## 9. Successful Logins After Multiple Failures

**Purpose:** Identifies successful logons preceded by at least five failures within five minutes for the same extracted account, source address and host. Displays supporting event fields.

```spl
index=* sourcetype="WinEventLog:Security" (EventCode=4624 OR EventCode=4625)
| eval target_account=mvindex(Account_Name,-1)
| where isnotnull(Source_Network_Address) AND Source_Network_Address!="-"
| sort 0 _time
| streamstats  time_window=5m count(eval(EventCode=4625))  as Failed_Attempts by target_account Source_Network_Address host 
| where EventCode=4624 AND Failed_Attempts>=5
| table _time target_account Source_Network_Address host Failed_Attempts
```

## Implementation Notes

- Default time range: `-30d@d,now`.
- Suspicious events require investigation and do not confirm compromise.
- Validate the assumption that the last Account_Name value is the target account before reuse in another environment.
- Restrict `index=*` to appropriate indexes in production.
- The count and table searches use `EventCode==4625` and `EventCode=4625`, respectively, inside eval. Both are preserved as exported; verify consistent results during testing.
