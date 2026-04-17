# RackNerd How to Format VPS: 5 Ways to Reformat, Repartition, or Reinstall Your Server

So you've got a RackNerd VPS sitting there — maybe it's running some old project you abandoned six months ago, maybe you just upgraded the disk and need to start fresh, or maybe you somehow bricked the OS and the server just stares back at you blankly every time you SSH in.

Whatever the situation, "format the VPS" is one of those tasks that sounds scarier than it is. Once you know the right tool for the right job, it's actually pretty quick. This guide walks through the five most practical ways to reformat or reset your RackNerd VPS — from the dead-simple one-click reinstall to the hands-on `fdisk` approach for when you need fine-grained control.

---

## Before You Do Anything: Back Up First

Formatting means wiping data. I know that's obvious, but the number of people who find this out mid-process is genuinely alarming. Copy anything you care about to local storage, another server, or an object storage bucket before you run a single command. RackNerd support can sometimes help with recovery, but "can sometimes help" is not a backup plan.

---

## What Does "Format a VPS" Actually Mean?

There are a few different things people mean when they say this:

- **Reinstall the OS** — wipe everything and deploy a fresh operating system image (Ubuntu, Debian, AlmaLinux, etc.)
- **Reformat a specific partition** — format a disk or partition with a new filesystem (`ext4`, `xfs`, etc.) without necessarily wiping the whole server
- **Repartition the disk** — restructure how the disk space is divided (useful after a disk upgrade)

The method you use depends on what you're actually trying to do. Let's go through each one.

---

## Method 1: One-Click OS Reinstall via SolusVM (Easiest)

This is the nuclear option, and honestly, for most people, it's the right one. If you don't have data to preserve and just want a clean slate, use this.

**How to do it:**

1. Log in to the RackNerd SolusVM control panel at `nerdvm.racknerd.com`
2. Select your VPS
3. Click the **Reinstall** button
4. Pick your OS from the dropdown — options include Ubuntu, Debian, CentOS, Rocky Linux, AlmaLinux, and Fedora
5. Confirm with **YES**
6. Wait 5–10 minutes, then SSH in on port 22

That's it. The SolusVM reinstall wipes the disk and deploys a fresh OS image automatically. No SSH required, no command line, no risk of accidentally deleting the wrong partition.

The one thing it doesn't let you do is customize partition layouts. If you need that, keep reading.

**Best for:** Anyone who wants a fresh VPS with minimal effort.

---

## Method 2: Format a Secondary Disk or Data Partition (`mkfs`)

If you added a secondary disk or want to reformat a partition that isn't the active root partition, `mkfs` is your tool. This is the "make filesystem" command — it's how Linux formats a partition with a specific filesystem type.

**Step 1: List your disks and partitions**

bash
lsblk


or:

bash
sudo fdisk -l


This shows you all block devices. On RackNerd KVM VPS, the main disk is usually `/dev/vda`. If you've got a second disk, it'll show up as `/dev/vdb` or similar.

**Step 2: Unmount the partition you want to format**

Never format a mounted partition. Unmount it first:

bash
sudo umount /dev/vdb1


**Step 3: Format it**

For `ext4` (most common choice for Linux data disks):

bash
sudo mkfs.ext4 /dev/vdb1


For `xfs` (better for large files and high-performance workloads):

bash
sudo mkfs.xfs /dev/vdb1


**Step 4: Mount it and use it**

bash
sudo mkdir -p /mnt/data
sudo mount /dev/vdb1 /mnt/data


To make this persist across reboots, add an entry to `/etc/fstab`.

**Best for:** Reformatting a secondary disk, a fresh data partition, or any non-root volume.

---

## Method 3: Repartition the Disk After a Disk Upgrade (`fdisk`)

You upgraded your RackNerd VPS to a bigger disk plan. The VPS now has, say, 200 GB of allocated storage — but your partition table still reflects the old size. The space is there, it's just not assigned. Here's how to fix that.

This is documented on the RackNerd blog, so it's an officially recognized workflow for their platform.

**Step 1: Reboot from SolusVM first**

Log in to SolusVM and click **Reboot** (not from the OS level). This is necessary so the VM recognizes the upgraded disk space.

**Step 2: Disable swap**

bash
swapoff -a


**Step 3: Check your partition layout**

bash
cat /etc/fstab


On most RackNerd KVM VPS setups: root `/` is on `/dev/vda1` and swap is on `/dev/vda2`.

**Step 4: Enter fdisk and delete the old partitions**

bash
fdisk /dev/vda


Inside fdisk, press `d` to delete partition 2 (swap), then `d` again to delete partition 1 (root). This does not destroy data yet — you're just modifying the partition table.

**Step 5: Recreate the partitions with new sizes**

Press `n` to create a new primary partition for root. Accept defaults for the start sector, and specify your new end size (e.g., `+197G` if you want 197 GB for root and 3 GB for swap).

Repeat for the swap partition. Press `t` and enter `82` to set it as Linux swap type.

**Step 6: Save and apply**

Press `w` to write the changes. Then run:

bash
partprobe
resize2fs /dev/vda1
mkswap /dev/vda2
swapon /dev/vda2


**Best for:** Users who upgraded their RackNerd VPS disk allocation and need to expand the root partition.

---

## Method 4: Mount a Custom ISO and Install Manually (Advanced)

For users who need a specific OS version, a minimal install, or a custom partition scheme that SolusVM's automatic reinstall doesn't support — RackNerd does allow custom ISO mounting via a support ticket.

The workflow looks like this:

1. Open a ticket with RackNerd support requesting a custom ISO mount
2. Once mounted, log in to SolusVM and change the Boot Order to: **(1) CDROM (2) Hard Disk**
3. Mount the ISO from the CDRom tab
4. Reboot from SolusVM
5. Immediately open the VNC console (the built-in HTML5 VNC works fine)
6. Follow the OS installer prompts — this is where you can create custom partitions, set up LVM, etc.
7. After install completes, change Boot Order back to **(1) Hard Disk (2) CDROM**

**Best for:** Power users who want full control over the installation, custom partition layouts, or specific OS versions not in the standard template list.

---

## Method 5: Use `parted` for GPT Disks or Disks Larger Than 2 TB

`fdisk` is a classic, but it has one limitation: it handles MBR partition tables, which max out at 2 TB. If you're on a large RackNerd dedicated server or a VPS with a very large disk allocation, `parted` is the better tool because it supports both MBR and GPT.

bash
sudo parted /dev/sda


Inside `parted`, you can use `mklabel gpt` to initialize a GPT partition table, `mkpart` to create partitions, and `print` to view the current layout. After creating partitions with `parted`, you still need to format them with `mkfs`.

**Best for:** Dedicated servers or very large disk volumes where GPT is needed.

---

## Quick Selection Guide

| Situation | Best Method |
|---|---|
| Want a completely fresh VPS, no data to keep | Method 1 (SolusVM Reinstall) |
| Reformatting a secondary data disk | Method 2 (mkfs) |
| Upgraded VPS disk, need to expand root partition | Method 3 (fdisk repartition) |
| Need custom OS or partition layout | Method 4 (Custom ISO) |
| Disk larger than 2 TB or need GPT | Method 5 (parted) |

---

## RackNerd VPS Plans: Full Comparison Table

If you're doing all this disk work and realize your current plan is too small (or you're shopping for a new VPS to set up fresh), here's the full current RackNerd New Year 2026 KVM VPS lineup:

| Plan | RAM | vCPU | SSD Storage | Monthly Transfer | Price | Get It |
|---|---|---|---|---|---|---|
| KVM VPS 1 GB | 1 GB | 1 Core | 24 GB | 2,000 GB | $11.29/yr |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=903&aff=16470) |
| KVM VPS 2 GB | 2 GB | 1 Core | 40 GB | 3,500 GB | $18.29/yr |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=904&aff=16470) |
| KVM VPS 3.5 GB ⭐ | 3.5 GB | 2 Cores | 65 GB | 7,000 GB | $32.49/yr |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=905&aff=16470) |
| KVM VPS 4 GB | 4 GB | 3 Cores | 105 GB | 9,000 GB | $43.88/yr |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=906&aff=16470) |
| KVM VPS 6 GB | 6 GB | 4 Cores | 140 GB | 12,000 GB | $59.99/yr |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=907&aff=16470) |

All plans include: full root access, 1 dedicated IPv4, KVM/SolusVM control panel, 1 Gbps network port, DDoS protection, and instant deployment across 20+ global datacenter locations.

**Current promo codes:**
- `INTENSEINVESTOR` — 30% off for life on KVM VPS (monthly and yearly billing)
- `DRWOOKIEE` — 30% recurring discount on VPS plans
- `15OFFDEDI` — 15% off for life on dedicated servers

---

## A Few Things Worth Knowing About RackNerd's Setup

The SolusVM control panel (`nerdvm.racknerd.com`) is where you manage basically everything that happens below the OS level — reboots, reinstalls, VNC console access, root password resets. Your login credentials for it were in your welcome email. If you lost it, you can find a copy at `my.racknerd.com/clientarea.php` under past emails.

On RackNerd KVM VPS, the primary disk device is `/dev/vda` (not `/dev/sda` as you might expect on a physical machine). This matters when you're running `fdisk` or `parted` — make sure you're targeting the right device before you start deleting partitions.

If you're not confident with partition commands, just use Method 1. The one-click reinstall gets you to a clean state in under 10 minutes, and you can always fine-tune partitions later if you need to.

👉 [See all current RackNerd VPS deals and grab a plan](https://my.racknerd.com/aff.php?aff=16470)
