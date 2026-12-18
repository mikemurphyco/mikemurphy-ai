---
title: How to Connect the T3 Code iPhone App to Your Mac with Tailscale
description: Pair the T3 Code iPhone app with T3 Code on your Mac over Tailscale, then control your AI coding agents from your phone.
pubDate: 2026-12-18
draft: false
type: tutorial
slug: t3iphone
permalink: /t3iphone/
canonicalUrl: https://mikemurphy.ai/tutorials/t3iphone/
contentEra: ai
visibility: public
author: Mike Murphy
featuredImage: /assets/media/2026/12/t3-code.jpg
featuredImageSource: ""
categories:
  - Tutorials
  - AI
  - Macs & iOS
tags: []
topics:
  - t3-code
  - tailscale
  - ai-coding-agents
  - claude-code
  - codex
  - iphone
  - remote-access
youtube:
  - https://youtu.be/8l6RVx-H2_k
search:
  include: true
  boost: 1
---

Want to check on your AI coding agents when you're away from your desk?

T3 Code has an iPhone app that can control the T3 Code desktop app on your Mac. In this tutorial, I'm going to show you how to connect the two over your own private Tailscale network.

## What You Will Learn

You'll pair the T3 Code iPhone app with T3 Code on your Mac and send prompts to your Mac from your phone.

- Check which devices are on your Tailscale network from Terminal
- Turn on network access and Tailscale HTTPS in T3 Code
- Create a pairing link and scan its QR code on your iPhone
- Pause, reconnect, or revoke a paired device
- Chat with your AI agents from your iPhone

## What is T3 Code?

T3 Code is a free, open source app that gives your AI coding agents one clean interface. It works with Claude Code, Codex, Antigravity, OpenCode, and Grok Build, and it uses the subscriptions you already pay for.

T3 Code runs on macOS, Windows, and Linux, with mobile apps for iOS and Android. This tutorial uses a Mac and an iPhone, but the same idea applies to the other platforms.

## Two Ways to Connect Your Phone

T3 Code gives you two options for connecting a phone to the desktop app:

- **T3 Connect:** T3 Code's own option. You create a free account and get three host machines. Traffic goes through T3's tunnel on Cloudflare.
- **Tailscale:** Uses your own Tailscale network. There's no device limit, it's free, and traffic only travels between your own devices.

This tutorial uses Tailscale. Think of Tailscale as a private hallway that only connects your devices. Outside traffic can't get in.

## What You Need

- A Mac with the [T3 Code desktop app](https://t3.codes) installed
- An iPhone with the T3 Code iOS app installed
- [Tailscale](https://tailscale.com) installed, signed in, and connected on both your Mac and your iPhone

New to Tailscale? Follow my [Tailscale setup tutorial](/tutorials/tailscale/) first.

## Step-by-Step

### Step 1: Confirm your devices are on Tailscale

Open Terminal on your Mac. On macOS, the `tailscale` command isn't available in Terminal by default, so create an alias that points to the Tailscale app.

```bash
alias tailscale="/Applications/Tailscale.app/Contents/MacOS/Tailscale"
```

This alias lasts for the current Terminal window. To keep it, add the same line to your `~/.zshrc` file.

Then check your network:

```bash
tailscale status
```

Terminal lists every device on your Tailscale network with its Tailscale IP address. Make sure your Mac and your iPhone both appear.

### Step 2: Turn on network access in T3 Code

1. Open the T3 Code desktop app.
2. Open **Settings** with the gear icon in the bottom left corner, or from the menu bar under **T3 Code > Settings**.
3. In the sidebar, under **Connections**, select **Sharing and Access**.
4. Under **Network Access**, turn on the **Network access** toggle.
5. Click **Restart and enable**.

T3 Code shuts down. Open it again when it closes.

### Step 3: Turn on Tailscale HTTPS

1. Open **Settings** again and go to **Sharing and Access**.
2. Turn on the **Tailscale HTTPS** toggle.
3. Leave the default HTTPS port (443) unless you need a different one.
4. Click **Enable**.

T3 Code restarts one more time.

### Step 4: Create a pairing link

1. Open **Settings > Sharing and Access** and scroll to **Authorized clients**. At this point, only the desktop app is listed.
2. Click **Create link**.
3. Give the link a name, such as `iPhone`.
4. Choose the permissions. **Standard** checks every permission except the last one. Pick **Read only** if you only want to watch sessions from your phone.
5. Click **Create link**.

The new client appears in the list with a yellow status, which means it's pending. A green status means a device is connected.

A pairing link expires after five minutes. If it expires, create a new one.

### Step 5: Scan the QR code on your iPhone

1. On your Mac, click **Share** next to the pending link. T3 Code shows a QR code.
2. Open the T3 Code app on your iPhone and tap **Add environment**. If you don't see it, tap **Settings** at the bottom, go to **Environments**, and tap the **+** button.
3. Scan the QR code. The app fills in the pairing code.
4. Tap the check mark in the top right corner.

**Treat the pairing code like a password.** Don't share it, and blur it out if you record your screen.

When the pairing works, your Mac shows up in the iPhone app with a green status. Back on your Mac, the client under **Authorized clients** turns from yellow to green.

### Step 6: Pause or revoke the connection

To disconnect your iPhone for a while, open the T3 Code app on your iPhone, tap **Settings**, go to **Environments**, and turn off the toggle next to your Mac. Turn it back on to reconnect. The status turns green right away.

To remove access for good, click **Revoke** next to the device under **Authorized clients** on your Mac.

### Step 7: Chat with your agents from your iPhone

Pick a model and a project folder in the T3 Code desktop app and start a chat as usual. Then, on your iPhone, tap the chat icon at the bottom. You'll see the same conversation.

Type a reply on your iPhone. The message shows up in the desktop app as you type, and the agent's response appears on both devices.

That's it. You now have T3 Code on your iPhone controlling your Mac over your own private Tailscale network.

## Links

- [T3 Code](https://t3.codes)
- [Tailscale](https://tailscale.com)

## Related Tutorials

- [How To Setup Tailscale on iOS, macOS & Hostinger VPS](/tutorials/tailscale/)
- [How to Use Claude Code Remote Control on Apple Devices](/tutorials/clauderemote/)
- [Create macOS Terminal Alias Shortcuts for Obsidian Vaults](/tutorials/termnalaliases/)
