---

# 🚨 Incident Response Report: SSH Brute Force Attempt

**Intern Name:** [Yuvaraj]
**Date:** February 14, 2026
**Task ID:** Task 16 – Incident Response & Breach Simulation
**Incident ID:** IR-2026-001
**Severity Classification:** 🔴 **High** (Potential Unauthorized Access Attempt)

---

# 1. Executive Summary

On **February 14, 2026, at approximately 09:30 AM (IST)**, the Security Operations Center (SOC) detected a surge in failed authentication attempts targeting the Secure Shell (SSH) service running on port 22 of the local Linux server.

Log analysis confirmed the activity pattern was consistent with a **Brute Force / Dictionary Attack**, where an attacker systematically attempts multiple password combinations to gain unauthorized access.

Immediate containment actions were executed by blocking the attacking IP address using firewall rules. A full integrity check of the system was conducted to confirm:

* ❌ No successful authentication occurred
* ❌ No privilege escalation was detected
* ❌ No malicious processes were deployed
* ❌ No data exfiltration took place

The incident was successfully contained within **30 seconds of detection**, and additional preventive controls were implemented to reduce future risk exposure.

---

# 2. Incident Timeline (Chronological Breakdown)

| Time (IST)   | IR Phase                  | Event Description                                                                                        |
| ------------ | ------------------------- | -------------------------------------------------------------------------------------------------------- |
| **09:30:05** | **Detection**             | `/var/log/auth.log` records multiple failed login attempts for invalid user `badguy`.                    |
| **09:30:10** | **Alerting**              | SOC monitoring identifies repeated authentication failures exceeding normal baseline.                    |
| **09:30:15** | **Analysis**              | Analyst correlates log entries to Source IP `127.0.0.1` (simulated attacker).                            |
| **09:30:30** | **Classification**        | Incident categorized as SSH Brute Force Attempt (High Severity).                                         |
| **09:30:45** | **Containment**           | Firewall rule deployed: `sudo ufw deny from 127.0.0.1`.                                                  |
| **09:31:00** | **Verification**          | Log monitoring confirms attack traffic ceases.                                                           |
| **09:35:00** | **Recovery & Monitoring** | Continuous monitoring performed for 15 minutes. No further anomalies detected. Incident formally closed. |

---

# 3. Technical Analysis

## 3.1 Indicators of Compromise (IoCs)

| Indicator Type  | Value                                   |
| --------------- | --------------------------------------- |
| Attack Type     | SSH Brute Force / Dictionary Attack     |
| Target Port     | 22 (SSH)                                |
| Source IP       | `127.0.0.1` (Simulated External Threat) |
| Target Username | `badguy` (Invalid account)              |
| Log Source      | `/var/log/auth.log`                     |

### Log Evidence

```text
Feb 14 09:30:05 kali sshd[123]: Failed password for invalid user badguy from 127.0.0.1 port 54321 ssh2
```

### Behavioral Pattern Observed

* Rapid repeated login attempts
* Targeting non-existent usernames
* Short time interval between attempts
* No successful login events ("Accepted password" not observed)

This activity matches classic brute force behavior.

---

# 4. Root Cause Analysis (RCA – 5 Whys Method)

### 1️⃣ Why did the attack occur?

Because SSH (Port 22) was accessible over the network.

### 2️⃣ Why was SSH accessible?

It is required for legitimate remote administration.

### 3️⃣ Why could repeated attempts occur?

There was no automated rate-limiting or IP banning mechanism in place.

### 4️⃣ Why was no rate limiting configured?

Fail2Ban or intrusion prevention was not yet deployed.

### 5️⃣ What is the true root cause?

Lack of preventive security hardening for exposed services.

---

# 5. Incident Response Actions

The response followed a structured IR lifecycle aligned with industry best practices.

---

## 5.1 Detection & Analysis

* Monitored `/var/log/auth.log`
* Counted failed authentication attempts
* Verified absence of successful login entries
* Checked for abnormal privilege escalation
* Confirmed no suspicious outbound connections

---

## 5.2 Containment

### Objective:

Immediately block attacker access without disrupting legitimate services.

### Action Taken:

Firewall rule added via UFW:

```bash
sudo ufw deny from 127.0.0.1
```

### Result:

* Attacker IP blocked
* SSH remained operational
* No service downtime occurred

Containment was achieved within **30 seconds**, minimizing risk exposure.

---

## 5.3 Eradication

* Reviewed system logs for persistence mechanisms
* Checked running processes using `ps aux`
* Verified no new user accounts were created
* Confirmed no cron jobs or backdoors were inserted

No malicious artifacts were found.

---

## 5.4 Recovery

* Continued monitoring for 15 minutes
* Verified normal SSH access for legitimate users
* Documented all findings
* Closed incident formally

---

# 6. Preventive Security Improvements

To reduce future brute force risks, the following hardening measures were implemented:

### ✅ 1. Installed Fail2Ban

Fail2Ban automatically bans IP addresses after multiple failed login attempts.

```bash
sudo apt install fail2ban
```

### ✅ 2. Recommended Future Enhancements

* Enforce SSH Key-Based Authentication
* Disable password authentication in SSH config
* Change default SSH port (optional defense-in-depth)
* Enable multi-factor authentication (MFA)
* Implement centralized log monitoring (SIEM)

---

# 7. Risk Assessment

| Factor                | Evaluation                                  |
| --------------------- | ------------------------------------------- |
| Likelihood            | High (Common attack type)                   |
| Impact                | High (Could lead to full system compromise) |
| Detection Speed       | Fast                                        |
| Response Time         | Excellent                                   |
| Overall Residual Risk | Low (After remediation)                     |

---

# 8. Alignment with NIST Incident Response Framework

The response process followed the NIST IR lifecycle:

1. **Preparation** – Logging enabled, monitoring active
2. **Detection & Analysis** – Log correlation and validation
3. **Containment** – Firewall rule deployment
4. **Eradication & Recovery** – System integrity verification
5. **Post-Incident Activity** – Documentation and preventive improvements

---

# 9. Lessons Learned

* Even non-production systems must be hardened.
* Automated defensive controls (Fail2Ban) are essential.
* Logs are critical for evidence-based analysis.
* Fast containment significantly reduces risk exposure.
* Brute force attacks are common and must always be anticipated.

---

# 10. Conclusion

The SSH brute force attempt was successfully detected, analyzed, and contained within a minimal timeframe. No unauthorized access was achieved, and system integrity remained intact.

Implementation of automated blocking (Fail2Ban) and enhanced SSH hardening significantly reduced future attack probability.

This incident demonstrates the importance of:

* Continuous log monitoring
* Rapid containment
* Structured response methodology
* Preventive security hardening

Cybersecurity resilience depends not only on preventing attacks but on responding effectively when they occur.

---
