# Pi-hole setup guide for a Raspberry Pi Zero

This guide is for Jacob. It walks through putting Pi-hole on a small Raspberry Pi Zero so phones, TVs, and other devices on the home network can ask the Pi before they load ads.

The steps use official Pi-hole and Raspberry Pi documents. Those documents are listed at the end. Router screens differ from brand to brand, so the router steps say what to look for rather than naming one exact menu.

## What Pi-hole does

Pi-hole is a DNS filter. DNS is the phone book of the internet: a device asks "where is this name?" and gets back a numeric address.

Normally that question goes to a DNS server on the internet. With Pi-hole, devices on your home network ask the Raspberry Pi instead. The Pi checks a list of known ad and tracker names. If the name is on the list, the Pi answers with a dead address such as `0.0.0.0`, and the ad does not load. If the name is not on the list, the Pi asks a real DNS server and passes the real answer back.

You do not install an app on each phone or TV. The blocking happens for devices that use the Pi as their DNS server. That is useful for smart TVs and streaming boxes, which often cannot run a normal ad blocker.

Pi-hole does not come with its own ad list. During setup it offers StevenBlack's Unified Hosts List. You can add or remove lists later. How much it blocks depends on those lists.

## Limits: YouTube, streaming apps, and some other ads

Pi-hole blocks a whole domain name, or it allows that name. It cannot tell an ad apart from a video when both come from the same servers.

YouTube often serves ads from the same domains as the video itself. If Pi-hole blocks those domains, the video breaks too. If it allows them, the ad can play. The same problem shows up in some other streaming apps and sites that mix ads and the show on the same servers.

Expect this in practice:

- Many website ads, app ads, and tracker requests can be blocked.
- YouTube ads often still play. A browser ad blocker can help on a computer. A YouTube Premium subscription is the reliable way to remove YouTube ads on signed-in devices. Pi-hole alone is not a reliable YouTube ad blocker.
- Some streaming services and TV apps will still show ads for the same reason.
- Cookie banners and "install our app" banners usually still appear. Those are part of the page, not a separate ad domain.
- A phone or TV that uses its own private DNS, or that is on mobile data instead of home Wi-Fi, will not use Pi-hole.

Pi-hole is still useful for the rest of the house. It is not a promise that every ad on every screen will disappear.

## Which board do you have?

All of these boards are tiny, about 65 mm by 30 mm. They have a microSD slot, a mini HDMI port, two micro USB ports, a camera connector, and a row of GPIO pins. The GPIO pins and the camera connector do not tell the models apart. Look at the printing on the board.

| Board | Wi-Fi | Processor | Memory | What this means for Pi-hole |
| --- | --- | --- | --- | --- |
| Raspberry Pi Zero | No | Single-core, 32-bit, 1 GHz | 512 MB | Needs a USB Ethernet adapter and a micro USB OTG adapter. Must use a 32-bit operating system. |
| Raspberry Pi Zero W or Zero WH | Yes, 2.4 GHz only | Single-core, 32-bit, 1 GHz | 512 MB | Can join home Wi-Fi. Must use a 32-bit operating system. The WH version just has the GPIO pins already soldered on. |
| Raspberry Pi Zero 2 W | Yes, 2.4 GHz only | Quad-core, 64-bit, 1 GHz | 512 MB | Can join home Wi-Fi. Can use the 64-bit operating system. Faster than the original Zero, but still only 512 MB of memory. |

The original Zero has no Wi-Fi. The Zero W and Zero 2 W do. None of the Zero boards have a built-in Ethernet jack. Their Wi-Fi is 2.4 GHz only, so use the 2.4 GHz home network name if your router also has a 5 GHz name.

If you are not sure which board you have, read the text printed on the green board before you flash the card. Choosing the wrong operating system is the easiest way to get a Pi that never boots.

## What you need

- The Raspberry Pi Zero, Zero W, or Zero 2 W.
- A micro USB power supply. Raspberry Pi recommends 5 V at 2.5 A for every Zero model, and sells a 12.5 W micro USB supply for that. Plug it into the port labeled **PWR IN**. The other micro USB port is for accessories, not power.
- A microSD card. Raspberry Pi recommends at least 8 GB for Raspberry Pi OS Lite. Pi-hole itself wants at least 2 GB free, and 4 GB is more comfortable. A 16 GB or 32 GB card is a simple choice. The original Zero can only boot if the boot area of the card is 256 GB or smaller, so do not use a huge card on that board.
- A way to plug the microSD card into your usual computer, such as a card reader.
- Your home network: the Wi-Fi name and password, or an Ethernet cable if you will use a USB Ethernet adapter.
- A computer on the same home network, used to prepare the card and later to open the Pi-hole admin page.
- For an original Pi Zero with no Wi-Fi: a micro USB OTG adapter and a USB Ethernet adapter, plus an Ethernet cable to the router. Plug USB devices in before you power the Pi on. Plugging them in later can make a Zero reboot.
- Optional: a case. The Pi does not need a monitor or keyboard if you set it up headless, which this guide does.

You also need permission to open the router admin page. If the router is controlled by your internet provider and will not let you change DNS, the guide explains the fallback options later.

## Which operating system to install

Install Raspberry Pi OS. Use the **Lite** edition. Lite has no desktop. That leaves more of the 512 MB of memory for Pi-hole, and Pi-hole is meant to be run without a screen attached.

Match the edition to the board:

1. Raspberry Pi Zero, Zero W, or Zero WH: **Raspberry Pi OS Lite (32-bit)**. These boards have a 32-bit processor. The current 64-bit Raspberry Pi OS will not run on them. In Raspberry Pi Imager, the device named **Raspberry Pi Zero** covers the original Zero, Zero W, and Zero WH, and Imager then offers 32-bit images.
2. Raspberry Pi Zero 2 W: **Raspberry Pi OS Lite (64-bit)** is the usual choice. Imager treats the Zero 2 W like a Raspberry Pi 3 for operating-system choices, so 64-bit images are offered. The 32-bit Lite image also runs on a Zero 2 W if you prefer one image that works on every Zero.

The Raspberry Pi Pi-hole tutorial suggests Lite 64-bit. That advice fits a Zero 2 W. It does not fit an original Zero or a Zero W.

### Can a Pi Zero run current Pi-hole?

Yes, with limits.

Pi-hole's official minimum is 512 MB of RAM and 2 GB of free disk space, with 4 GB of disk recommended. Every Zero model has exactly 512 MB, so the board meets the minimum and has no extra memory to spare. Pi-hole also publishes a build for the older 32-bit chip in the original Zero and Zero W, and a 64-bit build for the Zero 2 W. Current Raspberry Pi OS is on Pi-hole's supported list.

What you should expect:

- A Zero or Zero W has one slow core. Installing and updating will take longer than on a newer Pi.
- A Zero 2 W is much faster, but it still has only 512 MB of RAM.
- Keep the Pi doing this one job. Do not add a desktop, a browser, or extra servers.
- A home full of phones and TVs is the kind of light load Pi-hole is built for. If the dashboard feels sluggish, that is the small board, not a failed install.
- Raspberry Pi's own Pi-hole tutorial says any Raspberry Pi can be used, and it suggests a Raspberry Pi 3 Model A+ if you are choosing a board. A Zero can work. It is the tight option.

## Setup path

Do these steps in order. Write down the username, password, hostname, and later the Pi's IP address. You will need them again.

### 1. Flash the operating system

1. On your usual computer, install Raspberry Pi Imager from the Raspberry Pi software page.
2. Put the microSD card in the card reader. Imager will erase the card, so pick the card, not your computer's own disk.
3. Open Imager. Choose the device that matches your board: **Raspberry Pi Zero** or **Raspberry Pi Zero 2 W**.
4. Choose the Lite operating system from the section above.
5. Choose the microSD card.
6. When Imager offers to customize the install, do customize it. A headless Pi needs these settings before the first boot. Older tricks, such as dropping a Wi-Fi file on the card after writing it, no longer work on current Raspberry Pi OS.
7. Set a hostname. `pi-hole` is a clear choice. The Pi can then be reached as `pi-hole.local`.
8. Set a username and password. This is the login for the Pi itself. It is not the Pi-hole admin password.
9. If the board has Wi-Fi, enter the 2.4 GHz Wi-Fi name and password. If the board is an original Zero with an Ethernet adapter, you can skip Wi-Fi.
10. Turn on SSH. SSH lets you type commands on the Pi from your computer, with no keyboard on the Pi.
11. Write the card and wait until Imager finishes verifying it.
12. Eject the card, put it in the Pi with the label facing away from the board, connect the network adapter if you need one, and plug power into **PWR IN**.

The first boot can take a few minutes. The status light should come on.

### 2. Find the Pi on the network

Your computer must be on the same home network as the Pi.

1. Wait a few minutes after power-on.
2. Try the hostname. On many computers this works:

```bash
ping pi-hole.local
```

3. If that fails, open the router admin page and look at the list of connected devices. Look for the hostname you chose.
4. Note the IP address, such as `192.168.1.42`. You can also connect with that address if the `.local` name does not work.

### 3. Connect with SSH and update the Pi

On your computer, open a terminal. Windows, macOS, and Linux all include `ssh`. Replace the username and the address with yours:

```bash
ssh yourusername@pi-hole.local
```

If the name does not work, use the IP address instead:

```bash
ssh yourusername@192.168.1.42
```

The first time, SSH asks whether you trust the Pi. Type `yes`. Then enter the Pi password from Imager.

Update the operating system before installing Pi-hole:

```bash
sudo apt update
sudo apt full-upgrade
sudo reboot
```

The reboot disconnects SSH. Wait a minute, then connect again with the same `ssh` command.

### 4. Install Pi-hole

After you are connected again, run the official installer:

```bash
curl -sSL https://install.pi-hole.net | bash
```

The installer asks a series of questions. Reasonable choices for a first home setup:

1. If it warns that the address may change, continue. You will lock the address in the next step.
2. Choose the network connection the Pi is actually using. On a Zero W or Zero 2 W using Wi-Fi, that is usually `wlan0`. On an original Zero with a USB Ethernet adapter, that is usually `eth0`.
3. Choose one of the upstream DNS providers the installer offers. This is the public DNS server Pi-hole asks when a name is not blocked.
4. Accept StevenBlack's list when it is offered.
5. Leave the other default choices unless you already know you want something else.

When the installer finishes, it shows the Pi's IP address, the admin page address, and an admin password. Write those down. The password is shown at the end and is easy to lose.

If you want a password you chose yourself, run:

```bash
sudo pihole setpassword
```

Pi-hole has one admin login. There is no separate username. You only enter the password.

To open the admin page before the rest of the network uses Pi-hole, use the IP address, not the name `pi.hole`. For example:

```text
http://192.168.1.42/admin
```

Replace the example address with the address the installer printed.

### 5. Give the Pi a fixed address

Pi-hole needs an address that does not change. Other devices will be told to use that address. A DHCP reservation on the router is enough. That tells the router: always give this Pi the same address.

1. On the Pi, note the current address:

```bash
hostname -I
```

2. Note the hardware address of the connection in use. For Wi-Fi:

```bash
nmcli -f GENERAL.HWADDR device show wlan0
```

For a USB Ethernet adapter, try `eth0` instead of `wlan0`. If that name is wrong, run `nmcli device status` and use the name of the connected device.

3. In the router admin page, look for DHCP reservation, address reservation, or "always use this IP address". Save the Pi's hardware address together with the IP address you want it to keep. Using the address it already has is fine.
4. Reboot the Pi, or renew its connection, and confirm with `hostname -I` that the address is the one you reserved.

You can also set a static address on the Pi itself. A router reservation is enough, and it is easier to undo from the router if something goes wrong.

### 6. Point the router DNS at the Pi

This is the step that makes phones, TVs, and streaming devices use Pi-hole. Change the DNS setting that the router gives to devices on your home network. That is often labeled LAN DNS, DHCP DNS, or local DNS.

Do not put the Pi's address in the router's internet or WAN DNS box. The Pi is not the DNS server for the internet side of the router. Putting it there can take the whole house offline.

1. In the router, set the home-network DNS server to the Pi's reserved IP address.
2. If the router has a second DNS box, put the same Pi address in it, or leave the second box empty if the router allows that. Do not put a public DNS server such as `8.8.8.8` or `1.1.1.1` in the second box. Some devices will ask that second server, get the real ad address, and skip Pi-hole.
3. Save the router settings.
4. Restart the router, or disconnect and reconnect phones and TVs, so they pick up the new DNS setting.

If the router will not let you change DNS, you have two fallbacks, in this order:

1. Turn off the router's DHCP server and turn on DHCP in the Pi-hole admin page. Only one DHCP server should be on. This is easier to get wrong, so try the router DNS setting first.
2. On each device, set the DNS server by hand to the Pi's address. This works, but every new device has to be set up again.

After devices are using Pi-hole, `http://pi.hole/admin` should open the same admin page.

### 7. Test blocking

1. Open the Pi-hole admin page and log in with the admin password.
2. On the Pi, check that a known blocked name comes back as `0.0.0.0`:

```bash
sudo apt update
sudo apt install dnsutils -y
dig flurry.com
```

In the answer section, `flurry.com` should show `0.0.0.0`. The Raspberry Pi tutorial uses this name because it is commonly on block lists.

3. On a phone, open a site that usually shows ads. Some ads should be missing. The admin dashboard should start showing queries, and some of them should be blocked.
4. Check the phone's Wi-Fi details. The DNS server should be the Pi's address.
5. Check YouTube separately. Ads may still play. That is the limit described above, not a failed install.

### 8. Basic admin login

- Page: `http://<pi-ip-address>/admin`, or `http://pi.hole/admin` after the router is pointing at Pi-hole.
- Login: the admin password only.
- Change or reset the password on the Pi with `sudo pihole setpassword`.
- The dashboard shows queries and blocked queries. The Disable control can pause blocking without uninstalling Pi-hole.

Bookmark the admin page. Keep the admin password somewhere safe.

## After setup

### Updating

Update two things: the Pi's operating system, and Pi-hole.

For Raspberry Pi OS, connect with SSH and run:

```bash
sudo apt update
sudo apt full-upgrade
```

Raspberry Pi recommends doing that regularly, at least weekly if you can. If an update needs a reboot, run `sudo reboot`.

For Pi-hole, run:

```bash
sudo pihole updatePihole
```

The shorter forms `pihole -up` and `pihole update` are the same kind of update. Check versions with:

```bash
pihole version
```

Pi-hole refreshes its block lists on its own schedule. To refresh them now:

```bash
sudo pihole updateGravity
```

### If the internet breaks

If websites stop loading after you change DNS, the house is usually asking the Pi for names and not getting an answer. The internet connection itself may still be fine.

1. Confirm the Pi is powered on and still has the reserved IP address.
2. If you can still open the router, set the home-network DNS back to automatic, or back to the addresses you used before. Save, then reconnect a phone. Browsing should return even if Pi-hole is down.
3. If you cannot use the router and a device lets you set DNS by hand, set that one device back to automatic.
4. From SSH, check Pi-hole:

```bash
pihole status
```

5. If Pi-hole is stopped, try:

```bash
sudo pihole repair
```

Repair needs the Pi itself to reach the internet. Do not point the Pi's own DNS at Pi-hole while you are repairing it. If the Pi cannot look up names, you can temporarily set a public DNS server on the Pi, repair, and then put the Pi back to normal.

6. After browsing works again, check the reserved address and the router DNS setting before you point the house at the Pi a second time.

A power cut is the common failure. If the Pi stays off and the router still tells every device to use the Pi for DNS, the house loses name lookups until the Pi is back or the router DNS is changed.

### Short troubleshooting list

- The Pi never appears on the network. Check that power is in **PWR IN**, the card was written fully, and the Wi-Fi name and password were entered in Imager. On an original Zero, check the OTG adapter, the Ethernet adapter, and the cable. Confirm you used a 32-bit image on a Zero or Zero W.
- `pi-hole.local` does not work. Use the IP address from the router device list.
- SSH says the connection was refused. SSH was not enabled, or the Pi has not finished booting. Wait, then try again.
- The installer cannot download. The Pi itself has no internet. Check Wi-Fi or the Ethernet adapter before running the installer again.
- The admin page does not open. Use `http://` and the IP address with `/admin` on the end. Confirm you are on the home network, not mobile data.
- The admin password does not work. Reset it with `sudo pihole setpassword`.
- Ads still appear on every site. The phone or TV is not using the Pi for DNS. Check the device DNS setting. Also check that the router does not list a public DNS server next to the Pi.
- Ads disappear on a laptop but not on a phone. The phone may be using mobile data, a private DNS setting, or a VPN.
- YouTube ads still play. See the limits section. Blocking the YouTube video domains would also block the videos.
- A site or app breaks after Pi-hole is on. Open the admin query log, find the blocked name the app needs, and allow that name. Then test the app again.
- Everything is slow to load names right after a reboot. Give the small board a minute. Then check `pihole status`.
- The Pi ran out of disk space during an update. Check free space with `df -h`. An 8 GB card is the minimum for Lite; a larger card leaves room for updates.

## Sources

These are the pages used for this guide. They were checked for the current Raspberry Pi OS release and the current Pi-hole install steps.

- Pi-hole overview: https://docs.pi-hole.net/
- Pi-hole getting started: https://docs.pi-hole.net/main/
- Pi-hole prerequisites, including 512 MB RAM, disk space, supported systems, and static addressing: https://docs.pi-hole.net/main/prerequisites/
- Pi-hole installation: https://docs.pi-hole.net/main/basic-install/
- Pi-hole post-install router DNS and DHCP notes: https://docs.pi-hole.net/main/post-install/
- Pi-hole commands, including update, password, repair, status, and gravity: https://docs.pi-hole.net/main/pihole-command/
- Pi-hole admin web address: https://docs.pi-hole.net/ftldns/webserver/
- Pi-hole blocking answers such as `0.0.0.0`: https://docs.pi-hole.net/ftldns/blockingmode/
- Pi-hole community explanation that ads served from the same domain as the content cannot be blocked by DNS alone: https://discourse.pi-hole.net/t/so-youtube-ads-cant-really-be-blocked-properly-with-pi-hole/34986
- Raspberry Pi Zero models, including Wi-Fi, memory, and processor differences: https://www.raspberrypi.com/documentation/computers/zero.html
- Raspberry Pi getting started, power, microSD, Imager, SSH, and headless setup: https://www.raspberrypi.com/documentation/computers/getting-started.html
- Raspberry Pi OS editions, 32-bit and 64-bit, and updates: https://www.raspberrypi.com/documentation/computers/os.html
- Raspberry Pi OS downloads and which boards the 64-bit images list: https://www.raspberrypi.com/software/operating-systems/
- Raspberry Pi Imager: https://www.raspberrypi.com/software/
- Raspberry Pi hardware power figures: https://www.raspberrypi.com/documentation/computers/raspberry-pi.html
- Official micro USB power supply: https://www.raspberrypi.com/products/micro-usb-power-supply/
- Finding the Pi and connecting with SSH: https://www.raspberrypi.com/documentation/computers/remote-access.html
- Raspberry Pi Pi-hole tutorial, including router DNS, reservation, testing, and the note that some banners cannot be blocked by DNS: https://www.raspberrypi.com/tutorials/running-pi-hole-on-a-raspberry-pi/
