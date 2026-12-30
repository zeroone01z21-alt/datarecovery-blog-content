---
title: "n0n Ransomware: Removal and Data Recovery in Saudi Arabia"
meta_title: "n0n Ransomware: How It Attacks & How to Recover Files"
description: "What is n0n ransom, and how does it attack with AI? See the signs, n0n ransomware removal steps, .n0n file recovery options and help in Saudi Arabia."
focus_keyword: "n0n Ransomware"
slug: "n0n-ransomware"
date: "2026-12-30T20:04:00+02:00"
draft: false
archived: false
categories:
  - "ransomware"
featured_image: "01-data-recovery-canva-pptx-6.webp"
featured_image_alt: "n0n Ransomware"
---

Nobody clicked on a strange link. Nobody downloaded anything. Someone simply logged in to the company VPN at 2 a.m. with a real username and a real password.

By morning, customer files had been copied, the backups were gone, and a file called n0n_READ_ME.txt was waiting on the desktop.

## What is n0n ransom?

**n0n ransom, or n0n ransomware, is an extortion operation that breaks in with stolen passwords, copies a company’s data and threatens to publish it.** 

![N0n Ransomware message](nora-n0n-note-preview.webp)

In some attacks it also locks files with the .n0n extension or deletes them together with the backups.

The name is written with a zero between two small letters n. It isn’t related to older ransomware called “Non”, so a tool made for that one won’t open .n0n files.

### n0n at a glance

**When did it appear?** September 2026

**What does it want?** Bitcoin, in return for not publishing stolen data

**How does it get in?** Weak or stolen passwords for VPN, remote desktop (RDP) and cloud accounts

**What do locked files look like?** They end in .n0n

**What is the ransom note called?** n0n_READ_ME.txt

**Does it use AI?** Yes, as an assistant to human attackers

**Is there a free decryptor?** We found no public one

**Is it still active?** Yes, with new claims in the last days of December 2026

## Is n0n really ransomware?

**Researchers don’t fully agree**. CYFIRMA says it hasn’t found a working sample that locks files. 

SOCRadar recovered the code of n0n’s locking tool from a server that the attackers left exposed.

For a victim, the practical answer is simple. Expect stolen data in every case, and check separately whether your files were locked or deleted.

**Read More**: [Ransomware Type](https://datarecovery-sa.com/blog/en/ransomware-types/) 

### Who is behind n0n?

Nobody has named the people behind it. SOCRadar believes that several operators work together, and found no clear link to a country. Their tools and website are in English, and their motive is money.

## How does n0n attack?

n0n attacks by logging in, not by breaking in. Think of a thief who finds your office key online. He doesn’t force the door, so the alarm stays quiet.

**How an n0n ransomware attack happens:**

1. **They find a working password**. They try leaked or weak passwords on VPN devices, RDP and cloud accounts.
2. **They create a hidden account**. Names such as svc_upd or svc_reg look like normal system accounts.
3. **They collect what matters**. Customer records, email, saved passwords and databases are copied out.
4. **They stop your services**. Databases, websites and security software may be switched off.
5. **They remove your way back**. Shadow copies and reachable backups are deleted, and free disk space is wiped.
6. **They lock or delete the files**. Some victims see .n0n files. Others find that the data is gone.
7. **They go public**. The company appears on n0n’s website with a deadline, and its customers or the media may be contacted.

## How does n0n use AI?

n0n uses an AI coding agent to write, fix and adapt its attack scripts. SOCRadar’s research found hundreds of these scripts, and more than $7,200 spent on AI services by October 2026.

It isn’t a robot attacking on its own. People choose the victims and give the orders, and the AI does the slow work for them.

What this means for you:

- **A small team can attack many companies**. Each script can be adjusted quickly for a new network.
- **You may have less time to react**. Checking alerts once a week isn’t enough.
- **The basics still work**. AI didn’t help them guess a login that needs a second step on your phone.

**AI makes the attacker faster**. It doesn’t make a stolen password work where multi-factor authentication is set up properly.

## How to tell if you have n0n ransomware

The clearest signs are files ending in .n0n and a note called n0n_READ_ME.txt. Look for these details too:

- New administrator accounts that nobody in your team created
- VPN or RDP logins at strange hours or from unusual places
- Backups, shadow copies or cloud storage that suddenly disappeared
- Database, website or antivirus services that stopped
- Firewall rules that now block everything
- An email saying that your data will be published

**For IT teams**: check for svc_upd and svc_reg accounts, a startup entry named n0nNote, files ending in .n0n.tmp, and the folder C:\Users\Public\n0n.

## What if you received only an email?

Don’t panic, and don’t ignore it. n0n often lists companies before anything is confirmed. 

Ask your IT team to check recent logins, new accounts and large uploads before you reply to anyone.

## What to do after an n0n ransom attack

Take a breath first. With n0n, the order of your steps matters, because the attackers may still have a valid password.

### 1. Close the access they used

Disable the compromised account, end all open sessions, and turn off VPN and RDP for now. Changing one password isn’t enough if a hidden administrator account still exists.

### 2. Disconnect the affected devices

Unplug the network cable and turn off Wi-Fi. Don’t forget cloud accounts and hosting panels, because n0n attacks those too.

### 3. Get help quickly if the attack is still running

This is where n0n differs from many other families. Its scripts can wipe free disk space and lock new files every few minutes, even without a network connection.

Every minute of wiping reduces what can be recovered. Call your IT lead or a specialist immediately, and ask whether the machine should be powered off.

### 4. Protect the backups that survived

Disconnect them, and check your cloud storage for older versions or deleted items that can still be restored.

### 5. Save the evidence

Photograph the note, the file names and the time. Keep the locked files, the note, the emails and your VPN and server logs.

### 6. Find out what was stolen

If personal data is involved, Saudi law may require you to notify SDAIA within 72 hours of becoming aware of the breach. Speak to a legal adviser early.

**Have your files been locked or deleted?** 

Contact 01 Data Recovery from a clean device.

- **Call or WhatsApp** [+966 53 101 0903](https://wa.me/966531010903),
- [Start a case assessment online](https://datarecovery-sa.com/en/ransomware/assessment/).

**Read More**: [Ransomware Attack in Riyadh](https://datarecovery-sa.com/blog/en/ransomware-in-riyadh/)

## Should you pay the n0n ransom?

We advise against it. Payment can’t bring back data that was deleted, and nobody can prove that stolen copies were destroyed.

There is one more warning sign. SOCRadar reported that n0n asked some victims for 10% of the ransom just to enter the negotiation page.

## n0n ransomware removal: how to clean your systems

**n0n ransomware removal means deleting the locking tool, the hidden accounts and the scheduled tasks, and closing every login the attackers used. It does not bring your files back.**

Make a copy of the locked files and the note before you clean anything.

### 1. Remove the hidden accounts

Review every administrator account on servers, VPN devices, cloud services and backup systems. Delete the ones nobody can explain.

### 2. Check what runs automatically

Look at scheduled tasks, startup entries and remote access tools. n0n can use a scheduled task to lock files again every five minutes.

### 3. Scan and clean one device at a time

Use updated security software, and keep cleaned devices away from the ones still waiting.

### 4. Change every password and key

Include VPN, email, administrator, database and hosting passwords, as well as cloud access keys. Do it from a clean device.

### 5. Rebuild the important servers

A fresh installation from clean media is safer than trusting a server where strangers had full control. Use new disks where you can, so the originals stay available for recovery.

### 6. Restore your data last

Bring files back only when the network is clean and the old logins no longer work.

## Can you recover .n0n files?

Sometimes. n0n has a weakness that many families don’t have, but it also destroys more than most.

### Is there an n0n decryptor?

We found no free public n0n decryptor. There is still a reason to keep your locked files.

Most modern ransomware creates a new key for every victim. SOCRadar found that each version of n0n’s tool uses one fixed key, and that two versions shared the same one. 

If that key is found in the tool or in another case, it may unlock more than one victim’s files.

This depends on having the right version, so it’s a possibility and not a promise.

## What if the files were deleted, not locked?

A key can’t help here, because there is nothing left to unlock. Recovery then depends on what the attackers missed:

- Offline backups. This is the most reliable route.
- Cloud versions. Some services keep deleted or older files for a limited time.
- Deleted data on disks. It may be recoverable if the wiping didn’t finish or didn’t reach that disk.
- Other copies. Check email, old laptops, your accountant, clients and suppliers.

## How 01 Data Recovery helps n0n victims in Saudi Arabia

n0n leaves a confusing scene: some files locked, some deleted, and some untouched. The first job is to separate them. That’s where we start at Zero2One (01), your [Data recovery Saudi](https://datarecovery-sa.com/en/) team in Al Olaya, Riyadh.

Our [ransomware](https://datarecovery-sa.com/en/ransomware/) team can:

- **Confirm whether** it’s really n0n from the note, the file names and samples.
- **Look for the locking tool** or its key on the affected devices.
- **Examine servers**, NAS, RAID and disks for deleted data that wasn’t wiped.
- **Check backups,** databases and virtual machines, including damaged ones.
- **Run a limited test first**, so you see what is usable before the full work begins.

The inspection and diagnosis are free. You approve the scope, cost and expected time before any recovery begins.

If your data was only stolen and nothing is missing, we’ll tell you so. That case needs a security team and a legal adviser more than a recovery lab.

### How many victims does n0n have?

The group grew very quickly. [Comparitech counted 124 named victims](https://www.comparitech.com/news/ransomware-roundup-november-2026/) in November 2026, more than any other ransomware group that month. Only seven of those attacks had been confirmed.

That gap matters. n0n lists some companies only by a number, such as “Company #127”, to create pressure before giving a name.

### Has n0n attacked companies in Saudi Arabia?

n0n has claimed several victims linked to Saudi Arabia since October 2026, in areas such as education, retail and port operations. 

A claim on a criminal website doesn’t prove that the attack happened.

Still, the method should worry any business in Riyadh, Jeddah or Dammam. n0n doesn’t need a rare weakness in your systems. 

It needs one employee who uses the same password everywhere.

### How is n0n different from Qilin and LockBit?

Qilin and LockBit rent their tools to partners and usually lock files with a new key for each victim. n0n focuses on stolen data, and it may delete files instead of locking them.

That changes the recovery work. With LockBit, the main question is often the version. With n0n, it’s whether the data still exists.

Read More: [Qilin Ransomware](https://datarecovery-sa.com/blog/en/qilin-ransomware/) | [LockBit Ransomware](https://datarecovery-sa.com/blog/en/lockbit-ransomware/) | [WannaCry Ransomware](https://datarecovery-sa.com/blog/en/wannacry-ransomware/)

## How to protect your business from n0n ransomware

Start with your logins. Where SOCRadar could trace how n0n got in, it was with a password, key or session that already worked.

### 1. Turn on multi-factor authentication

Use it for VPN, RDP, email, hosting panels and every administrator account. An app or security key is safer than a code sent by SMS.

### 2. Replace old and shared passwords

Give each person their own account. Remove the accounts of former employees and old contractors.

### 3. Clean up cloud keys

Access keys saved in old scripts and shared files work like passwords. Delete the ones you don’t use, and change the rest regularly.

### 4. Keep one backup they can’t delete

n0n deletes any backup it can reach, including some held by hosting providers. Keep one copy offline or in storage that can’t be changed, under a separate login.

**Read More**: [The 3-2-1 Backup Rule](https://datarecovery-sa.com/blog/en/backup-3-2-1-rule/)

### 5. Watch for new administrators

Set an alert for new administrator accounts and for logins outside working hours. With n0n, that may be your earliest warning.

## FAQs about n0n ransomware

### Is n0n the same as Non ransomware?

No. “Non” is an older, unrelated name. n0n is written with a zero and appeared in September 2026.

### Can I open a .n0n file by removing the extension?

No. The content is encrypted, so changing the name won’t help. Keep the file exactly as it is.

### Does n0n ransomware removal bring my files back?

No. Removal cleans your systems and closes the attackers’ access. Recovering the files is a separate job.

### Is n0n run entirely by AI?

No. People direct the attacks. The AI helps them write and repair scripts faster.

### Can 01 Data Recovery decrypt .n0n files?

We can’t promise it before we see the case. We can check the version, look for a usable key, and examine your disks and backups. Then we tell you what is realistic before you decide.
