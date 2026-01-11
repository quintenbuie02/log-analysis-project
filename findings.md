# Log Analysis Findings Report

## Overview
This report documents the analysis of authentication logs from a simulated SOC environment (TryHackMe Intro to Logs lab). The objective is to identify suspicious login activity and potential brute force attacks.

## Key Findings
- Multiple failed login attempts observed targeting common usernames (e.g., admin, root).
- Repeated authentication failures originated from the same source IP.
- Activity patterns were consistent with brute force behavior.

## Indicators of Compromise (IOCs)
- Attack Type: Brute force authentication
- Targeted Service: SSH
- Indicators: Repeated failed login attempts

## Recommendations
- Implement account lockout policies.
- Enable multi-factor authentication.
- Monitor authentication logs for anomalies.
