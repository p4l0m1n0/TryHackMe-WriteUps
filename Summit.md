# Summit

**TryHackMe Challenge**

https://tryhackme.com/room/summit

## Description

Can you chase a simulated adversary up the Pyramid of Pain until they finally back down?

## Objective

Following a series of incident response engagements, PicoSecure initiated a threat simulation and detection engineering engagement to strengthen its malware detection capabilities. Assigned to an iterative purple-team scenario, I worked alongside an external penetration tester who attempted to execute malware samples on a simulated internal user workstation. Concurrently, I configured PicoSecure's security tools to detect and prevent malware execution.

Aligned with the Pyramid of Pain's ascending priority of indicators, the objective was to increase the adversary's operational cost across each detection level and ultimately drive them out of the environment.

---

## Question 1: What is the first flag received after successfully detecting sample1.exe?

After scanning and analyzing `sample1.txt`, I identified its SHA256 hash:

`9c550591a25c6228cb7d74d970d133d75c961ffed2ef7180144859cc09efca8c`

![hash](Screenshots/Summit/Q1hash.png)

The hash was then added to the Hash Blocklist, yielding the first flag:

![hashblock](Screenshots/Summit/Q1hashblock.png)

---

## Question 2: What is the second flag received after successfully detecting sample2.exe?

While analyzing the Network section of `sample2.txt`, I observed an HTTP request to:

`http://154.35.10.113:4444/uvLk8YI32`

![ip](Screenshots/Summit/q2ip.png)

A firewall rule was created to block the IP address `154.35.10.113`, yielding the second flag:

![ipblock](Screenshots/Summit/q1ipblock.png)

---

## Question 3: What is the third flag received after successfully detecting sample3.exe?

Analyzing the Network section of `sample3.txt` revealed a connection to the domain:

`emudyn.bresonicz.info`

![domain](Screenshots/Summit/q3domain.png)

A DNS rule was created to block connections to this domain, yielding the third flag:

![dnsblock](Screenshots/Summit/q3domainblock.png)

---

## Question 4: What is the fourth flag received after successfully detecting sample4.exe?

Host artifacts and Registry activity indicated the following modification by `sample4.exe`:

```
(PID) Process: (3806) sample4.exe
Key: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection
Operation: write
Name: DisableRealtimeMonitoring
Value: 1
```

This activity attempted to disable Windows Defender Real-Time Protection.

![artifacts](Screenshots/Summit/q4registry.png)

Using Sigma Rule Builder, I created a detection rule to block this specific Registry modification, yielding the fourth flag:

![sigmarule](Screenshots/Summit/q4rule.png)

---

## Question 5: What is the fifth flag received after successfully detecting sample5.exe?

Outgoing network connection logs from the victim machine over the previous 12 hours revealed consistent communication every 30 minutes:

```
2023-08-15 09:00:00 | Source: 10.10.15.12 | Destination: 51.102.10.19 | Port: 443 | Size: 97 bytes
```

![logs](Screenshots/Summit/q5.png)

A new Sigma Rule, `Sysmon Event Logs - Network Connections`, was created to block connections matching this pattern within the observed time frame, yielding the fifth flag:

![sigmarule2](Screenshots/Summit/q5rule.png)

---

## Question 6: What is the final flag received from Sphinx?

A list of commands executed post-exploitation was reviewed to understand the adversary's actions-on-objectives once remote access was obtained:

```
dir c:\ >> %temp%\exfiltr8.log
dir "c:\Documents and Settings" >> %temp%\exfiltr8.log
dir "c:\Program Files\" >> %temp%\exfiltr8.log
dir d:\ >> %temp%\exfiltr8.log
net localgroup administrator >> %temp%\exfiltr8.log
ver >> %temp%\exfiltr8.log
systeminfo >> %temp%\exfiltr8.log
ipconfig /all >> %temp%\exfiltr8.log
netstat -ano >> %temp%\exfiltr8.log
net start >> %temp%\exfiltr8.log
```

Using Sigma Rule Builder, I created a rule titled `Sysmon Event Log - File Creation and Modification` to detect and block any creation or modification within the `%temp%` directory, yielding the final flag:

![finalflag](Screenshots/Summit/final%20flag.png)

---

## Summary

The Summit challenge simulated a purple-team engagement in which adversarial activity was detected and mitigated across each level of the Pyramid of Pain. By progressing from atomic indicators (file hashes, IP addresses, domains) to more complex behavioral indicators (Registry modifications, network connection patterns, and file system activity), detection capabilities were strengthened and the simulated adversary's operational cost was progressively increased. Each detection control—hash blocklisting, firewall rules, DNS filtering, and Sigma-based detections—contributed to containing and ultimately displacing the threat actor (Sphinx) from the environment.

### Key outcomes

- SHA256 hash blocklisting prevented sample1.exe execution
- Firewall rule blocked C2 communication to `154.35.10.113`
- DNS blocking disrupted connections to `emudyn.bresonicz.info`
- Sigma rule detected tampering with Windows Defender Real-Time Protection
- Sigma rule detected anomalous outbound connections to `51.102.10.19`
- Sigma rule detected file creation and modification activity within `%temp%` associated with exfiltration

---

## Lessons Learned

- **Start with atomic indicators, but do not stop there.** Hashes and IP addresses are easily evaded; moving up the Pyramid of Pain to behavioral patterns produces more durable and resilient detections.
- **Correlate multiple telemetry sources.** File analysis, network logs, Registry monitoring, and Sysmon events together provide a complete picture of adversary activity; no single log source told the full story.
- **Rule tuning matters.** Sigma rules must be specific enough to detect malicious activity while minimizing false positives from legitimate administrative behavior.
- **Defense in depth is required.** No single control stopped the adversary; layered controls across endpoint, network, and DNS were necessary to detect and contain the intrusion.
- **Documentation accelerates response.** Maintaining indicators of compromise (IoCs) and detection rules enables faster detection and response when similar techniques recur.

