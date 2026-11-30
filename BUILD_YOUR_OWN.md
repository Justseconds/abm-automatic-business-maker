# Build your own: an old laptop as a private server you run from your phone

This is the foundation ABM runs on. You can use the same setup for your own project: any web app that runs on the laptop becomes something you can open privately from your phone.

It takes an afternoon. You do not need to be a developer, but you do need patience with the terminal.

## What you need

- A laptop you can wipe completely. Ours is a budget model with 8 GB of memory and a 128 GB drive.
- A USB stick, 8 GB or larger. It gets erased.
- A second computer to prepare the stick.
- A phone.
- Home internet.

Everything on the laptop will be deleted. Copy off anything you want to keep first.

## Step 1: Put Linux on it

1. On the second computer, download **Linux Mint (Cinnamon Edition)** from linuxmint.com.
2. Write it to the USB stick with **balenaEtcher**. The download must sit on the computer's own disk, not on the stick you are writing to.
3. Plug the stick into the laptop and open its boot menu while it starts. On our Acer that meant pressing F2 to enable the "F12 Boot Menu" setting, then F12 on the next start.
4. Choose the USB stick, then **Start Linux Mint**.
5. Double-click **Install Linux Mint**.
6. Choose **Erase disk and install Linux Mint**. Under **Advanced features**, select **Use LVM** and tick **Encrypt**.
7. Set an encryption password and write it down on paper. If you lose it, the disk cannot be recovered.
8. Finish the installer and restart.

Encryption means a stolen laptop gives up nothing. The cost is typing that password at every start.

## Step 2: Make it behave like a server

Update everything:

```bash
sudo apt update && sudo apt full-upgrade -y
```

Then open **Power Management** from the menu. For both A/C and battery:

- Suspend when inactive: **Never**
- When the lid is closed: **Do nothing**

Now the laptop keeps running with the lid shut. Leave it plugged in.

Check the drive is healthy before you trust it:

```bash
sudo apt install -y smartmontools
sudo smartctl -H -A /dev/nvme0n1
```

You want `PASSED` and zero media errors. Your drive may have a different name; `lsblk` lists them.

## Step 3: Install the tools

Git and Docker:

```bash
sudo apt install -y git curl docker.io docker-compose-v2
sudo usermod -aG docker $USER
```

Restart, then confirm Docker works:

```bash
docker run hello-world
```

Node.js 24:

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs
node -v
```

## Step 4: Connect your phone privately

Tailscale creates a private network between your own devices. Nothing is exposed to the public internet.

On the laptop:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Open the link it prints and sign in. Then install the Tailscale app on your phone and sign in with the same account. Both devices should appear in the app.

In the Tailscale admin page, open the menu for the laptop and choose **Disable key expiry**, so the server does not log itself out in a few months.

## Step 5: Create a login key and keep it safe

Your app needs a password that only you hold. Make a long random one and store it in a locked file:

```bash
mkdir -p ~/.myapp
openssl rand -hex 24 | tr -d '\n' > ~/.myapp/owner-token
chmod 600 ~/.myapp/owner-token
```

Check it saved. This should print 48:

```bash
wc -c ~/.myapp/owner-token
```

To read it when you need to log in:

```bash
cat ~/.myapp/owner-token; echo
```

Save it in your phone's password manager. Do not text it, email it, or screenshot it.

## Step 6: Run your app and open it from your phone

Start your web app on the laptop, listening only on the laptop itself (`127.0.0.1`). In this example it uses port 3210.

Then open a private, secure door to it:

```bash
sudo tailscale serve --bg 3210
```

The first time, Tailscale may ask you to enable Serve by visiting a link. Afterwards it prints an `https` address. Open that address on your phone with Tailscale connected, and log in with your key.

That is the whole foundation: an encrypted laptop running your app, reachable only from your own devices.

## Mistakes we made, so you can skip them

- **Holding the power button to shut down.** Our laptop had been switched off that way dozens of times, and it corrupted the old system. Always shut down from the menu.
- **A full disk.** The laptop started at 99% full. Wiping it was faster than cleaning it.
- **Saving the installer onto the USB stick we were trying to write.** It has to live on a computer's disk.
- **Forgetting that `>` overwrites.** One command run at the wrong moment emptied our key file. Check with `wc -c` after writing a secret.
- **Pasting terminal output back into the terminal.** Paste one command at a time, and only the command.
- **Typing a letter l where a number 1 belonged.** Copy and paste commands when you can.
- **Screenshots with a key in them.** Run `clear` before you take a screenshot.

## Where to go next

- Run your app as a service, so it starts when the laptop boots.
- Back up your data somewhere other than the laptop.
- Keep secrets in a locked settings file, never in your code or your repository.
- Give other people their own limited access. Never share your owner key.
