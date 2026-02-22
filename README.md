# 🛡️ Cybersecurity Incident Report

## Network Traffic Analysis -- DNS & ICMP Investigation

------------------------------------------------------------------------

## 📖 Project Overview

This project documents the analysis of a network incident involving DNS
service disruption. The objective was to investigate connectivity issues
reported by users and identify the root cause using packet analysis
techniques.

The incident was analyzed through log inspection and packet capture
tools, focusing on DNS (port 53) and ICMP traffic behavior.

------------------------------------------------------------------------

## 🚨 Incident Summary

**Date:** Today\
**Time:** 1:23 PM

Users reported receiving the following error message when attempting to
access the organization's website:

> **"Destination port unreachable"**

Initial investigation indicated that DNS resolution was failing.

------------------------------------------------------------------------

## 🔍 Technical Findings

Packet analysis revealed:

-   ICMP echo replies returning:

    Destination port 53 unreachable

-   Port **53 (DNS)** was not responding.

-   UDP traffic directed to the DNS server was unsuccessful.

### 🔎 Port Reference

  Port   Protocol   Service   Status
  ------ ---------- --------- -------------
  53     UDP/TCP    DNS       Unreachable

------------------------------------------------------------------------

## 🧪 Investigation Process

The following steps were performed:

1.  Captured live traffic using `tcpdump`
2.  Filtered DNS-related packets
3.  Identified ICMP responses indicating unreachable port 53
4.  Evaluated possible infrastructure causes

------------------------------------------------------------------------

## ⚠ Possible Root Causes

Based on the analysis, the issue may have been caused by:

-   DNS service failure
-   Firewall blocking inbound/outbound traffic on port 53
-   Server misconfiguration
-   Denial of Service (DoS) attack targeting the DNS service

Further validation would require:

-   Checking DNS service status on the server
-   Reviewing firewall rules
-   Inspecting system and application logs
-   Monitoring abnormal traffic patterns

------------------------------------------------------------------------

## 🛠 Tools & Techniques Used

  Tool             Purpose
  ---------------- ---------------------------------------
  tcpdump          Packet capture and traffic inspection
  ICMP Analysis    Network reachability diagnostics
  Log Inspection   Service validation

------------------------------------------------------------------------

## 🧠 Skills Demonstrated

-   Network traffic analysis
-   DNS troubleshooting
-   ICMP behavior interpretation
-   Packet capture filtering
-   Incident documentation
-   Root cause hypothesis development
-   Analytical thinking in cybersecurity scenarios

------------------------------------------------------------------------

## 📚 Key Learnings

This project reinforced several critical cybersecurity concepts:

-   How DNS operates over port 53 (UDP/TCP)
-   Interpretation of ICMP "Destination Port Unreachable" messages
-   Practical use of `tcpdump` for incident investigation
-   Importance of distinguishing between service failure and network
    filtering issues
-   How DoS attacks can impact availability of core infrastructure
    services
-   Structured incident documentation practices

Additionally, it strengthened the ability to:

-   Analyze logs under pressure
-   Correlate protocol behavior with real-world impact
-   Formulate structured investigative hypotheses

------------------------------------------------------------------------

## 🎯 Conclusion

The analysis strongly indicates that the DNS server was unreachable via
port 53 at the time of the incident. While the exact cause requires
infrastructure-level validation, the evidence suggests either service
failure or network filtering interference.

This project demonstrates foundational competencies in network security
analysis and incident response investigation.
