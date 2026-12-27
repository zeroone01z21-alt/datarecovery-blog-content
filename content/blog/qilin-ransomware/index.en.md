---
title: "Qilin Ransomware: How It Works & How to Protect Your Business"
meta_title: "Qilin Ransomware: How to Protect Your Business"
description: "Qilin ransomware (Agenda) is among the most active RaaS groups in the world. Learn how a Qilin ransomware attack unfolds, the risk to Saudi organisations, and what to do if you’re hit."
focus_keyword: "Qilin Ransomware"
slug: "qilin-ransomware"
date: "2026-12-20T21:50:00+02:00"
draft: false
archived: false
categories:
  - "ransomware"
featured_image: "qilin-ransomware.webp"
featured_image_alt: "Qilin Ransomware"
---

Picture an ordinary Sunday morning in Riyadh. The accounts team logs in and can’t open a single invoice. The shared drive is full of files with strange extensions, and a text file called a ransom note is sitting on every desktop.

By midday the company learns two things: its data is encrypted, and someone outside the building has already copied it.

That is what a Qilin (Ransomware Attack) looks like from the inside. Qilin has grown from a little-known operation into one of the biggest names in cybercrime.

This guide explains what Qilin is, how its attacks work, why Saudi organisations are on its radar, and what you can do before and after an incident.

## What Is Qilin Ransomware?

Qilin, also known as Agenda, is a Russian speaking [ransomware](https://datarecovery-sa.com/blog/en/ransomware-in-riyadh/) as a service (RaaS) operation that first appeared in 2022. It launched under the Agenda name in August 2022 and was renamed Qilin the following month.

Its first victim appeared on its darknet leak site in October 2022, and activity has grown steadily since.

The name comes from Chinese mythology, where the qilin is a creature that combines a dragon with a horned beast and is sometimes compared to a unicorn. Despite the name, the group has no known link to China. 

Researchers tie it to Russian-speaking cybercriminals. Security vendors track it under other names too. Blackpoint lists Gold Feather, Phantom Mantis and Water Galura as aliases.

**Read More**: [WannaCry Ransomware](https://datarecovery-sa.com/blog/en/wannacry-ransomware/) | [Ryuk Ransomware](https://datarecovery-sa.com/blog/en/ryuk-ransomware/)

### Hit by a ransomware attack?

The examination result is the basis of the estimate. Recovery chances differ from one case to another.

- [Start a case assessment→](https://datarecovery-sa.com/en/ransomware/assessment/)
- [What should I do now?](https://datarecovery-sa.com/en/ransomware/first-steps/)

### How the Ransomware-as-a-Service Model Works

Qilin isn’t a single hacker or a single piece of malware. It’s a criminal business. The core team builds the ransomware, runs the leak site and handles negotiations. 

Affiliates, the independent attackers who rent the platform, break into victims’ networks.

The split is generous to the attackers. Affiliates earn 80% of ransom demands under $3 million and 85% of payments over $3 million. 

That revenue share is a big part of why Qilin attracts skilled affiliates, and why its attacks differ so much in how they begin.

### Qilin Among Other Ransomware Types

Not all ransomware works the same way, so knowing the main ransomware types helps put Qilin in context:

- Crypto ransomware encrypts files and demands payment for the key.
- Locker ransomware locks users out of the device entirely.
- Double-extortion ransomware steals data before encrypting it, then threatens to publish it.
- RaaS operations rent their malware and infrastructure to affiliates.

Qilin falls into the last two groups. It’s a RaaS platform built around double extortion.

**Read More**: [REvil Ransomware](https://datarecovery-sa.com/blog/en/revil-ransomware/) | [Ryuk Ransomware](https://datarecovery-sa.com/blog/en/ryuk-ransomware/)

## How Big Is the Qilin Threat Today?

Qilin is no longer a niche group. It claimed 1,358 victims between April 2025 and March 2026, a 443% rise on the previous 12 months, which made it roughly one in every five to six publicly disclosed ransomware victims worldwide. 

Check Point ranked it the top ransomware operation in Q1 2026 by listed victims. Rivals do catch up occasionally. In June 2026, The Gentlemen pushed Qilin off the top spot for the first time in many months, with 115 victims against Qilin’s 78.

Its victim list covers almost every sector. Earlier targets included the street newspaper The Big Issue, automotive parts maker Yanfeng and the Australian court service. 

Blackpoint notes that small and medium-sized businesses make up much of its victim base, with manufacturing and construction & engineering as top targets, in an opportunistic style.

**Learn More**: [How to Prevent Ransomware](https://datarecovery-sa.com/blog/en/how-to-prevent-ransomware/)

## The Synnovis Attack: Why Healthcare Is a Favourite Target

Qilin became front-page news in June 2024. An attack on Synnovis, the pathology firm that runs blood testing for several London hospitals, forced the hospitals to declare a critical incident and cancel operations. 

Qilin reportedly demanded US$50 million. The gang also claimed in media interviews that the attack was a political protest. That claim didn’t fit the group’s history or the size of the ransom demand.

The damage lasted long after the attack. As of January 2026, 161,560 pathology reports were still not entered into NHS patient records, and 122 patient-safety incidents had been recorded.

Hospitals are attractive targets because they combine complex IT systems with tight budgets. There’s also a huge difference between a factory losing a few days of production and a hospital unable to treat cancer patients. Attackers see that urgency as leverage.

## Qilin Ransomware in Saudi Arabia and the Gulf

Gulf states including the UAE, Saudi Arabia, Qatar and Oman have become high-value targets for ransomware groups. 

A 2025 report from Naif Arab University for Security Sciences found that 48 ransomware groups targeted organisations in Arab countries during 2025, with the UAE, Saudi Arabia and Egypt accounting for most recorded incidents.

Qilin is part of that picture. CYFIRMA reported that ransomware incidents rose sharply in Saudi Arabia in 2025, with groups such as KillSecurity, Everest and Qilin carrying out significant attacks on Saudi-based organisations. 

Public ransomware trackers still list Saudi companies among Qilin’s claimed victims in 2026.

For local organisations this matters on two fronts: business continuity and compliance. Saudi Arabia has strengthened its Essential Cybersecurity Controls (ECC). 

A data leak after a ransomware attack can therefore create regulatory problems on top of the operational ones.

**Read more about**: [Ransomware Types](https://datarecovery-sa.com/blog/en/ransomware-types/)

## How a Qilin Ransomware Attack Unfolds

Every affiliate works a little differently, but most Qilin intrusions follow a recognisable path. Each stage below deserves a deeper explanation, which our dedicated guides cover.

### Initial Access

Affiliates usually get in through the easiest open door. Blackpoint has observed phishing emails with malicious attachments and valid credentials that had been leaked. 

Exposed RDP and VPN services are another common entry point. Unpatched edge devices are a third. 

In June 2026, Arctic Wolf investigated several separate intrusions that ended in Qilin deployment, all starting with exploitation of CVE-2026-0257 in Palo Alto Networks firewall appliances. 

Earlier campaigns exploited CVE-2023-27532 in Veeam backup software (MITRE ATT&CK T1190).

### Persistence and Defence Evasion

Once inside, attackers try to stay hidden and stay in. Qilin runs PowerShell and command-line scripts, injects code into legitimate processes, and makes registry changes so it survives a reboot. It also tries to disable security tools first. 

The MS-ISAC warned in April 2026 that Qilin was using a tool to disable endpoint defences before encryption.

### Lateral Movement and Data Theft

Next, the affiliate spreads across the network and copies valuable data. This is where double extortion begins. 

ManageEngine notes that exfiltration happens hours to days before the encryptor runs, so the extortion leverage exists whether or not the victim can recover.

### Encryption and the Ransom Note

Finally, the ransomware encrypts files and leaves a ransom note. Files are encrypted with AES-256 or ChaCha20, and RSA-4096 or RSA-2048 protects the keys. 

If the ransom goes unpaid, the victim is listed on the leak site. Qilin also deletes Windows Volume Shadow Copies (VSS) so the quick restore points administrators rely on are gone.

## Why Qilin Is So Hard to Stop

A few attributes set Qilin apart from many other ransomware families:

- **Cross-platform reach**: It started as the Go-based Agenda strain in mid-2022 and was later rewritten in Rust, which added cross-platform reach and stronger evasion.
- **Virtualisation attacks**: Acronis researchers found functionality that can identify VMware ESXi hosts and change their configuration before the ransomware is deployed. A single hit on a hypervisor can take down dozens of servers at once.
- **Per-victim customisation**: Affiliates can tune the payload for each network they break into.
- **No easy way out**: As of August 2026 there was no free decryptor for any Qilin variant, and the Qilin.B variant uses an encryption scheme designed to make recovery without the attacker’s key impossible.

## How to Protect Your Organisation from Qilin

Good ransomware defence works “left of boom”, before encryption ever starts. It’s also far cheaper than recovering after the fact. Here is an overview of the main layers. Each is a topic of its own.

### Immutable and Offsite Backups

Qilin deliberately deletes backups it can reach. An immutable “vault” backup, stored offsite or offline, is the one copy attackers can’t touch. Backups are only as good as your last successful restore test, so run recovery exercises regularly, ideally monthly.

### Patch and Vulnerability Management

Prioritise patching anything internet-facing: firewalls, VPN gateways, remote access tools and backup servers. Qilin affiliates move quickly on newly published vulnerabilities, so delays are expensive.

### Strong Identity Controls

Use unique, hard-to-crack passwords and turn on multi-factor authentication (MFA), especially for remote access and admin accounts. Stolen credentials are one of the cheapest ways in.

### Endpoint Detection and Layered Antivirus

A modern endpoint detection and response (EDR) tool can spot the suspicious script activity, process injection and registry changes that come before encryption. 

Some organisations use one antivirus product for email and another for endpoints to add a second layer against spear phishing.

### Network Segmentation and Zero Trust

Segment your network and move toward a Zero Trust Architecture (ZTA). If one machine is compromised, segmentation limits how far the attacker can spread.

### Device and Software Control

Restrict personal devices, USB storage and unauthorised software on the corporate network. Where you can, move to an application allowlisting model.

### Staff Awareness

Employees are often the first line of defence. Regular training on phishing and other common attack methods reduces the chance that one click opens the door.

### Incident Response Readiness

Don’t wait for a real incident to test your plan. Simulate a Qilin-style attack to measure mean time to detect and respond (MTTD/MTTR). 

Run a tabletop exercise where recovery isn’t possible, so leaders, insurers, legal advisers and third parties know their roles. 

For indicators of compromise (IOCs), the US Department of Health and Human Services publishes a Qilin threat profile that security teams can feed into their threat intelligence.

## What to Do If You Suspect a Ransomware Attack

**A ransom note on screen**, or many files failing to open at once, calls for calm, organised action. If the devices belong to a business, involve your IT lead before anyone touches servers or storage.

**Protect what hasn’t been affected**. Isolate the suspected devices from the network where possible, and use a clean device to communicate. Keep healthy backups away from the compromised environment.

**Document everything**. Record when the problem was discovered, which services stopped, which devices are affected, and every action taken since. Keep the ransom note and the logs exactly as they are.

**Avoid unnecessary changes**. Don’t format devices, delete encrypted files or run unknown “decryptor” tools on the originals. Never post the ransom note or company data on public sites to ask for a diagnosis.

**Be careful about shutting down**. Whether to power off a machine depends on whether you can isolate it, the risk of further damage, and whether evidence needs to be preserved. Don’t mass-shut down servers on the strength of a guide like this one. Follow your incident response lead.

### Information to Prepare Before Contacting a Specialist

- The type of affected device or system
- The approximate time the problem was discovered
- Whether work has stopped completely or partially
- Whether any backups are known to exist
- Which data you need back first

Final Thoughts

Qilin shows how far ransomware has come. It’s a professional criminal service with affiliates, negotiators and a leak site, and businesses of every size are its targets. 

The organisations that come through these attacks best are the ones that prepared: they tested their backups, patched their edge devices, and knew exactly who to call.

If your systems have been hit by ransomware, or you want to know how ready your environment is, [Zero2One Data Recovery](https://datarecovery-sa.com/en/) can help you assess the damage, protect what’s left, and plan the safest route to getting your data back.

## Suggested FAQ section

### Is Qilin ransomware from China?

No. The name comes from a creature in Chinese mythology, but the group behind it is linked to Russian-speaking cybercriminals.

### How does a Qilin ransomware attack start?

Most attacks begin with phishing emails, stolen or leaked credentials, exposed RDP or VPN services, or vulnerabilities in unpatched firewalls and remote-access devices.

### Can Qilin-encrypted files be decrypted for free?

Currently there’s no free public decryptor for Qilin. Recovery usually depends on clean, isolated backups. A specialist can still assess the case before you make any decision.

### Should we pay the Qilin ransom?

Paying doesn’t guarantee your data comes back or that stolen data won’t be leaked, and it funds future attacks. Speak to incident response specialists, legal advisers and the relevant authorities before considering it.

### Does Qilin target companies in Saudi Arabia?

Yes. Threat reports list Qilin among the ransomware groups attacking Saudi-based organisations, and Saudi companies appear among its claimed victims.

### What is the single most effective defence against Qilin?

No single control is enough. Tested, immutable offsite backups are the most important safety net, combined with fast patching, MFA and endpoint detection.
