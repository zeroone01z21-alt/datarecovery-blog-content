---
title: "Ryuk Ransomware: Removal and Data Recovery in Saudi Arabia"
meta_title: "Ryuk Ransomware: Removal & File Recovery in Saudi Arabia"
description: "What is Ryuk ransomware, and is it still a threat? See how it works, the warning signs, Ryuk ransomware removal steps and your file recovery options."
focus_keyword: "Ryuk Ransomware"
slug: "ryuk-ransomware"
date: "2026-12-27T02:02:00+02:00"
draft: false
archived: false
categories:
  - "ransomware"
featured_image: "trojan-horse-canva-pptx.webp"
featured_image_alt: "Ryuk Ransomware"
---

It’s Sunday morning, and the office is full. The accountant can’t open the payroll file. The warehouse system is down. Then someone notices the same small text file sitting in every folder: RyukReadMe.txt.

Nobody did anything wrong that morning. The attackers may have been inside the network for days or even weeks, quietly choosing their moment.

## What is Ryuk ransomware?

**Ryuk ransomware is malicious software that locks the files on Windows computers and servers, then demands a large Bitcoin payment to unlock them.** 

![Ryuk Ransomware message looks like](ryuk-ransomware.webp)

Criminals use it against organisations rather than random home users, and they usually try to destroy the backups first.

This guide explains in plain language how Ryuk works, how to recognise it, what Ryuk ransomware removal really involves, and what you can realistically do if your files are already locked.

### Ryuk at a glance

| **Question** | **Short answer** |
| **When did it appear?** | August 2018 |
| **Who does it target?** | Organisations that use Windows, such as hospitals, companies and schools |
| **How does it get in?** | Mostly phishing emails, or exposed remote desktop (RDP) |
| **What do locked files look like?** | They often end in .RYK or .ryk |
| **Is there a free decryptor?** | We found no public one |
| **Is it still around?** | It has largely disappeared, but its methods live on |

## What does the name Ryuk mean?

Ryuk is the name of a character in the Japanese manga and anime Death Note. He is a shinigami, or god of death, who drops a deadly notebook into the human world because he is bored. The criminals borrowed the name for their malware.

If you searched for “Ryuk” and expected the anime, you’re in the wrong place. If you searched because the word is on your screen in a ransom note, keep reading.

## What type of ransomware is Ryuk?

Ryuk is crypto [ransomware](https://datarecovery-sa.com/en/ransomware/), which means it encrypts your files instead of simply locking the screen. It was built from an older family called Hermes, which appeared in 2017.

People often say “Ryuk virus”, and that’s fine in everyday conversation. Technically, most versions didn’t spread like a virus, because people moved them through the network by hand.

**Read More**: [Ransomware Type](https://datarecovery-sa.com/blog/en/ransomware-types/)

## Who made Ryuk?

Most researchers link Ryuk to Wizard Spider, a Russian-speaking criminal group that also ran the TrickBot malware. Early reports pointed to North Korea because of the Hermes code, but that theory lost support.

The legal story is still being written. Karen Vardanyan, an Armenian national, was arrested in Kyiv in April 2025 and extradited to the United States. 

He pleaded guilty in July 2026, and in September 2026 he was [sentenced to 24 months in prison](https://bleepingcomputer.com/news/security/ryuk-ransomware-member-sentenced-to-24-months-in-prison). He was also ordered to pay more than $1.2 million to victims.

## What happened in the biggest Ryuk attacks?

Ryuk became famous for “big game hunting”: picking large organisations that couldn’t afford to stop working. 

By 2021, experts estimated that the group had collected more than $150 million.

- **Tribune Publishing**, 2018: newspaper printing was disrupted in several US cities.
- **Lake City, Florida**, 2019: the city paid a ransom of $460,000.
- **Universal Health Services**, 2020: the hospital group needed about three weeks to restore its systems and lost an estimated $67 million.

Behind these numbers were nurses writing on paper, and patients waiting for treatment that had been delayed.

## Was Saudi Arabia affected by Ryuk?

We found no publicly confirmed Ryuk victim in the Kingdom. The risk was taken seriously, though. In December 2020, the Saudi Food and Drug Authority published a [safety notice about possible vulnerability to Ryuk](https://www.sfda.gov.sa/en/node/14486).

That doesn’t make Saudi companies safe. Newer groups use the same playbook, and a clinic in Jeddah or a contractor in Dammam depends on its files as much as a hospital in Oregon.

Read More: [Ransomware Attack in Riyadh](https://datarecovery-sa.com/blog/en/ransomware-in-riyadh/)

How does Ryuk ransomware work?

Ryuk works by letting other malware open the door, giving attackers time to explore, and then locking everything at once. Think of a burglar who doesn’t break a window. He copies a key, visits for a few weeks, finds the safe and the alarm, and only then empties the building.

## How a Ryuk attack happens, step by step

An email arrives. It looks like an invoice or a delivery notice, with a Word attachment or a link.

**Someone opens it**. A hidden script uses PowerShell, a built-in Windows tool, to download malware such as Emotet, TrickBot or BazarLoader.

**The attackers look around**. They steal administrator passwords and map the servers, shared drives and backups.

**They move from machine to machine**. Tools that IT teams use every day, such as PsExec and Group Policy, help them spread without attracting attention.

**They remove your safety net**. Ryuk shuts down around 180 services and 40 processes, and deletes backups and Windows shadow copies.

**They lock the files**. Each file gets its own AES-256 key, and that key is then locked with an RSA key that only the attackers can open.

**They leave the note.** RyukReadMe appears in the folders with an email address to contact.

### How does Ryuk spread?

In its early years, attackers spread Ryuk by hand. That changed in January 2021, when a version with worm-like abilities was identified. 

It could copy itself across shared network folders without human help.

Ryuk can also use Wake-on-LAN, a feature that switches on computers remotely. A PC that was turned off for the night could be woken up and encrypted.

### How is Ryuk different from WannaCry and Qilin?

WannaCry spreads by itself through a hole in Windows file sharing, so it hits any unpatched computer it finds. Ryuk is aimed at chosen organisations, and people usually guide the attack.

Qilin also goes after organisations, but it adds a second threat: it steals data and warns that it will publish it. Ryuk’s main pressure was locked files and missing backups.

**Read More**: [WannaCry Ransomware](https://datarecovery-sa.com/blog/en/wannacry-ransomware/) | [Qilin Ransomware](https://datarecovery-sa.com/blog/en/qilin-ransomware/)

## Is Ryuk still active in 2026?

Mostly not. Bitdefender says Ryuk has largely disappeared from today’s ransomware scene. Many of its members later joined another operation called Conti.

Old malware can still return, because other criminals reuse the tools a group leaves behind. 

If you see the name Ryuk on your screen today, have the files examined. The family needs to be confirmed, not guessed from a name in a note.

## How to tell if you have Ryuk ransomware

The clearest signs are files that won’t open and a note called RyukReadMe. Look for these details:

- **File names that now end in .RYK or .ryk**. Some versions don’t change the name at all
- **A file called RyukReadMe.txt** or RyukReadMe.html in your folders
- **A short note with an email address**, the word Ryuk and the phrase “balance of shadow universe”
- **Backups and restore points** that have suddenly vanished
- **Antivirus or backup services** that stopped without explanation

**For IT teams**: look for a startup entry named “svchos”, which imitates the real Windows process svchost. 

Check for unknown files named lan.exe or rep.exe, attachments with double extensions such as Report.DOC.exe, and any trace of TrickBot or BazarLoader.

### What does the Ryuk ransom note say?

There are several versions. Screenshots published by security companies show a long, business-like letter, a shorter warning, and a page with little more than a name and an email address.

Some notes warn victims not to restart, rename files or delete the note, and claim that no public decryption tool exists. 

The aim is to make you feel that the attackers are your only option. Check your other options before you believe that.

## What to do in the first hour

Take a breath first. Rushed decisions are how recoverable files get lost.

**Disconnect from the network**. Unplug the cable and turn off Wi-Fi on every affected device.

**Don’t restart**. Ryuk has tried to encrypt files that Windows needs to start, so the computer may not come back on. If you can’t disconnect it and files are still being locked, call your IT lead or a specialist straight away.

**Protect your backups**. Unplug backup drives, and don’t connect a healthy backup to an infected network.

**Take photos**. Capture the note, the file names and the time with your phone.

**Keep the locked files and the note**. Don’t delete, rename or format anything.

**Avoid random “Ryuk decryptor” downloads**. Some are scams, and new files can overwrite data that might have been recovered.

**Tell the right people**. Inform management and IT from a clean phone or computer, because the attackers may be able to read your email.

### Can 01 Data Recovery decrypt Ryuk files?

We can promise you decryption. We will identify the ransomware and check your backups, deleted data and partly locked files, then tell you what is realistic before you decide.

- [+966 53 101 0903](https://wa.me/966531010903)
- [start a case assessment online](https://datarecovery-sa.com/en/ransomware/assessment/)

### Should you pay the ransom?

We advise against it. Payment funds the next attack, and it doesn’t guarantee your files.

Ryuk gave a clear example of this. In December 2019, Emsisoft found that the attackers’ own decryptor cut one byte from the end of some large files.

For virtual disks and some databases, that missing byte could stop the file from opening. Some victims paid and still ended up with damaged data.

## Ryuk ransomware removal: how to clean your systems

Ryuk ransomware removal means cleaning out the ransomware, the malware that brought it in, and the access the attackers created. It does not unlock your files. Removal and recovery are two separate jobs.

Save a copy of the locked files and the ransom note before you clean anything. Then work in this order:

### 1. Isolate every affected computer

Disconnect each one from the network and Wi-Fi. One infected machine left online can start the problem again.

### 2. Find the malware that came first

Search for Emotet, TrickBot and BazarLoader, not only for Ryuk. If you miss the malware that opened the door, the attackers can use it again.

### 3. Scan and clean one machine at a time

Use an updated security product, and keep cleaned computers away from the ones still waiting.

### 4. Remove what starts automatically

Check startup entries, scheduled tasks, new user accounts and Group Policy changes.

### 5. Change every password

Start with administrator accounts, and do it from a clean device.

### 6. Rebuild important servers

After a network-wide attack, a fresh installation from clean media is safer than trusting a cleaned server.

### 7. Restore your data last

Bring files back only when the network is clean. Otherwise, the restored files could be locked again.

### Can antivirus remove Ryuk?

It can remove the Ryuk program from a computer. It can’t undo the encryption, and it may miss a stolen password that lets the attackers walk back in. 

In a company, treat antivirus as one step and not the whole job.

## Can you recover files locked by Ryuk?

Sometimes, but usually not by breaking the encryption. Be wary of anyone who promises to unlock every file. Recovery depends on what is left on your disks and in your backups.

**These are the routes worth checking:**

- **A clean backup**. A copy that was offline or out of the attackers’ reach is the best option.
- **Deleted or damaged backups**. They may be recoverable if the space hasn’t been overwritten.
- **Large files that were only partly locked**. Some data inside a big database or virtual disk may still be readable.
- **Other copies**. Look in email attachments, cloud storage and old laptops, or ask a client or supplier.

### Is there a free Ryuk ransomware decryptor?

We found no free public decryptor for Ryuk. The tool Emsisoft built was for victims who had already received a key and needed one that worked properly.

Keep a copy of your locked files anyway. Tools and keys for other ransomware families have appeared years after an attack, and you can check No More Ransom for new ones.

### Why large files may have a better chance

Ryuk was built for speed. When a file is larger than about 54 MB, it locks only some blocks of that file and leaves the rest untouched.

That matters for accounting databases, virtual machines and backup files. They won’t open normally, but part of the information inside may still be readable to a specialist. 

The result is often partial, and it has to be examined case by case.

### How to protect your business from Ryuk ransomware

Start with your backups and your email, because those are the two places where Ryuk does the most damage.

### 1. Keep one backup offline

Ryuk looks for connected backups and deletes them. Keep at least one copy unplugged or stored where a normal administrator account can’t erase it. Test it every month by opening a few files.

### 2. Teach people to spot phishing

Most Ryuk attacks began with one email. Show your team what a fake invoice looks like, and make it easy to report a mistake without fear. An early call can save the company.

### 3. Close open remote access

Don’t leave RDP (port 3389) open to the internet. Put it behind a VPN, and use multi-factor authentication for remote access and administrator accounts.

### 4. Install updates

Ryuk attackers also used ZeroLogon, a serious weakness in Windows servers. Regular updates to Windows, servers and security software close doors like this one.

### 5. Limit administrator accounts

Give people only the access they need. If one ordinary account is stolen, the attackers shouldn’t be able to reach the whole company.

### 6. Separate your network

Keep office computers, servers, backups and old machines in separate zones. A problem in one department then has a harder time reaching the next.

### 7. Treat small alerts as big ones

A TrickBot or Emotet alert may look minor. With Ryuk, it was often the last warning before the files were locked.

## How 01 Data Recovery helps you in Saudi Arabia

When a whole company stops working, you need someone to tell you honestly what can be saved. That’s where we start at [Zero2One (01), your Data recovery Saudi team in Riyadh](https://datarecovery-sa.com/en/). 

We serve clients in Riyadh, Jeddah and Dammam, with more than 25 years of experience behind every case.

**After a ransomware attack, our team can:**

1. **Identify the ransomware**, because a note that says Ryuk isn’t proof on its own.
2. **Examine your servers, NAS, RAID and disks** for data that was deleted or only partly locked.
3. **Check your backups**, including damaged ones and restore points that won’t open.
4. **Assess databases** and virtual machines behind your accounting, sales or inventory systems.

### **Run a limited test first**, so you can see what is usable before the full work begins.

1. **Tell you the limits**, including what can’t be recovered.

The inspection and diagnosis are free. You approve the scope, cost and expected time before any recovery begins, and we check the result with you before handover.

## A real recovery case

Every case is different, and no honest company can guarantee a result. Some cases do end well. In one documented case study, a [client in Saudi Arabia had 43,380 files locked by a different ransomware called .rox, including PDFs](https://datarecovery-sa.com/en/case-studies/rox-ransomware-43000-files/), accounting databases and backups. 

**Our team decrypted them, and the client didn’t pay the ransom.**

### Have your files been locked?

Disconnect the computer from the network, leave everything else as it is, and contact us from another device. Call or WhatsApp [+966 53 101 0903](https://wa.me/966531010903), or [start a case assessment online](https://datarecovery-sa.com/en/ransomware/assessment/).

You don’t need to know the name of the ransomware. Just tell us what you see, and please don’t send passwords or customer data in the form.

## FAQs about Ryuk ransomware

### Is it possible to decrypt ransomware?

Sometimes. It depends on the family and version. Some have known flaws or published keys, while others, including Ryuk, have no free public decryptor that we could find.

### How can I decrypt a file locked by Ryuk?

Don’t test tools on your only copy. Save the locked files and the ransom note, have the ransomware identified, and check your backups. A specialist can then tell you whether any data can be recovered.

### Is paying ransomware illegal?

The answer depends on the country and on who receives the money, because some criminal groups are under international sanctions. Speak to a legal adviser before making any payment.

### Does Ryuk ransomware removal bring my files back?

No. Removal cleans the malware from your systems, but the files stay locked. Recovering them is a separate job.

### How long does Ryuk stay hidden before it attacks?

Days or weeks can pass between the first infection and the encryption. The attackers use that time to steal passwords and find backups.

### Can Ryuk infect a home computer?

It’s possible on Windows, but home users were not the main target. If your personal files are locked, it’s more likely to be a different family.

### Can Ryuk infect a Mac?

**Ryuk was made for Windows**. A Mac shouldn’t be infected by it, but files that a Mac shares with a Windows server can still be locked on that server.
