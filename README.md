# SOC Security Monitoring Dashboard

## Dashboard Preview
![SOC Dashboard](Screenshots/01-SOC-Dashboard-Overview.Png)

## Project Overview



This project demonstrates the development of an interactive Security Operations Center (SOC) monitoring dashboard using Splunk Enterprise and Windows Security Event Logs.



## Project Objectives



\* Monitor successful and failed authentication attempts.

\* Identify suspicious authentication patterns.

\* Detect potential brute-force activity.

\* Correlate security events automatically.

\* Visualize authentication trends.



## Lab Environment



\* Splunk Enterprise

\* Splunk Universal Forwarder

\* Windows Server

\* Windows 10

\* Oracle VirtualBox



## Dashboard Components



1\. Total Failed Logins

2\. Total Successful Logins

3\. Failed Login Rate (%)

4\. Suspicious Logins Count

5\. Failed Login Trend

6\. Top 5 Accounts by Failed Logins

7\. Top 5 Source IPs by Failed Logins

8\. Failed Logins by Logon Type

9\. Successful Logins After Multiple Failures



## Detection Logic



The dashboard identifies successful authentication events preceded by at least five failed login attempts within five minutes for the same account, source IP address, and destination host.



These events indicate potentially suspicious activity and require further investigation.



## Skills Demonstrated



\* SIEM Monitoring

\* SPL Query Development

\* Security Event Correlation

\* Authentication Log Analysis

\* Dashboard Development

\* Security Data Visualization

\* Detection Engineering



## Conclusion



This project demonstrates practical SOC monitoring and automated detection capabilities within a simulated cybersecurity lab environment. Suspicious authentication patterns are treated as investigation indicators rather than confirmed security compromises.

