---
title: "Ransomware Types: How Each Attack Works and How to Protect Yourself"
meta_title: "6 Ransomware Types and How to Spot Them"
description: "Learn the main ransomware types, from crypto and locker ransomware to leakware and RaaS, how to identify them, and the steps for protection and recovery."
focus_keyword: "Ransomware Types"
slug: "ransomware-types"
date: "2026-11-30T23:05:00+02:00"
draft: false
archived: false
categories:
  - "ransomware"
featured_image: "ransomware-types.webp"
featured_image_alt: "Ransomware Types"
---

It usually starts quietly. An accountant opens what looks like an invoice on a Monday morning. 

By lunch, the shared drive is full of files with strange extensions, and a text file on every desktop explains that everything has been encrypted. The price to get it back is listed in Bitcoin, with a deadline.

That is a ransomware attack, and it is one of the most costly threats facing homes and businesses today. Ransomware is a type of malware that blocks access to your [data recovery Riyadh](https://datarecovery-sa.com/en/) or device until a ransom is paid. 

But "ransomware" is not one thing. Knowing [what is ransomware](https://datarecovery-sa.com/blog/en/ransomware-in-riyadh/) types are helps you judge how serious an incident is, what the attackers actually have, and which response makes sense.

This guide walks through each type, the families that made headlines, how to identify the ransomware type that hit you, and the basics of ransomware protection, removal and recovery.

## Where ransomware fits among malware types

Malware types are usually grouped by what they do: viruses and worms spread, trojans disguise themselves, spyware watches, and ransomware extorts. 

Many people still call it a "ransomware virus", but most modern ransomware is not a classic virus. 

It is delivered by other malware or by attackers who break in by hand, and its whole purpose is to turn access to your data into money.

## How a ransomware attack works

Most attacks follow a recognizable pattern:

1. **The way in**. Most infections start with a phishing email carrying a malicious attachment or link. Others come through unpatched software, exposed remote desktop (RDP) services, stolen passwords or compromised VPN accounts.
2. **Execution**. Once the attachment is opened or the flaw is exploited, the malware installs itself quietly.
3. **Spreading and preparation**. In business networks, attackers often spend days or weeks moving between machines, stealing credentials and disabling backups. The ransomware itself is frequently delivered by earlier "dropper" malware such as Emotet, QakBot, Dridex or Bumblebee.
4. **Encryption**. Files are encrypted, usually starting with the documents, databases and images people rely on most.
5. **The ransom note**. A text file or lock screen appears with payment instructions, typically in Bitcoin or another cryptocurrency, often with a countdown.

**One thing to remember throughout**: you are dealing with criminals. Paying does not guarantee a working decryption key, and agencies such as the FBI and CISA advise against paying.

## The 6 main ransomware types

Security researchers generally group ransomware into six basic types, with many variations in each. 

Some types overlap: a single modern attack can encrypt files, steal data and be run through a RaaS program at the same time.

| **Type** | **What the attacker does** | **Files encrypted?** | **Main pressure on the victim** |
| Crypto ransomware | Encrypts files | Yes | Losing data permanently |
| Locker ransomware | Locks the device or screen | Usually no | Losing access to the computer |
| Leakware (doxware) | Steals data, often encrypts too | Often | Public exposure of private data |
| Scareware | Shows fake infection alerts | Rarely | Fear and urgency |
| DDoS ransomware | Floods servers with traffic | No | Service downtime |
| Ransomware as a Service | Rents ransomware to affiliates | Depends on the strain | Scale: more attackers, more attacks |

### 1. Crypto ransomware (encryptors)

The most common and damaging type. Crypto ransomware encrypts files on the hard drive and connected shares with a strong algorithm, then demands a cryptocurrency ransom for the decryption key.

**Why it works**: Modern encryption is practically impossible to break without the key, so victims without backups feel they have no choice.

**How it usually arrives**: Email attachments, downloads from compromised websites, and exploited system vulnerabilities. Notable examples include CryptoLocker, Cerber, Bad Rabbit and Ryuk.

### 2. Locker ransomware (screen lockers)

Instead of encrypting files, a locker shuts you out of the device. A full-screen ransom demand covers the operating system and applications, often with a countdown clock to push you into acting fast.

**Why it is less dangerous**: Your files are usually untouched underneath. Booting into safe mode and running antivirus software can often remove a basic screen locker.

**Worth knowing**: Petya is often listed here because it locks the whole disk at boot level, but it does this by encrypting the drive's master file table, so it behaves like a hybrid of locker and crypto ransomware.

### 3. Leakware, doxware and double extortion

Leakware, also called doxware, exfiltrationware or extortionware, copies sensitive data out of the network before encrypting anything. The threat changes from "you will lose your files" to "everyone will see your files".

**Why it works**: Even a company with perfect backups may pay to avoid leaked customer records, contracts or personal photos, plus the reputational and legal fallout. Using stolen data and encryption together is known as double extortion.

**Examples**: REvil and Maze are well-known leakware operations. A related variation is police-themed ransomware, which pretends to be law enforcement and claims illegal activity was found on your device, demanding a "fine" to avoid prosecution.

### 4. Scareware

Fake security software or tech-support pop-ups that claim your computer is infected and push you to pay for a fix.

**Why it works**: It feeds on the fear that real ransomware has created. Some scareware locks the browser or screen, but most simply floods it with alarming alerts without damaging any files.

**When to suspect it**: Alerts from a product you never installed, urgent phone numbers to call, or a demand to pay before any "scan" finishes.

### 5. DDoS ransomware (ransom DDoS)

Rather than touching your files, attackers use botnets to flood your servers with junk traffic until websites and online services slow down or crash, then demand payment to stop.

**Who it targets**: Businesses that depend on being online, such as e-commerce stores, gaming platforms and financial services. Home users are rarely the target.

### 6. Ransomware as a Service (RaaS)

Less a type of malware than a business model. Developers build the ransomware, payment portals and leak sites, then rent them to "affiliates" who carry out the attacks. The developers take a percentage of every ransom.

**Why it matters**: RaaS lets attackers with little technical skill launch serious attacks, which is a big reason ransomware attacks grew so fast. High-profile RaaS examples include Cerber and REvil.

## Famous ransomware examples

A handful of families shaped how the world thinks about ransomware. Each could fill its own case study; here is the short version.

### The WannaCry ransomware attack

In May 2017, WannaCry spread to more than 200,000 computers in around 150 countries within days, hitting hospitals in the UK's National Health Service, factories and telecom companies. 

**What made it different** was that it behaved like a worm: it used EternalBlue, an exploit for a Windows SMB flaw that Microsoft had already patched (MS17-010), to jump from machine to machine with no clicks needed.

It demanded $300 in Bitcoin, rising to $600, and renamed encrypted files with the .WNCRY extension. A security researcher slowed the outbreak by registering a "kill switch" domain hidden in the code. 

The US and UK governments later attributed the attack to the North Korea-linked Lazarus Group. The lesson that still holds: a patch released months earlier would have stopped it.

### Other notable families

1. **Qilin**: A more recent RaaS operation that combines encryption with data theft, showing how modern ransomware keeps evolving.
2. **CryptoLocker (2013)**: Popularized modern crypto ransomware paid in Bitcoin.
3. **Locky and Cerber**: Mass email campaigns; Cerber was one of the first big RaaS offerings.
4. **Petya and NotPetya**: Petya locked whole disks; NotPetya (2017) looked like ransomware but worked as a destructive wiper, since data could not be recovered even after paying.
5. **Bad Rabbit**: Spread through fake Adobe Flash updates on compromised websites.
6. **SamSam and Ryuk**: Hands-on attacks against hospitals, cities and large companies, with very high ransom demands.
7. **GandCrab, REvil and Maze**: Industrialized RaaS and double extortion with public leak sites.
8. **Dharma**, **BitPaymer, DoppelPaymer, NetWalker and MedusaLocker**: Families that targeted businesses through exposed RDP and stolen credentials.

**Know more about**: [Recovery files after format](https://datarecovery-sa.com/en/services/after-format.html)

## Ransomware extensions and how to identify the ransomware type

Most crypto ransomware renames the files it encrypts, adding a new extension. These ransomware extensions, together with the ransom note, are the fastest way to identify which strain you are dealing with.

| **Family** | **Typical file extension** | **Ransom note clue** |
| WannaCry | .WNCRY | @Please_Read_Me@.txt and a red payment window |
| Locky | .locky (later .zepto, .odin and others) | Note named like _Locky_recover_instructions |
| Cerber | .cerber, later random extensions | Note in text and HTML, sometimes read aloud |
| Dharma (CrySiS) | .dharma, .wallet and many variants with an email address | FILES ENCRYPTED.txt |

Extensions change constantly between versions, so treat them as clues, not proof. To identify the ransomware type more reliably:

**Do not delete the ransom note or encrypted files**. They are evidence and may be needed for decryption.

**Upload a sample to an identification service**. ID Ransomware and the Crypto Sheriff tool on the No More Ransom Project analyze the note and an encrypted file to name the family.

**Check for a free decryptor**. If the family is known and its keys have been recovered, No More Ransom may offer a free decryption tool.

**Knowing the type also changes your next step**: a locker may only need removal, while leakware means you also have a data breach to handle.

## Ransomware removal and recovery: what happens after an attack

If ransomware gets through, the first hour matters. Each of these stages deserves its own guide, but the order is what counts:

### Isolate

Disconnect infected devices from the network and Wi-Fi to stop the spread. Do not shut everything down blindly, since memory can hold useful evidence for investigators.

### Identify

Use the ransom note and file extensions to identify the ransomware type, as described above.

### Remove

Ransomware removal with a reputable security tool, or a clean reinstall, gets rid of the malware. Removal does not decrypt your files; it only stops further damage.

### Recover

Ransomware recovery means restoring from clean backups, using a free decryptor if one exists, or working with a professional data recovery team. Only restore after the infection is fully removed, or the backups will be encrypted too.

When no public decryptor exists, specialist analysis sometimes finds another way. Our [documented .rox ransomware case](https://datarecovery-sa.com/en/case-studies/rox-ransomware-43000-files/) shows one example; the outcome depends on the strain and how it was used.

### Report

Report the incident to the authorities. In the US, CISA's StopRansomware program and the FBI's IC3 accept reports; if personal data was stolen, data protection rules may also require notifying affected people.

Whether to pay is ultimately the victim's decision, but payment funds further attacks, may break sanctions rules, and offers no guarantee that the key works or that stolen data will be deleted.

### **You can contact us directly** 

by phone, WhatsApp or email, or through the general contact page.

- [Start a case assessment→](https://datarecovery-sa.com/en/ransomware/assessment/)    
- [What should I do now?](https://datarecovery-sa.com/en/ransomware/first-steps/)

### Conclusion

Ransomware types differ in what they take from you: your files, your device, your privacy, your uptime, or simply your money through fear. 

Crypto ransomware and leakware are the most damaging today, and RaaS is the engine that keeps the volume of attacks high. 

The defenses, though, are consistent across every type: patch quickly, train people to spot phishing, keep offline backups, and have a plan before you need one. 

If an attack does happen, identifying the ransomware type first will tell you how bad it is and which recovery path makes sense.
