---
title: "WannaCry Ransomware: How to Recover Your Data in Saudi Arabia"
meta_title: "WannaCry Ransomware: How It Works & How to Recover Files"
description: "What is WannaCry ransomware, who made it and how does it spread? Learn how to block it and what your file recovery options are in Saudi Arabia."
focus_keyword: "wannacry ransomware"
slug: "wannacry-ransomware"
date: "2026-12-23T00:17:00+02:00"
draft: false
archived: false
categories:
  - "ransomware"
featured_image: "wannacry-ransomware.webp"
featured_image_alt: "WannaCry Ransomware"
---

In May 2017, that happened to people in about 150 countries at almost the same moment. Most of them hadn’t clicked on anything.

WannaCry ransomware is malicious software that locks the files on Windows computers and demands Bitcoin to unlock them. 

Unlike most ransomware, it spreads by itself from one unpatched computer to the next. A Windows update that closes the door it uses has been available since March 2017.

At [01 data recovery in saudi](https://datarecovery-sa.com/en/) will explains in plain language how the WannaCry virus works, who made it, how to block it, and what you can realistically do if your files are already locked.

## WannaCry at a glance

| **Question** | **Short answer** |
| **When did the attack start?** | 12 May 2017 |
| **What does it infect?** | Windows computers missing the MS17-010 update |
| **How many were hit?** | More than 200,000 computers in about 150 countries |
| **How much did it demand?** | About $300 in Bitcoin, rising to $600 |
| **Who was blamed?** | North Korea, by the US and UK governments. North Korea denies it |
| **Who stopped it?** | Security researcher Marcus Hutchins |
| **Is it still around?** | Yes, mostly as broken copies on old, unpatched systems |

**Figures**: [Wikipedia](https://en.wikipedia.org/wiki/WannaCry_ransomware_attack), [Cloudflare](https://www.cloudflare.com/learning/security/ransomware/wannacry-ransomware/), [Dark Reading](https://www.darkreading.com/endpoint/wannacry-detections-at-an-all-time-high/d/d-id/1335848).

## What Is WannaCry?

![What Is WannaCry](what-is-wannacry.webp)

**WannaCry is two threats in one: ransomware that locks your files**, and a worm that carries it from computer to computer. You may also see it called WCry, WanaCrypt0r or Wana Decrypt0r. They all refer to the same malware.

People often say “WannaCry virus”, and that’s fine in everyday conversation. Technically it’s a worm, because a virus usually needs you to open something. The WannaCry malware doesn’t need your help.

**Read More**: [Qilin Ransomware](https://datarecovery-sa.com/blog/en/qilin-ransomware/) | [LockBit Ransomware](https://datarecovery-sa.com/blog/en/lockbit-ransomware/)

## What Happened in the WannaCry Attack?

The WannaCry [Ransomware Attack in Saudi Arabia](https://datarecovery-sa.com/blog/en/ransomware-attack-in-saudi-arabia/) began on the morning of Friday, 12 May 2017. By the next day, more than 230,000 computers had been reported infected.

The UK’s health service became the human face of the story. At least 81 of England’s 236 NHS trusts were affected, and about 19,000 appointments were cancelled. Behind each one was a patient who had been waiting to see a doctor.

Estimates of the global damage range from hundreds of millions of dollars to $4 billion. The attackers earned very little by comparison. By mid-June 2017 they had collected 327 payments worth about $130,000.

### Was Saudi Arabia Affected by WannaCry?

Only lightly, according to officials at the time. The National Cyber Security Center told [Saudi Gazette](https://saudigazette.com.sa/article/178556) that some individual computers in the Kingdom were partly infected, while government e-services kept running. STC also denied being hit.

That was good news in 2017, but it isn’t a guarantee today. An old Windows PC in a clinic, warehouse or small office in Riyadh carries the same weakness as one in London.

### Who Made WannaCry?

**The US and UK governments blame North Korea**, which denies any involvement. Many researchers link the attack to a hacking team known as the Lazarus Group.

In September 2018, the US Department of Justice charged Park Jin Hyok, a North Korean programmer, over a series of attacks that included WannaCry. 

Two more men were charged in 2021. Nobody has been convicted, and some researchers still dispute who the creator of WannaCry really was.

### Who Stopped WannaCry?

**A British researcher called Marcus Hutchins stopped the first wave**, partly by luck. He noticed that the WannaCry code tried to contact a strange web address that nobody owned, so he registered it for $10.69.

That address turned out to be a “kill switch”. Whenever the malware could reach it, it shut itself down. This halted the spread within hours, but it didn’t unlock files that were already encrypted.

## How Does WannaCry Work?

WannaCry works by entering through a hole in Windows file sharing, locking your files, and then looking for the next computer. 

Think of a burglar who finds one unlocked door in a building, changes the locks inside, and then tries every other door on the street.

**Read More**: [REvil Ransomware](https://datarecovery-sa.com/blog/en/revil-ransomware/)

### How WannaCry Ransomware Works, Step by Step

1. **It finds an open door**. WannaCry looks for Windows computers that answer on port 445, which is used for sharing files and printers.
2. **It breaks in**. It uses an exploit called EternalBlue, reportedly developed by the US National Security Agency and leaked online in April 2017.
3. **It checks the kill switch**. If the original version can reach its special web address, it stops. If it can’t, it carries on.
4. **It locks your files**. Each file is encrypted with its own key, and those keys are then locked with a second one that only the attackers can open.
5. **It removes the easy way back**. It deletes Windows shadow copies, the hidden snapshots that Windows uses to restore older versions of files.
6. **It asks for money**. A window appears with a timer, demanding about $300 in Bitcoin within three days or $600 within seven.

It keeps scanning for new victims while all this is happening.

### How Does WannaCry Spread?

**WannaCry spreads through a weakness in SMBv1**, an old version of the Windows file-sharing system. It scans the local network and random addresses on the internet, so one infected laptop can put a whole office at risk.

This is what makes the link between SMB and WannaCry so important. Bitdefender noted that WannaCry did not rely on infected emails or links, as most ransomware does. Being careful about what you click is still wise, but it won’t stop this threat without the Windows update.

### How WannaCry Locks Your Computer

WannaCry locks your files rather than the whole machine. Windows still starts, and you can still move the mouse. Your documents, photos, videos, databases, email archives and backup files simply stop opening.

It also changes your wallpaper and keeps its red payment window on the screen, which is why it feels as if the entire computer has been taken over.

### Can WannaCry Attack Android Phones?

**No. WannaCry targets Windows**, so it can’t infect an Android phone or an iPhone. The confusion comes from copycats such as WannaLocker, a separate Android ransomware that imitated WannaCry’s screen and targeted users in China in 2017.

You can avoid most threats of that kind by installing apps only from Google Play.

### Is WannaCry Still a Threat in 2026?

**Yes, but mostly for computers that were never updated**. Security companies kept detecting WannaCry for years after 2017. 

In 2019, Sophos found more than 12,000 variants, and nearly all were broken and unable to encrypt anything.

The door itself is still being tested. In January 2026, Sophos reported over 1.5 million devices with file-sharing ports exposed to the internet. It was investigating WantToCry, a different ransomware with a similar name.

## How to Tell If You Have WannaCry

The clearest signs are files that won’t open and a payment window titled “**Wana Decrypt0r**”. Look for these details:

- File names that now end in **.WNCRY** or **.WCRY**, such as photo.jpg.WNCRY
- A text file called **@Please_Read_Me@.txt** in your folders
- A program called **@WanaDecryptor@.exe** that you didn’t install
- A desktop wallpaper you didn’t choose, telling you that your files are encrypted
- For IT teams: files named **mssecsvc.exe** or tasksche.exe in the **C:\Windows folder**

Different signs may mean a different ransomware family. That matters, because the recovery options change from one family to another.

### Can 01 Data Recovery decrypt WannaCry files?

We can promise you decryption, altough WannaCry’s encryption has no known flaw. We will check for deleted originals, usable backups and other copies, then tell you what is realistic before you decide.

**take a look at that**: [Recovering 43,000+ Files Encrypted by the .rox Ransomware](https://datarecovery-sa.com/en/case-studies/rox-ransomware-43000-files/)

### How to Tell If a File Contains WannaCry

Never open a suspicious file to test it. Right-click it and scan it with an updated antivirus instead. 

IT teams can also compare the file’s hash, which is its digital fingerprint, with published lists of known WannaCry samples.

A locked photo or document is usually a victim of WannaCry, not a carrier. The danger is in the program files, such as a WannaCry EXE. 

Don’t upload private documents to public scanning websites, because other people may be able to see them.

### Can You Edit WannaCry or Download Its Source Code?

Please don’t try. Some people search for the WannaCry source code out of curiosity, or hope that editing the program will unlock their files. 

It won’t, because the key you need isn’t stored in readable form inside it.

Files shared online as “WannaCry source code” may also be live malware. If you’re studying cybersecurity, read the published technical analyses listed under Sources.

## What to Do If WannaCry Has Locked Your Files

Take a breath first. The timer is designed to make you panic, and rushed decisions are how recoverable files get lost.

1. **Disconnect from the network**. Unplug the cable and turn off Wi-Fi, so it can’t reach other computers.
2. **Don’t restart or shut down yet**. On some older Windows versions, the key may still be in the computer’s memory, and a restart erases it. If files are still being locked in front of you, or this is a work device, call a specialist or your IT lead straight away.
3. **Unplug USB drives and backups**. Don’t connect a healthy backup to the infected computer.
4. **Take photos**. Use your phone to capture the ransom screen, the file names and the time.
5. **Keep the locked files**. Don’t delete them, rename them or format the disk.
6. **Don’t install random “decryptor” tools**. Some are scams, and new files can overwrite data that might have been recovered.
7. **Check the other computers**. In an office, disconnect every device that shows the same signs.

### Should You Pay the Ransom?

**We at 01 data reovery advise against it**. Researchers found that the attackers had no reliable way to match a payment to a victim. 

Whether anyone got files back after paying is disputed, and the money funds the next attack.

### How to Report the Attack in Saudi Arabia

Individuals can report cybercrime through the Kollona Amn app, Absher or the police, according to [Saudi CERT](https://cert.gov.sa/en/awareness/how-to-report-security-incidents-and-vulnerabilities).

For incidents that involve a national entity, the National Cybersecurity Authority lists 936 and is@nca.gov.sa.

## How to Protect Your Computer from WannaCry Ransomware

Update Windows. That single step closes the hole WannaCry uses. The rest of this list protects you from the ransomware that came after it.

### 1. Install Windows Updates

Microsoft fixed the weakness in March 2017 with an update called MS17-010. A supported version of Windows with automatic updates turned on should already be protected.

To check, open Settings, search for Windows Update, and install everything that’s waiting. If you still use Windows XP, Vista or 7, plan to replace it.

### 2. Turn Off SMBv1

Most homes and offices no longer need this old file-sharing feature. To turn it off:

1. Open the Start menu and search for Turn Windows features on or off.
2. Find SMB 1.0/CIFS File Sharing Support.
3. Clear the box, select OK, and restart.

Some older printers and storage devices still depend on SMBv1, so ask your IT team before changing it at work.

### 3. Block the WannaCry Port

WannaCry travels through TCP port 445. US authorities advise blocking it at the edge of your network, along with TCP port 139 and UDP ports 137 and 138. 

This keeps strangers on the internet away from your file sharing.

Be careful about blocking port 445 inside an office, because shared folders and printers may stop working.

### 4. Keep Your Antivirus On

A good, updated antivirus can stop WannaCry before it runs. Bitdefender said its products blocked WannaCry from the start, and the UK’s cyber agency says the built-in Microsoft Defender is suitable for home users. 

Antivirus works alongside Windows updates and doesn’t replace them.

### 5. Keep One Backup Offline

A backup is the difference between a bad day and a disaster. Copy your important files to an external drive, then unplug it. A drive that stays connected can be locked along with everything else.

**Test it too.** Open a few files from your backup every month to make sure they work.

### 6. Separate Old Devices at Work

Some medical, factory and point-of-sale machines can’t be updated. Keep them on a separate network, away from office computers and the internet.

### What Did We Learn from WannaCry?

The fix existed two months before the attack. WannaCry showed that small jobs we keep postponing, such as an update or a backup, can decide whether we lose everything.

## Can You Recover Files Locked by WannaCry?

Sometimes, but usually not by breaking the encryption. Researchers found no flaw in it, so be wary of anyone who promises to unlock every file. 

Recovery depends on what is left on your computer and in your backups.

| **Recovery route** | **When it can work** |
| A clean backup | You have a copy that wasn’t connected during the attack. This is the best option |
| A free tool (WanaKiwi) | Older Windows, and the computer hasn’t been restarted since the infection |
| Recovering deleted originals | The files were stored outside Desktop, My Documents and removable drives, and haven’t been overwritten |
| Other copies | Email attachments, cloud storage, old phones, or a colleague’s computer |

### **Is There a Free Tool to Restore WannaCry Files?**

Yes, but it only works in rare cases. [WanaKiwi](https://github.com/gentilkiwi/wanakiwi) searches the computer’s memory for the key that WannaCry used. It was reported to work on Windows XP, Windows 7 and Server 2008 R2, but only if the computer hasn’t been restarted and the key hasn’t been overwritten.

For other ransomware families, check [No More Ransom](https://www.nomoreransom.org), a free library of decryption tools.

### Why Some Deleted Files Can Come Back

WannaCry makes a locked copy of each file and then removes the original. How it removes the original makes all the difference.

Threat analysts found that originals on the Desktop, in My Documents and on removable drives were overwritten with random data, so recovery software can’t bring them back.

Files stored in other places were often just deleted, and some of those may be recoverable. The more you use the computer, the smaller that chance becomes.

## How 01 Data Recovery Helps You in Saudi Arabia

When your files disappear behind a ransom screen, you need someone to tell you honestly what can be saved. That’s where we start at [Zero 2 One (01) Data Recovery](https://datarecovery-sa.com/en/) in Riyadh

. We bring more than 25 years of experience to every case.

After a [ransomware attack](https://datarecovery-sa.com/en/ransomware/), our team can:

1. **Identify the ransomware**, because WannaCry and a newer family need different approaches.
2. **Examine your disks**, servers and NAS for original files that were deleted but not overwritten.
3. **Check your backups**, including damaged ones or restore points that won’t open.
4. **Assess databases behind your accounting**, sales or inventory system.
5. **Tell you the limits before work starts**, including what can’t be recovered.

The inspection and diagnosis are free. You approve the scope, cost and expected time before any recovery begins, and your data stays confidential.

Every case is different, and no honest company can guarantee a result. Some cases do end well. In [one documented case](https://datarecovery-sa.com/en/case-studies/rox-ransomware-43000-files/), a client in Saudi Arabia had 43,380 files locked by a different ransomware called .rox. Our team decrypted them, and no ransom was paid.

### Have your files been locked?

Leave the computer as it is, disconnect it from the network, and contact us from another device. Call or WhatsApp [+966 53 101 0903](https://wa.me/966531010903), or [describe your case online](https://datarecovery-sa.com/en/contact.html). You don’t need to know the name of the virus. Just tell us what you see.

## FAQs About WannaCry

### What is WannaCry in simple words?

WannaCry is a malicious program that locks the files on Windows computers and asks for Bitcoin to unlock them. It spreads by itself between computers that haven’t been updated.

### Who was affected by the WannaCry attack?

Hospitals, companies, universities and home users in about 150 countries were affected. Well-known victims include the UK’s NHS, FedEx and Honda.

### How did Marcus Hutchins stop WannaCry?

He registered a web address hidden in the malware’s code. Once the address was active, WannaCry shut itself down on new computers instead of locking their files.

### How can I stop WannaCry from spreading?

Disconnect infected computers from the network, install the MS17-010 update on every Windows device, turn off SMBv1, and block port 445 at your internet connection.

### Does turning off my computer stop WannaCry?

It stops the malware while the computer is off, but it won’t unlock your files. It may also erase a key held in memory. Disconnecting from the network is the better first step.

### Does removing WannaCry bring my files back?

No. An antivirus can remove the malware, but the files stay locked. Recovering them is a separate job.

### Does ransomware actually give your files back if you pay?

There’s no guarantee. With WannaCry, reports of victims recovering files after payment are disputed.

### Can WannaCry infect Windows 10 or Windows 11?

A fully updated Windows 10 or Windows 11 computer is protected from the weakness WannaCry uses. The risk is with older or unpatched systems.
