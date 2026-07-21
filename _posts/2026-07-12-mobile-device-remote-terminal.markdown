---
layout: post
title: "How to Turn Your Mobile Device into a Remote Terminal with Tailscale"
tags: [self-hosting, networking, tutorial]
---

## Installation Instructions

Make sure ssh, mosh, and tailscale are installed on the PC. For this post, I will be using the linux package manager, pacman.

```
sudo pacman -Sy openssh mosh tailscale
```

Next, on your mobile device (note: this post assumes you have an Android), go to F-Droid (or the Google Play Store if you don't have that, though I would not recommend that) and install Termux.

Next on Termux, install openssh and mosh.

```
pkg install openssh mosh
```

## Testing ssh and mosh

Before we begin testing, as an aside, I want to note that you do not _need_ to configure the firewall and test on the same wifi network, as, to my understanding, Tailscale should handle the networking bits for you, but this part is still useful for troubleshooting any problems that come up.

Assuming that the sshd service is running and SSH key authentication is set up, you can skip down to [here](#setting-up-tailscale-and-mosh).

Make sure that you're on the same wifi network and that your router is not isolating devices.

This can be tested by running on your home PC

```
ip addr show | grep wlan | grep inet
```

and on Termux, running

```
ping x.x.x.x
```

with `x.x.x.x` being the ip address that was shown after inet. [^1]

If you see a successful ping

```
PING localhost (::1) 56 data bytes
64 bytes from localhost (::1): icmp_seq=1 ttl=64 time=0.035 ms
64 bytes from localhost (::1): icmp_seq=2 ttl=64 time=0.031 ms
64 bytes from localhost (::1): icmp_seq=3 ttl=64 time=0.031 ms
64 bytes from localhost (::1): icmp_seq=4 ttl=64 time=0.030 ms
^C
--- localhost ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3098ms
rtt min/avg/max/mdev = 0.030/0.031/0.035/0.002 ms
```

With `localhost` being replaced by the ip address you pinged. (If you don't know how to stop pinging, just press CTRL+C)

<p id="sshd">
Assuming we now have confirmed connection, make sure the sshd service is running. It can be enabled and checked that's it's activated with
</p>

```
sudo systemctl enable --now sshd
sudo systemctl status sshd
```

Next, we'll be finding out which port sshd is using. Usually, it's port 22, but sometimes it can be set differently for security reasons.

Do

```
sudo sshd -T | grep -i '^port'
```

to find the port number.

Next, we'll be using ufw to manage our linux firewall.

Enter in these commands.

```
ufw allow 60000:61000/udp
ufw allow 22/tcp
ufw reload
```

With `22` being replaced by the sshd port number. The slice of ports 60000 all the way to 61000 is for mosh, which, unlike ssh's tcp, will be utilizing udp.

`ufw reload` ensures that your new firewall rules are loaded.

On your home pc, make sure that your sshd_config has `PasswordAuthentication yes` and `PubkeyAuthentication yes` in there and uncommented. (delete the hashtag #)

```
nano /etc/ssh/sshd_config
```

Next, set up SSH key authentication so that you won't need to connect through a password, but through what is essentially a "house" key that Termux can use to connect to the home pc.

On Termux, create your SSH key and copy it to your home pc.

```
ssh-keygen -t ed25519
ssh-copy-id -p 22 johnny@192.168.1.67
```

With `johnny` being replaced by your home pc username (if you don't know, on your home pc, do `whoami` to find out), and `192.168.1.67` being replaced by your home pc's ip address.

If this is your first time connecting to the home pc through the Termux app on your smartphone, it will ask if you want to continue connecting. Type out `yes` and hit enter.

If everything has gone right, you are now on your home pc! Yayifications!

Exit out by typing `exit` and now try again with

```
ssh -p 22 johnny@192.168.1.67
```

You should be able to login without a password because your home pc is authenticating you by using the private key stored on your Termux app.

Go to your `/etc/ssh/sshd_config` and replace `PasswordAuthentication yes` with `PasswordAuthentication no` in order to harden your security against unwanted password login attempts.

Next, test that mosh is working by doing on your Termux app

```
mosh johnny@192.168.1.67
```

or if your home pc is using a non-standard port

```
mosh --ssh"ssh -p 2222" johnny@192.168.1.67
```

with `2222` being replaced by whatever port you are using.

You should now have a remote connection to your home pc through mosh! 2x yayifications!

Now that you've completed testing your setup, it's time to clean up your firewall by doing

```
ufw delete allow 60000:61000/udp
ufw delete allow 2222/tcp
ufw reload
```

## Setting up Tailscale

First, make sure the sshd service is running and that you've set up SSH key authentication. Refer to [here](#sshd) for more details.

On your home pc, turn on the the tailscale service with

```
sudo systemctl enable --now tailscaled
```

and ensure that the user account doesn't have to sudo in order to manage tailscale with

```
sudo tailscale set --operator=$USER
```

If `$USER` (which automatically fills in the user account your terminal session is on) doesn't work, fill in that spot with your username.

Enter

```
tailscale up
```

and follow the url that pops up in the terminal to create/login to your tailscale account.

Go to the tailscale app on your mobile device and do the same, making sure that you use the same tailscale account as your home pc is using. Also, if you want to be able to connect to the Internet outside of tailscale, make sure that your phone VPN settings do not block connections without VPN.

On your home pc, enter

```
tailscale status
tailscale whois 100.11.15.4 | grep Name
```

with `100.11.15.4` being replaced by whichever ip address is associated with your home pc in `tailscale status`. If you're not sure which is which, do `hostname`, on your home pc to find out.

`tailscale whois` finds out the domain name (the url) tailscale has given your home pc.

On Termux, do

```
mosh johnny@ip-address
```

with `ip-address` being replaced by either the ip address tailscale has given your home pc or the domain name it has given it.

You're done! Congrats, you're now able to remote into your home pc from anywhere in the world!

If you do want to shut down tailscale on your home pc, do

```
tailscale down
```

### Footnotes

[^1]: grepping "wlan" gives a lot of info, and so to narrow down the info we need, piping \(\|\) that result into `grep inet` gives us an easy to at-a-glance understand line. Same kind of idea holds for all other instances of the use of grep.
