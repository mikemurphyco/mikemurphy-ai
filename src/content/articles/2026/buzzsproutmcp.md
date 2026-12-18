---
title: "Buzzsprout MCP: How To Connect Claude Code and Codex to Your Podcast"
description: "Connect your Buzzsprout podcast to Claude Code and OpenAI Codex with the Buzzsprout MCP plugin, then check analytics, search transcripts, and create soundbites."
pubDate: "2026-12-18"
draft: false
type: "tutorial"
slug: "buzzsproutmcp"
permalink: "/buzzsproutmcp/"
canonicalUrl: "https://mikemurphy.ai/tutorials/buzzsproutmcp/"
contentEra: "ai"
visibility: "public"
author: "Mike Murphy"
featuredImage: "/assets/media/2026/12/buzzsprout-mcp-thumbnail.png"
featuredImageSource: ""
categories:
  - "Tutorials"
  - "Podcasting"
  - "MCP"
tags: []
topics:
  - "buzzsprout"
  - "mcp"
  - "claude-code"
  - "codex"
  - "podcasting"
youtube: ["https://youtu.be/nUVth344FpM"]
search:
  include: true
  boost: 1.0
---

If you host your podcast on Buzzsprout, you can now connect it to Claude Code and OpenAI Codex. Once it's connected, you can ask your AI coding agent to check your stats, refresh old show notes, fix transcripts, or pull soundbites from an episode.

Buzzsprout packages its MCP server as a plugin for both Claude and ChatGPT, so the setup takes a few clicks and one browser sign-in.

## What You Will Learn

In this tutorial, you will connect your Buzzsprout podcast to Claude Code and Codex with the Buzzsprout MCP plugin, then test it with real podcast tasks.

- Add the Buzzsprout plugin in the Claude desktop app
- Add the Buzzsprout plugin in ChatGPT and Codex
- Set up a project folder for your podcast work
- Confirm your agent can reach your show
- Create visual soundbites from your latest episode
- Find the Buzzsprout CLI if you prefer the terminal
- Disconnect the plugin when you no longer need it

## What Is the Buzzsprout MCP?

MCP stands for **Model Context Protocol**. Think of it as a standard plug for AI apps. Buzzsprout built an MCP server, which works like an adapter between your podcast and AI agents like Claude Code and Codex.

With the plugin connected, your agent can do most of what you do in the Buzzsprout dashboard:

- **Analytics:** check show performance, single episodes, or compare episodes
- **Show settings:** find your podcast ID, update the title, description, category, and keywords
- **Episodes:** list, create, schedule, publish, and unpublish episodes
- **Transcripts:** search your whole back catalog, then add or fix transcripts
- **Show notes and chapters:** refresh old show notes and add chapter markers at your own pace
- **Repurposing:** pull soundbites, social clips, and audiograms from your episodes
- **Extras:** tag guests and co-hosts, get embed player codes, and contact Buzzsprout support

A few things still need the Buzzsprout dashboard. You can't **permanently delete episodes** or change **billing or team settings** through the plugin.

## What You Need

- A Buzzsprout account with at least one active podcast (the MCP server works on all Buzzsprout plans)
- The [Claude desktop app](https://claude.ai/download) with access to Claude Code, the [Codex app](https://openai.com/codex/), or both
- A project folder for your podcast work. I made one called `podcast-notes` in my home folder on my Mac.

The project folder gives Claude Code and Codex one place to save transcripts, notes, and anything else they create for your podcast, so you always know where to find it.

Buzzsprout's own instructions live at [buzzsprout.com/ai](https://www.buzzsprout.com/ai).

## Step-by-Step

### Step 1: Add Buzzsprout in Claude

You can add plugins in the browser at [claude.ai](https://claude.ai) or in the Claude desktop app. I'm using the desktop app on my Mac.

1. Open the Claude desktop app and click **Plugins** in the sidebar.
2. Search for **Buzzsprout** and select it.
3. Click **Add** in the top right corner. Your browser opens to the Buzzsprout sign-in.
4. Sign in to Buzzsprout and check that your podcast is selected.
5. Click **Allow access**.

Claude is now connected to the Buzzsprout MCP.

### Step 2: Test the Connection in Claude Code

1. In the Claude desktop app, click the **Code** icon in the sidebar.
2. Click **Choose a folder** and select your `podcast-notes` folder.
3. Ask Claude:

```text
Am I connected to the Buzzsprout MCP? What tools are available and what can I do with them?
```

Claude should name your podcast and list the Buzzsprout tools. If it does, you're ready to go.

### Step 3: Add Buzzsprout in ChatGPT and Codex

ChatGPT and Codex share the same plugins, so you only install Buzzsprout once. You can start from the ChatGPT desktop app, the Codex app, or the browser at [chatgpt.com/plugins](https://chatgpt.com/plugins).

1. Click the **Plugins** icon in the sidebar.
2. Search for **Buzzsprout** and click the **+** button.
3. Sign in to Buzzsprout in your browser and confirm that you see your podcast.
4. Click **Allow access**.

Buzzsprout now shows up under **Plugins** in both ChatGPT and Codex.

### Step 4: Test the Connection in Codex

1. Open the Codex app.
2. Click **Choose project** and select your `podcast-notes` folder. Anything Codex creates lands in that folder.
3. Ask Codex:

```text
Am I connected to Buzzsprout and what tools are available?
```

When I ran this, Codex confirmed my podcast by its podcast ID and reported 44 available tools. Your count may change as Buzzsprout adds features.

### Step 5: Create a Visual Soundbite

Now let's put it to work. Ask Claude Code or Codex:

```text
Create a visual soundbite from my last episode.
```

In my test, Codex had a soundbite ready in about 16 seconds. Click **Create more** to get additional soundbites from the same episode.

From here, try the other jobs from the list above: compare two episodes, search your transcripts for a guest, or refresh the show notes on an older episode.

## Bonus: Use the Buzzsprout CLI Instead

If you prefer working in the terminal, Buzzsprout also has a CLI. It manages your Buzzsprout account without the MCP and includes 16 skills you can give any AI coding agent. The CLI instructions are on the same [Buzzsprout AI page](https://www.buzzsprout.com/ai), under the Buzzsprout CLI section.

Install it in Terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/buzzsprout/buzzsprout-cli/main/script/install | bash
```

Then sign in:

```bash
buzzsprout login
```

## How To Disconnect Buzzsprout

**In Claude:**

1. Go to **Plugins** and select **Buzzsprout**.
2. Click the **...** menu and choose **Disconnect**.
3. After it disconnects, choose **Remove** to uninstall it.

**In ChatGPT or Codex:**

1. Go to **Plugins** and select **Buzzsprout**.
2. Click the **...** menu in the top right corner and choose **Disconnect**.
3. Choose **Uninstall**.

## Links

- [Buzzsprout AI (MCP and CLI instructions)](https://www.buzzsprout.com/ai)
- [Claude Plugins](https://claude.ai/plugins)
- [ChatGPT Plugins](https://chatgpt.com/plugins)
- [Buzzsprout CLI on GitHub](https://github.com/buzzsprout/buzzsprout-cli)

## Related Tutorials

- [Import a Claude Desktop MCP Server into Claude Code](/tutorials/claudecodemcp/)
- [OpenAI Codex: How To Install n8n MCP Server](/tutorials/n8nmcpcodex/)
- [How To Move A Podcast from Simplecast to Buzzsprout Without Losing Subscribers](/tutorials/movepodcast/)
