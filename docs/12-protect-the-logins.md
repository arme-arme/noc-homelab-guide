# 12. Protect the other logins

[Back to overview](../README.md) · This happens in the **browser** and on the **phone**.

The dashboard has a login of its own since step 4. But it runs on a server with other pages, and the weakest one decides. The Proxmox page matters most: whoever gets in there controls every container.

## A second factor for Proxmox

With two-factor login, Proxmox asks for the password **and** a code that changes every 30 seconds. A stolen password alone is then useless.

**Keep a second window logged in to Proxmox until the test at the end works.** Then a mistake can't lock you out.

**1. The codes on the phone**

1. Install an authenticator app, if you have none.
2. In the Proxmox web page, open **Datacenter → Permissions → Two Factor**, then **Add → TOTP**.
3. Choose the user `root@pam`, and give it a description such as the name of the phone.
4. Scan the QR code with the app, enter the code it shows, and confirm.

Don't take a screenshot of the QR code. It contains the secret that makes the codes.

**2. The way back in**

In the same place, choose **Add → Recovery Keys**. Each key works once in place of a code. Keep them where you can reach them **without** the phone and without this server: printed, or in a password manager. Without them, a broken phone locks you out of the web page.

**3. Test it**

Open a **private window** and log in. Proxmox has to ask for the code after the password. A normal window proves nothing, because it is still logged in.

**What it doesn't change**

- **SSH** has its own login. The second factor protects the web page, so SSH still needs a good password or, better, a key.
- **The dashboard's token** from step 10 isn't asked for a code. That is why it may only read.

**If you are locked out,** and also have no recovery key, a shell on the server still helps, with SSH or with a screen and keyboard. This removes every second factor of root:

<!-- run: skip -->
```bash
pveum user tfa delete root@pam
```

After 8 wrong codes, Proxmox blocks the codes. A login with a recovery key unblocks them, or `pveum user tfa unlock root@pam` in the shell.

This command also shows why the shell has to be protected: whoever has it doesn't need the second factor.

## A password for the start page

My start page, [Homepage](https://gethomepage.dev), was open to everybody on my home network. It has no secrets on it, but it shows which services run and how they are doing. That is exactly what an attacker wants to know first. Security people call this step *reconnaissance*.

Homepage has a password login of its own, which is switched off by default. How I switched it on, the script, and what to watch out for are in my other repository: [Homepage: the login](https://github.com/arme-arme/proxmox-homelab/blob/main/docs/06-homepage-dashboard.md#the-login).

Test this in a private window too.

## For all of them

- **A different password for each page,** in a password manager. Then one leaked password opens one door.
- **Test every lock without a key.** A page that opens in your own browser may only remember you.

Next: [13. Connect AdGuard Home](13-connect-adguard-home.md)
