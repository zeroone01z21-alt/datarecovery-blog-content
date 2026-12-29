---
title: "Latest Ransomware & Ransomware Extensions List 2027"
meta_title: "Latest Ransomware & Ransomware Extensions List 2027"
description: "The latest ransomware families to know at the end of 2026 include Qilin, The Gentlemen, n0n, Weaxor (.rox) and Sorry (.sorry)."
focus_keyword: "Latest Ransomware"
slug: "latest-ransomware-extensions"
date: "2026-12-29T19:10:00+02:00"
draft: false
archived: false
categories:
  - "ransomware"
featured_image: "01-data-recovery-canva-pptx-4.webp"
featured_image_alt: "Latest Ransomware"
---

**The latest ransomware families to know at the end of 2026 include Qilin, The Gentlemen, n0n, Weaxor (.rox) and Sorry (.sorry).** 

**Some add a fixed extension to every locked file, while others create a random one for each victim.**

## Is ransomware still a threat in 2026?

Yes. Ransomware remains a major and rapidly evolving threat in 2026. Check Point counted a record 2,830 victims between July and September, claimed by 117 different groups.

- Two changes matter for businesses in Saudi Arabia:
- There are more groups. Knowing one or two famous names is no longer enough.

They move faster. In December 2026, attackers used a new Windows server flaw to spread ransomware within a day of the fix being released.

**Read More**: [Ransomware Attack in Riyadh](https://datarecovery-sa.com/blog/en/ransomware-in-riyadh/)

## Latest ransomware and extensions

### Qilin ransomware

Qilin, also known as Agenda, is one of the two most active ransomware groups in the world. Check Point counted 366 victims on its website in the third quarter of 2026.

- **Extension**: random letters and numbers, different for each victim
- **Ransom note**: usually README-RECOVER- followed by the same random code
- **How it gets in**: phishing, stolen passwords, and exposed RDP or VPN
- **Free decryptor**: we found none
- Qilin steals data before locking it, and Saudi companies have appeared among its claimed victims.

**Read More**: [Qilin Ransomware](https://datarecovery-sa.com/blog/en/qilin-ransomware/)

### n0n ransomware

n0n is one of the newest names on this list. It appeared in September 2026, and by mid-December it had claimed about 400 victims. These are the group’s own claims, so the real number may be lower.

- **Extension**: .n0n, written with a zero in the middle
- **Ransom note**: n0n_READ_ME.txt
- **How it gets in**: weak or stolen passwords for VPN, RDP and cloud accounts
- **Free decryptor**: we found none

n0n is mainly a data theft group. Some researchers have not seen it lock files at all, while others have examined its locking tool.

That tool has an interesting weakness. SOCRadar found that each version uses one fixed key, and that two versions shared the same key. 

A key recovered from one case might therefore help another. The bad news is that n0n also deletes backups and wipes free space, so act quickly.

### .rox ransomware (Weaxor)

The .rox extension usually belongs to Weaxor, the successor of an older family called Mallox. 

It mainly targets Windows servers, especially those running SQL databases.

- **Extension**: .rox. Related versions use .weax, .wex and .wxx
- **Ransom note**: RECOVERY INFO.txt or RECOVERY INFORMATION.txt
- **How it gets in**: weak SQL Server passwords, exposed RDP and unpatched web servers
- **Free decryptor**: we found no public one

.rox is spreading again. In December 2026, attackers used a Windows web server flaw called NemesIIS to install it, and in one case hundreds of files were locked within seconds.

We know this extension first-hand. In one documented [case study](https://datarecovery-sa.com/en/case-studies/rox-ransomware-43000-files/), our team decrypted 43,380 .rox files for a client in Saudi Arabia, and no ransom was paid. Versions differ, so each new case needs its own examination.

### .Sorry and .Sorry1 ransomware

Sorry ransomware spread widely in 2026, in two waves. The first began in late April and hit websites on Linux servers through a serious flaw in cPanel, the control panel used by many hosting companies.

The second came in December and hit Windows servers. Sophos linked it to attacks consistent with the NemesIIS flaw.

- **Extension**: .sorry
- **Ransom note**: README.md
- **What it targets**: websites, databases, documents and archives
- **Free decryptor**: we found none
- **What about .sorry1?** We found no public research on this extension. It may be a new version or a copycat, so don’t assume that advice for .sorry applies to it. Keep the note and a few locked files for examination.

An older, unrelated ransomware from 2018 also used .sorry. The name of the ransom note helps tell them apart.

### .xxx ransomware

This is a good example of why the extension alone is not enough. At least three different ransomware families have used .xxx:

- **TeslaCrypt 3.0**: an old family whose master key was released in 2016, so free decryption tools exist
- **GlobeImposter**: leaves a note called how_to_back_files.html, and we found no free tool for it
- **help_dcfile**: seen in 2016, with no known decryptor

Two people can have the same .xxx ending and very different chances of recovery. The ransom note is what separates them.

### Other latest ransomware to know

The Gentlemen: competes with Qilin for first place, with 339 victims in the third quarter of 2026. It adds six random characters to each file.

- **Akira**: uses .akira. Police in 12 countries seized or disrupted more than 300 of its servers and domains on 9 December 2026.
- **LockBit 5.0**: adds sixteen random characters. Read More: LockBit Ransomware
- **INC Ransom**: uses .INC and threatens to publish stolen data.
- **Krybit**: first seen in 2026, uses .KRYBIT.
- **DeadLock**: uses .dlock, often after six random characters.
- **SafePay, Play and DragonForce**: use .safepay, .play and .dragonforce_encrypted.

## Ransomware file extensions list

Use this ransomware extensions list as a starting point. Compare both the extension and the ransom note, because criminals copy each other’s names.

| Extension | Likely ransomware | Ransom note |
| Random code | Qilin | README-RECOVER-[code].txt |
| Six random characters | The Gentlemen | README-GENTLEMEN.txt |
| Nine random characters | LockBit 3.0 | [code].README.txt |
| Sixteen random characters | LockBit 5.0 | ReadMeForDecrypt.txt |
| .n0n | n0n | n0n_READ_ME.txt |
| .rox, .weax, .wex, .wxx | Weaxor | RECOVERY INFO.txt |
| .sorry | Sorry | README.md |
| .xxx | GlobeImposter | how_to_back_files.html |
| .akira | Akira | akira_readme.txt |
| .KRYBIT | Krybit | RECOVER-README.txt |
| .dlock | DeadLock | READ ME.[code].txt |
| .safepay | SafePay | readme_safepay.txt |

## Common ransomware file extensions from older attacks

You may still meet these on old computers, old backups or copycat attacks:

1. **.lockbit**: LockBit 2.0 and earlier
2. **.WNCRY**: WannaCry Ransomware
3. **.RYK**: Ryuk Ransomware
4. **.locky, .zepto, .odin, .thor and .osiris**: Locky
5. **.ecc, .ezz, .exx, .xyz, .zzz, .ttt and .micro**: TeslaCrypt
6. **.phobos**: Phobos
7. **.djvu**: STOP/Djvu, which often hits home users
8. **.locked, .encrypted and .crypt**: used by many families, so they prove very little

## How to identify ransomware from its extension

1. **Look at the full file name**. In report.xlsx.rox, the last part is the clue.
2. **Find the ransom note**. It’s usually a .txt, .html or .md file in the same folder.
3. **Compare the two**. If they point to different families, trust neither yet.
4. **Check a trusted service**. No More Ransom, a project supported by Europol, can check a sample. Choose a file with no private information.
5. **Ask a specialist** if the extension is random, new or missing.

Renaming the file back won’t help. The content itself has been changed, not only the name.

## Main types of ransomware behind these extensions

An extension tells you the name. The type tells you what happened to your data.

### Crypto ransomware

Crypto ransomware encrypts your files and asks for money in return for the key. Your computer still starts, but your documents, photos and databases won’t open.

Most names on this page belong to this type, including Qilin, Weaxor and Sorry. It’s the most serious type for your data, because removing the malware doesn’t bring the files back.

### Locker ransomware

Locker ransomware blocks the whole device instead of the files. You see a full-screen message and can’t reach your desktop or phone.

This type usually leaves the files underneath untouched, so the chances of getting them back are often better. You won’t normally see a new file extension either. 

Don’t reset the device before someone checks it, because a reset can erase what the ransomware left alone.

### Ransomware as a Service

[Ransomware](https://datarecovery-sa.com/en/ransomware/) as a Service (RaaS) is a business model more than a type of malware. One group builds the ransomware and rents it to partners, who carry out the attacks and share the ransom.

Think of a franchise: one brand, many branches. That’s why two attacks by the same group can start in very different ways. Qilin, The Gentlemen and LockBit all work like this.

**Read More**: [Ransomware Type](https://datarecovery-sa.com/blog/en/ransomware-types/)

## What does crypto ransomware typically do to your files?

Crypto ransomware scrambles the content of your files with strong encryption, often renames them with a new extension, and leaves a note asking for payment. 

The files are still on your disk, but they can’t be read without the right key.

**It usually happens in this order:**

1. **It looks for valuable files**. Documents, images, databases, backups and shared folders come first.
2. **It closes the programs using them**. Database and backup services are stopped so their files can be locked.
3. **It encrypts the content**. Some families lock the whole file. Others lock only parts of large files to save time.
4. **It changes the name**. This is when .rox, .sorry or a random code appears.
5. **It removes the easy way back**. Many families delete Windows shadow copies and any backups they can reach.
6. **It leaves the note**. Many groups also threaten to publish data they copied earlier.

**Step 3 matters for recovery.** When only parts of a large database are locked, some of the information inside may still be readable to a specialist.

## What to do if your files have a strange extension

Take a breath first. Rushed decisions are how recoverable files get lost.

### 1. Disconnect the device

Unplug the network cable and turn off Wi-Fi. If it’s a company server, call your IT lead before you shut anything down.

### 2. Protect your backups

Unplug backup drives, and don’t connect a healthy backup to an infected computer.

### 3. Save the evidence

Photograph the note, the extension and the time. Keep the note and the locked files exactly as they are.

### 4. Don’t rename, delete or reinstall

New data can overwrite files that might have been recovered.

### 5. Avoid random decryptors

A tool made for one family can damage files locked by another. This is a real risk with shared extensions such as .xxx and .sorry.

### 6. Don’t rush to pay

Payment funds the next attack, and it doesn’t guarantee your files or your privacy.

**Read More**: [Ransomware Attack: What to Do in the First Hour](https://datarecovery-sa.com/blog/en/ransomware-first-hour-data-recovery/)

## How 01 Data Recovery helps you in Riyadh

You don’t need to know the name of the ransomware. Send us what you see, and we’ll start from there. We’re [Zero2One (01), your Data recovery Saudi](https://datarecovery-sa.com/en/) team in Al Olaya, Riyadh, and we also serve Jeddah and Dammam and all saudie towns.

**After an attack, our team can:**

**Identify the family and version** from the extension, the note and sample files.

**Check for a valid decryption** method for your exact case.

**Examine servers, NAS, RAID** and disks for data that was deleted or only partly locked.

**Check your backups and databases,** including damaged ones.

**Run a limited test first**, so you see what is usable before the full work begins.

The inspection and diagnosis are free. You approve the scope, cost and expected time before any recovery begins.

### Can 01 Data Recovery decrypt my files?

**Yes**. We decrypted 43,380 .rox files for one client. Other families have no known method today, and recovery then depends on backups, deleted data and other copies. 

We tell you which case is yours after the examination.

- **Call or WhatsApp** [+966 53 101 0903](https://wa.me/966531010903)
- [start a case assessment online](https://datarecovery-sa.com/en/ransomware/assessment/)

## How to protect your files from the latest ransomware

### 1. Update your servers now

If you run a website on Windows IIS, install the December 2026 .NET Framework updates and restart the server. 

The fix isn’t complete without the restart. Windows Server 2012 R2 doesn’t receive this fix, so plan to replace it.

If you use cPanel, ask your hosting company to confirm that the 2026 security updates are installed.

### 2. Lock down remote access and databases

Don’t leave RDP or SQL Server open to the internet. Use strong passwords, and turn on multi-factor authentication for VPN, email and administrator accounts.

### 3. Use antimalware, but don’t rely on it alone

Good antimalware can stop many known families before they run. It can’t undo encryption, and it may miss an attacker who logs in with a stolen password.

**Read More**: [Anti-Ransomware in Saudi Arabia](https://datarecovery-sa.com/blog/en/anti-ransomware-saudi-arabia/)

### 4. Keep one backup offline

Most families on this list look for backups first. Keep one copy unplugged or in storage that can’t be changed, and open a few files from it every month.

Read More: [The 3-2-1 Backup Rule](https://datarecovery-sa.com/blog/en/backup-3-2-1-rule/)

### 5. Be careful with cracked software and email attachments

Both are common ways in, especially for small offices and home users.

## FAQs about ransomware extensions

### What are some common file extensions used by ransomware?

Current examples include .akira, .rox, .sorry, .n0n, .safepay and .play. Qilin, The Gentlemen and newer LockBit versions use random characters instead.

### What is the newest ransomware in 2026?

New names appear every month. n0n, first seen in September 2026, is among the newest groups to claim hundreds of victims. The Windows version of Sorry followed in December.

### Can I open a file with a ransomware extension?

No. Changing the extension or using another program won’t work, because the content is encrypted. Keep the file as it is.

### Do you get your files back if you pay ransomware?

There’s no guarantee. Some victims receive a tool that fails or damages files, and others are asked to pay again.

### What is the best ransomware recovery software?

No single program works for every family. Start by identifying the ransomware, then check No More Ransom for a tool made for that exact version. Never test a tool on your only copy.

### Can two ransomware families use the same extension?

Yes. .xxx and .sorry have both been used by more than one family. That’s why the ransom note and a sample file matter as much as the extension.
