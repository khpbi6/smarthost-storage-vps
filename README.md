# SmartHost Storage VPS: What Does the $6.95 1TB Plan Actually Give You, How Is It Different From the $2.95 Block Storage Plan, and What Happens at Renewal? (All Five VPS Plans in One Table)

**$6.95 a month buys 1TB of SAS RAID-6 disk space, 5TB of monthly transfer on a 1Gbps port, 1GB of guaranteed RAM and a SolusVM panel.** That's the KVM Linux Storage VPS, and it's the only plan in SmartHost's five-plan VPS lineup with a disk measured in terabytes.

Two things trip people up before they order. The disk is spinning SAS in a RAID-6 array, not NVMe. And the $2.95 plan with "Block Storage" in its name is not a cheaper route to the same terabyte. Both points matter more than the headline price, so they get their own sections below, along with renewal, refunds and the one spec that will shape how you actually use the box.

> **The short version**
> - Want a terabyte on a single invoice for backups, media or file dumps? Take the **KVM Linux Storage VPS, $6.95/mo**, with 5TB of transfer.
> - Want a small NVMe system disk and might attach block storage later? Take the **KVM NVMe SSD Linux VPS - Block Storage, $2.95/mo**. The SAS storage is an optional paid add-on, and transfer stays at 1TB.
> - Just want a small fast disk? The $2.95 and $3.95 Linux plans are the ones to look at.
>
> 👉 [Check the 1TB Storage VPS plan and its current price](https://www.smarthost.net/aff.php?aff=402)

## All five SmartHost VPS plans side by side

| Plan | Storage | RAM | Transfer / port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| KVM NVMe SSD Linux VPS | 10GB NVMe | 1GB | 1000GB / 1Gbps | $2.95/mo | [Order](https://www.smarthost.net/aff.php?aff=402) |
| Ryzen KVM NVMe SSD Linux VPS | 10GB NVMe | 1GB | 1000GB / 1Gbps | $3.95/mo | [Order](https://www.smarthost.net/aff.php?aff=402) |
| KVM NVMe SSD Windows VPS | 20GB NVMe | 1GB | 1000GB / 1Gbps | $7.95/mo | [Order](https://www.smarthost.net/aff.php?aff=402) |
| **KVM Linux Storage VPS** | **1TB SAS RAID-6** | 1GB | **5000GB / 1Gbps** | **$6.95/mo** | [Order](https://www.smarthost.net/aff.php?aff=402) |
| KVM NVMe SSD Linux VPS - Block Storage | 10GB NVMe + optional RAID-6 SAS | 1GB | 1000GB / 1Gbps | $2.95/mo | [Order](https://www.smarthost.net/aff.php?aff=402) |

These are the monthly list prices shown on SmartHost's VPS page. Every plan includes SolusVM, and every plan lets you add CPU threads, RAM, disk and bandwidth when you place the order.

## What the $6.95 SmartHost Storage VPS actually gives you

### The disk is SAS RAID-6, not NVMe

The plan page says 1TB SAS RAID-6. That's enterprise spinning disk in a parity array, and RAID-6 tolerates two drive failures, which is exactly the property you want under a backup target. It's also why the price lands where it does. A terabyte of flash for seven dollars a month doesn't exist on this lineup, and neither does 100GB: the largest NVMe disk SmartHost sells on a VPS is 20GB, on the $7.95 Windows plan.

Sequential reads and writes are what this kind of array handles well, and backup sets, media files and file mirrors are mostly sequential. Random small-block I/O is where it loses to flash. Keep databases off it.

### 5TB of transfer is the number that will constrain you, not the 1Gbps port

Spread evenly across a month, 5TB works out to roughly **15 Mbit/s sustained**. The gigabit port is burst headroom for restores and big syncs, not a promise of continuous gigabit.

The comparison inside the lineup is the useful one. The $2.95, $3.95 and $7.95 plans each come with 1TB of transfer. This one comes with five times that, which matters if the box will serve files out rather than just receive them.

### 1GB of RAM is the real limit

Guaranteed RAM is 1GB on every plan here, and it's the spec most likely to irritate you a month in. A restic or rsync target, an rclone mount, a plain Samba share, a small static file node: all fine on 1GB. A database, a container stack running several services, or a full Nextcloud install with a pile of apps: not fine.

RAM is one of the resources you can increase at order time, so treat 1GB as a budget line rather than a wall.

### Panel and support

Everything runs on SolusVM, so rebuilds, reboots and console access behave the same across all five plans. Support is reactive by default: the base contract covers basic system management on request and explicitly excludes development work and full system management. Fully managed service is sold as a paid upgrade on top of the plan price. If you want someone else to administer the server, add that to the $6.95 before you compare it with anything else.

## The $2.95 "Block Storage" plan: read the word "Optional"

The official spec line is "10GB NVME SSD Disk Space + Optional RAID-6 SAS HDD." Optional is the word that decides whether this plan fits.

At **$2.95** you get a 10GB NVMe system disk, 1GB RAM, 1TB of transfer and the 1Gbps port. The RAID-6 SAS block storage is an add-on you buy at order, priced separately. Two consequences follow. The $2.95 does not include a terabyte. And the transfer allowance on this plan stays at 1TB even after you attach storage, so a block-storage build with a terabyte hanging off it still has a fifth of the monthly transfer the $6.95 plan includes.

The design does have a legitimate use: keep the OS on fast NVMe, attach bulk capacity only when you need it, and grow the two independently. If that's how you want to run it, this plan is the more flexible of the two.

One 2026 review site lists this plan at $3.95/month. SmartHost's own page says $2.95, and the same review lists the $3.95 Ryzen plan as its "first price," so a row appears to have shifted in their table. Go by the official page.

👉 [Compare the Block Storage and Storage VPS plans on the official page](https://www.smarthost.net/aff.php?aff=402)

## Price, renewal, and what year two looks like

$6.95 a month works out to roughly **$0.007 per GB of storage per month**, with 5TB of transfer bundled in. Nothing else in the lineup is close on cost per gigabyte, because nothing else is selling bulk space.

Renewal is the open question. SmartHost doesn't publish a renewal price on the VPS page, and the third-party trackers that catalog its plans record the same gap: renewal price not published, renewal jump not published. That means you can't calculate a three-year cost from the product page. Ask support for renewal terms in writing before you commit to a long term, and keep the answer.

Annual billing shows up in third-party write-ups as roughly 17% below monthly, which would put this plan near $69 a year. SmartHost's own page shows monthly pricing only, so treat that figure as unconfirmed until the cart displays it.

👉 [See the billing options on the order page before choosing a term](https://www.smarthost.net/aff.php?aff=402)

## Who this plan fits, and who should skip it

The 1TB SmartHost Storage VPS is a good fit for three jobs.

**An off-site backup destination.** A terabyte received over 5TB of monthly transfer covers a lot of nightly incrementals, and RAID-6 means one or two dead drives don't end the backup chain.

**A media library.** Files served over HTTP are mostly sequential reads, which suits the array. Transcoding is a CPU question this plan doesn't answer; direct play is the low-drama setup.

**A bulk file node or mirror.** Archives, exports, cold datasets, an rsync endpoint for a small team.

Skip it if any of these describe you: you need IOPS for a database, you need more than 1GB of RAM and don't want to pay for the upgrade, you want managed administration included, or you need terabyte-scale storage at NVMe speed. That last combination isn't sold here at any price.

## Three things to confirm before you pay

1. **The refund policy.** Third-party sources contradict each other: one lists a 30-day money-back guarantee, another says refunds aren't automatic and only apply where explicitly offered for a specific service. SmartHost's VPS page states neither. Get the answer from support in writing before you order, and don't assume a trial period exists.
2. **The data centre location.** You pick a location at order time. The list on the order page is the authoritative one; don't plan around a city you read about in a blog post, since the published location counts vary between sources.
3. **The abuse policy.** Third-party write-ups describe strict anti-spam enforcement and public responses to suspensions. Backup and media traffic won't raise anyone's eyebrows. Running mail or anything that resembles an open relay will.

One more thing worth knowing before you type a card number: there are unrelated hosting companies trading under the SmartHost name in Ireland and Greece, quoting in euros. The company behind this VPS lineup is a Nevada LLC selling in US dollars. If the page in front of you shows euro pricing, you're on a different site.

## FAQ

**Can I add storage after I order?**
Extra disk, RAM, CPU and bandwidth can be added when you place the order. Growing the disk on a live server is a support question rather than something the plan page promises, so ask before you build around it.

**Storage VPS or the $2.95 NVMe plan?**
Go by data volume. A few gigabytes of code and config: the $2.95 NVMe plan. Hundreds of gigabytes of files: the storage plan. In between, decide on whether you need fast random I/O, because that's the one thing the SAS array won't give you.

**Is the 1TB SSD?**
No. It's SAS RAID-6 spinning disk. The largest NVMe disk in the lineup is 20GB on the $7.95 Windows plan.

**Is there a cheaper terabyte from SmartHost?**
Not on the VPS page. $6.95 is the lowest price for 1TB here. Adding SAS block storage to the $2.95 plan costs extra and still leaves you with 1TB of monthly transfer.

## Which one to pick

Let the data set decide. Under 20GB and speed-sensitive, take the $2.95 or $3.95 NVMe plan. Over a few hundred gigabytes, take the **$6.95 Storage VPS** and get the 5TB of transfer with it. If you genuinely need both a fast system disk and expandable bulk storage bought separately, the $2.95 Block Storage plan is built for that, provided you've priced the SAS add-on and accepted the 1TB transfer cap.

Before checkout, get two things in writing: the renewal price and the refund terms. Neither is published, and both affect what you actually pay.

👉 [Start with the $6.95 SmartHost Storage VPS and pick your location](https://www.smarthost.net/aff.php?aff=402)
