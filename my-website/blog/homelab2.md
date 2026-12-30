---
slug: homelab-2
title: 'From Laptop to Rack Server: Moving My Homelab to a used Dell R410'
date: 2026-12-29
authors:
  - Nathan
tags:
  - networking
  - linux
  - homelab
---


## A new server!

In my previous blog post back in April, I wrote about my experiences turning an old laptop into a proper home server. Around that time, my Dad happened to attend an estate sale where he spotted an old server. Upon further inspection, it was a Dell R410. The owner claimed that everything worked on it so he bought it for me. 

Once he brought it home we plugged it in. We found that it had 64gb of ddr3 ram, two Intel Xeon E5620 processors, and 4 one terabyte hard drives. The server also had a PERC 6/i RAID controller! This was great news as I wanted to have some data redundancy. 

## Setting up RAID

RAID comes in different levels, denoted by a number, such as RAID 0, RAID 1, etc. The different levels determine the usable capacity of your drives, the fault tolerance, and read/write speeds. I wanted a balance between redundancy and usable capacity. After weighing the options, I went with RAID level 5. 
RAID 5 provides the following:

| Attribute              | RAID 5 Details                                        |
| :--------------------- | :---------------------------------------------------- |
| **Minimum Drives**     | 3                                                     |
| **Usable Capacity**    | N - 1                                                 |
| **Fault Tolerance**    | Any 1 drive                                           |
| **Read / Write Speed** | Fast reads; slower writes (due to parity calculation) |

Since I had 4 drives I was able to do this level. To find out how much usable capacity I would have, I took my total amount of drives (N), 4, then subtracted 1 to get 3. Multiplying by the capacity of each drive (1 Terabyte)  leaves me with 3 TB of usable drive space. This would be plenty for what I wanted to do with my server, and was a huge upgrade over the 256gb of my old laptop server. It would also provide a fault tolerance of 1 drive, meaning if a single hard drive fails I would be able to replace it without losing any data. On a 10+ year old server, this was a must.

To enable RAID 5, I started the server and pressed Ctrl+R during post. This brought me to the PERC 6/i RAID bios. From here I was able to create a new virtual disk with all 4 drives, and set it to RAID level 5. The bios utility told me the size of the virtual disk and I would have 2.727 terabytes. This was a little lower than my estimation of 3tb because the drives themselves only had 953gb of usable space as opposed to the advertised 1tb. 

![](/img/homelab2/vdiskraid.png) Figure 1: RAID Bios showing virtual disk configuration

# Ram upgrades and Proxmox installation

I remembered that I actually had some spare ddr3 laying around from an old PC. The RAM in the server at this point was 4 16gb sticks of ddr3, totaling 64gb. The extra ram I had was 2 16gb sticks ddr3, which would total 96gb. I opened up the server and installed the ram. Below is a picture of the inside of the server.




### Proxmox installation

The RAM was in, so it was time to install my hypervisor of choice, Proxmox. The process was the exact same as I had done before, flashing the ISO onto a usb drive with Rufus, plugging it in, going to the bios, and choosing the USB as the boot drive. I went through the install as normal setting the static IP, gateway ip, choosing the virtual disk as the install location, and finally hitting install. After a couple of minutes it hung. Checking the logs, it revealed that it exited with code 1 on the following command 'unsquashfs ... pve-base.squashfs'. 

My first thought when troubleshooting this was that maybe the ISO didn't get flashed onto the usb drive properly. I compared the .ISO from my computer, and the one on the flash drive with `cmp`, a Linux command that compares two files byte by byte. The command showed that they matched, so I tried the Proxmox installation again just to make sure it wasn't a freak accident. For some reason, it worked the second time. I didn't change anything so I am still unsure why it failed initially. 

# Surprise, its ESXi!?

Proxmox was now installed, so I removed the installation media and rebooted the server. But for some reason, it booted into an ESXi installer, a completely different hypervisor than the one I downloaded. I unplugged my USB and checked the boot devices again and saw that the usb with ESXi was still there. Opening up the server, I found a tiny USB stick hiding that had the ESXi installer on it and removed it. Turns out the previous owner forgot to remove it! Goes to show that used hardware can bring small leftovers from its previous life.

![](/img/homelab2/serverinternals2.png)
Figure 2: Inside of the Dell R410, with the Ram locations labelled as well as a USB with ESXi that I didnt notice at the time. 

After that funny little mishap I rebooted and finally got into proxmox. 

# Installing the first service

The first service I set up on the new server was Navidrome, a self-hosted music streaming server I've used before. I installed it in its own LXC container, as on my old server, but changed where the music is stored. On the old laptop server the music lived on the same disk as the Navidrome container, so no other guest could use it. This time I created a thin LVM logical volume, formatted it as ext4, mounted it at `/mnt/music` on the Proxmox host, and added it to Proxmox as a directory storage named `music`. Because the data lives on the host, any LXC container can reach it through a bind mount, so Navidrome and later services share one library instead of each keeping its own copy. This also allows for an easy way to view the disk usage for the music directory through Proxmox's web interface. With the old server still on the same network, I copied the whole collection to the new volume over SSH using `scp`. 

## Tailscale

There's no point in streaming music if I cant access it from outside my home network, so I installed Tailscale on the Proxmox host. Tailscale would allow me to reach my server from anywhere, without the risk of opening ports on my own router. I set up Tailscale as a subnet router, it advertises my home network to my tailnet so a phone or laptop on my tailnet can reach advertised LAN addresses such as Navidrome as if I was at home. I ran `tailscale up --advertise-routes=192.168.4.30,192.168.4.31` to begin advertising the routes, and accepted them on the Tailscale admin console. After a small hiccup with IP forwarding being disabled, I was able to load Navidrome with its LAN address from my phone on cellular data! 

## Whats next?

Getting proxmox running on the R410 had some small hiccups, but overall it was not too difficult. The hidden ESXi usb was more comical than an actual problem, and the failed proxmox install had me scratching my head for an hour, but sometimes things are as easy as simply trying one more time. Once proxmox was installed, the rest went pretty quickly. I installed navidrome, improved my method of storage by having one shared music volume and installed tailscale. 

I've been making good use of this new server, but I have been a bit behind on writing it all up. I have a lot of services now, including Obsidian Livesync, pihole, Nginx Proxy Manager, Authentik, Grafana + Prometheus stack, and Wazuh. I even have an isolated cyber lab where I can not only practice attacking a target machine, but also see how different attacks look from the defending perspective in a SIEM. Over the next weeks to months I plan to publish more posts detailing my experience setting all of this up and everything ive learned from the process. Stay tuned for that, and as always thanks for reading!
