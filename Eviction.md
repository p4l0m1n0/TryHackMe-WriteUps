# Eviction

**TryHackMe Walkthrough Challenge**

https://tryhackme.com/room/eviction

## Description

Unearth the monster from under your bed.

## Objective

Sunny is a SOC analyst at E-corp, a manufacturer of rare earth metals for government and non-government clients. She receives a classified intelligence report indicating that an APT group (APT28) may be targeting organizations similar to E-corp. To act on this intelligence, she uses the MITRE ATT&CK Navigator to identify the TTPs employed by the APT group, determine whether the group has already intruded into the network, and stop it if it has.

---

### Q1: What is a technique used by the APT to perform both reconnaissance and initial access?

**Answer:** Spearphishing Link

![q1](Screenshots/Eviction/q1.png)

---

### Q2: Sunny identified that the APT might have moved forward from the recon phase. Which accounts might the APT compromise while developing resources?

**Answer:** Email Accounts

![q2](Screenshots/Eviction/q2.png)

---

### Q3: E-corp has found that the APT might have gained initial access using social engineering to make the user execute code for the threat actor. Sunny wants to identify if the APT was also successful in execution. What two techniques of user execution should Sunny look out for?

**Answer:** Malicious Link and Malicious File

![q3](Screenshots/Eviction/q3.png)

---

### Q4: If the above technique was successful, which scripting interpreters should Sunny search for to identify successful execution?

**Answer:** Powershell and Windows Command shell

![q4](Screenshots/Eviction/q4.png)

---

### Q5: While looking at the scripting interpreters identified in Q4, Sunny found some obfuscated scripts that changed the registry. Assuming these changes are for maintaining persistence, which registry keys should Sunny observe to track these changes?

**Answer:** Registry Run Keys

![q5](Screenshots/Eviction/q5.png)

---

### Q6: Sunny identified that the APT executes system binaries to evade defenses. Which system binary's execution should Sunny scrutinize for proxy execution?

**Answer:** Rundll32

![q6](Screenshots/Eviction/q6.png)

---

### Q7: Sunny identified tcpdump on one of the compromised hosts. Assuming this was placed there by the threat actor, which technique might the APT be using here for discovery?

**Answer:** Network Sniffing

![q7](Screenshots/Eviction/q7.png)

---

### Q8: It looks like the APT achieved lateral movement by exploiting remote services. Which remote services should Sunny observe to identify APT activity traces?

**Answer:** SMB/Windows Admin Shares

![q8](Screenshots/Eviction/q8.png)

---

### Q9: It looked like the primary goal of the APT was to steal intellectual property from E-corp's information repositories. Which information repository can be the likely target of the APT?

**Answer:** Sharepoint

![q9](Screenshots/Eviction/q9.png)

---

### Q10: Although the APT had collected the data, it could not connect to the C2 for data exfiltration. To thwart any attempts to do that, what types of proxy might the APT use?

**Answer:** External Proxy and Multi-hop Proxy

![q10](Screenshots/Eviction/q10.png)

---

### Q11:

*Pending — answer and screenshot to be added upon completion.*

---

## Summary

The Eviction challenge simulated a threat hunting engagement in which a SOC analyst leverages the MITRE ATT&CK framework to identify, validate, and neutralize APT28 activity within a target organization. By mapping adversary behavior across the ATT&CK matrix — from initial access through execution, persistence, defense evasion, discovery, lateral movement, collection, and exfiltration — the analyst can systematically detect and disrupt each phase of the intrusion.

Key techniques identified:

- **Initial Access:** Spearphishing Link
- **Resource Development:** Compromise of Email Accounts
- **Execution:** Malicious Link and Malicious File via Powershell and Windows Command Shell
- **Persistence:** Registry Run Keys
- **Defense Evasion:** Proxy Execution via Rundll32
- **Discovery:** Network Sniffing (tcpdump)
- **Lateral Movement:** SMB/Windows Admin Shares
- **Collection:** Sharepoint repositories
- **Exfiltration:** External Proxy and Multi-hop Proxy

---

## Lessons Learned

- **Map adversary activity to a structured framework.** Using MITRE ATT&CK provides a common language for describing TTPs and ensures no phase of the attack lifecycle is overlooked.
- **Cross-reference multiple detection layers.** Email accounts, scripting interpreters, registry keys, system binaries, network tools, and remote services each offer distinct visibility into adversary behavior; relying on any single source creates blind spots.
- **Persistence mechanisms leave forensic artifacts.** Registry Run Keys and script modifications are reliable indicators for detecting established footholds; monitor them continuously.
- **Living-off-the-land binaries require behavioral scrutiny.** Tools like Rundll32 and tcpdump are legitimate system utilities that can be repurposed by attackers; context and anomalies matter more than the binary itself.
- **Exfiltration can be chained through proxies.** Multi-hop and external proxies obscure C2 communication; network egress monitoring and proxy logs are critical for detecting data theft.
