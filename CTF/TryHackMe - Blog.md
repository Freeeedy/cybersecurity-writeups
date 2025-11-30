# TryHacMe - Blog

**Platform:** [TryHackMe](https://tryhackme.com/room/blog)

**Category:** Boot-to-Root

**Date completed:** 11/29/2025

### Starting Information:
**Task briefing:**

Billy Joel made a blog on his home computer and has started working on it.  It's going to be so awesome!

Enumerate this box and find the 2 flags that are hiding on it!  Billy has some weird things going on his laptop.  Can you maneuver around and get what you need?  Or will you fall down the rabbit hole...

**Exercise level:** Intermediate

### Process:

First, I did a full port **nmap scan** to discover open ports, and the services running on them.

```
nmap -sV -p- -Pn 10.80.183.121
```
- -sV = scan service versions
- -p- = scan all ports
- Pn = don't do initial ping check

**Nmap output:**

<img width="804" height="93" alt="Image" src="https://github.com/user-attachments/assets/8989272d-6d08-4e1f-a04a-d6cfc6997f90" />

Than, I visited the Blog on port 80, and found out that it is a WordPress blog, that means that we can use tools like **[WPScan](https://wpscan.com/)** for further enumeration. Using WPScan we can scan for potential vulnerabilities, user info, and even bruteforce.

Using WPScan, I looked for the WordPress version and for user credentials. And found out that the WordPress version is **5.0**, old vulnderable version, and 2 users, **bjoel** and **kwheel**.

```
wpscan --url http://10.80.183.121 --enumerate u
```
- --enumerate u = find all users

**wpscan output:**

<img width="600" height="230" alt="Image" src="https://github.com/user-attachments/assets/b1002458-4bbc-4579-bff0-329177c63ca3" />
<img width="800" height="100" alt="Image" src="https://github.com/user-attachments/assets/3de0fd39-5e39-4bed-a2e7-5caffd75afec" />

Using WPScan's bruteforce function, I bruteforced password for both usernames. It took about 6 minutes but it successfuly bruteforced the password for the username kwheel.

```
wpscan --url http://10.80.183.121 \
  --usernames /home/freedy/names.txt \
  --passwords /home/freedy/wordlists/rockyou.txt \
  --password-attack wp-login
```

- --usernames = what usernames to use
- --passwords = password wordlist
- --password-attack wp-login = try logging in through wp-login.php with each username/password

**wpscan output:**

<img width="617" height="51" alt="Image" src="https://github.com/user-attachments/assets/3b4edc0c-8a25-4852-aefd-90d9e25bc84d" />

- USERNAME/PASSWORD = kwheel/cutiepie1

With those credentials, I logged in as the user and found that I can upload media.

I tried uploading a shell.php file and setting up a netcat listener, but uploafing .php files was disabled for security reasons. So I tried to add a .jpg extension to the shell.php file, which got uploaded, but I didn't get anything on my listener.

With no luck doing it manually, I decided to use **Metasploit**. Metasploit is a exploitation framework that provides a buch of pre-built modules for web exploits, privilege escalation, payload generation, and post-exploitation.

```
mfsconsole -q

search wordpress 5.0
```

**List of usable exploits:**

<img width="860" height="400" alt="Image" src="https://github.com/user-attachments/assets/6244baa7-b091-4a51-adae-64708555ca60" />