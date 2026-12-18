---
title: "How To Create and Publish Your First npm Package (Beginner's Guide)"
description: "Turn your design system's colors, fonts, and logos into an npm package, publish it to the npm registry, and install it in any project."
pubDate: "2026-12-18"
draft: false
type: "tutorial"
slug: "npmpackage"
permalink: "/npmpackage/"
canonicalUrl: "https://mikemurphy.ai/tutorials/npmpackage/"
contentEra: "ai"
visibility: "public"
author: "Mike Murphy"
featuredImage: "/assets/media/2026/12/npm-package-thumbnail.png"
featuredImageSource: ""
categories:
  - "Tutorials"
  - "npm"
  - "Design Systems"
tags: []
topics:
  - npm
  - nodejs
  - package-json
  - design-system
  - vs-code
  - terminal
youtube:
  - "https://youtu.be/wIV1pbDuCGk"
search:
  include: true
  boost: 1.0
---
If you've been building with AI tools, you've almost certainly run `npm install`. Today we flip that around. I'm going to show you how to make your own npm package, using my design system as the example.

Once your brand colors, fonts, and logos live in a package, every project can install them with one command. Change a color, publish a new version, and each project picks up the change when it updates.

## What You Will Learn

In this tutorial, you'll use npm, VS Code, and the Mac terminal to turn a design system into a public npm package and install it in a new project.

- Check that Node.js and npm are installed
- Set up an npm account with two-factor authentication
- Create or edit the `package.json` file for your package
- Check whether a scoped package name is available
- Choose which files go into the package
- Preview the package with `npm pack --dry-run`
- Publish to the npm registry and install the package in a test project

## What Is an npm Package?

**npm** is the package manager that comes with Node.js. You use it in the terminal to download, install, and publish packages.

A **package** is like a box full of files and code. For this tutorial, I'm filling the box with my design system: my CSS tokens, fonts, and logos.

Three files and folders show up whenever you work with packages:

- **`package.json`** is the manifest, or shopping list. It holds the package name, the version, and what's in the package.
- **`node_modules`** is the pantry. It's the folder where npm puts the packages you install.
- **`package-lock.json`** is the receipt. It records exactly what npm installed.

## What You Need

- **Node.js**, which includes npm. Download it free from [nodejs.org](https://nodejs.org).
- **A code editor.** I'm using [VS Code](https://code.visualstudio.com).
- **A design system** or any folder of files you want to package. I built mine with Claude Code.
- **An npm account** at [npmjs.com](https://www.npmjs.com), so you can publish to the npm registry.

I'm on a Mac, but the same npm commands work on Windows.

## Step-by-Step

### Step 1: Check That Node.js and npm Are Installed

Open Terminal and run:

```bash
node -v
```

Then run:

```bash
npm -v
```

If each command prints a version number, you're good to go. If the terminal says `command not found`, go to [nodejs.org](https://nodejs.org), click **Download**, choose your operating system, and run the installer. Then run both commands again.

### Step 2: Create an npm Account and Turn On 2FA

1. Go to [npmjs.com](https://www.npmjs.com) and click **Sign Up**.
2. Enter a username, email address, and password. Choose the username carefully: it becomes the scope in your package name (more on that in Step 4).
3. npm emails you a one-time password. Paste it into the field and click **Login**.
4. Open your account settings and enable **two-factor authentication (2FA)**.

Do the 2FA step now. If 2FA isn't enabled when you publish, npm stops you with an `E403` error. If that happens anyway, sign in to npmjs.com, enable 2FA, and run the publish command again.

### Step 3: Open Your Project and Find package.json

Open your design system folder in VS Code. On a Mac, you can drag the folder from Finder onto the VS Code icon.

Look in the root of the folder for `package.json`. If you don't have one, open the VS Code terminal (**View > Terminal**) and run:

```bash
npm init -y
```

npm creates a `package.json` file with a name, a version, and a `scripts` section.

### Step 4: Check That Your Scoped Package Name Is Available

A scoped name has two parts:

- **The scope**, before the forward slash. This is your npm username, starting with `@`.
- **The package name**, after the slash.

Lots of people probably have a package called `design-system`. The scope is what makes yours unique. Mine is `@mikemurphyai/design-system`.

In the VS Code terminal, make sure you're in your project folder. Then look up the name on the npm registry, using your own scope and package name:

```bash
npm view @mikemurphyai/design-system
```

This is one time you want to see an error. A `404 Not Found` error means no published package uses that name, so it's available.

### Step 5: Edit package.json

Open `package.json` and find the `name` field near the top. Replace the value with your scoped name. Keep the double quotation marks and the comma at the end:

```json
"name": "@mikemurphyai/design-system",
```

Leave `version` as it is. If you just ran `npm init -y`, it's `1.0.0`.

Next, choose what goes in the package with the `files` field. It's an allow list: npm only packs the files and folders listed here, plus a few it always includes, like `package.json` and `README.md`.

I'm including three things from my design system:

- **Tokens:** my CSS file with the brand colors, typefaces, and styling. When you point an AI agent at your design system, this is the file that tells it how things should look.
- **Fonts:** the font files.
- **Logos:** the logo files.

Here's my `files` field:

```json
"files": [
  "tokens/colors_and_type.css",
  "assets/fonts/",
  "assets/logos/"
]
```

Put a comma after every entry except the last one. Each path must match the folders and files in your project exactly. Mine has a `tokens` folder with `colors_and_type.css` inside, and an `assets` folder that holds `fonts` and `logos`. If `package.json` doesn't have a `files` field yet, add one.

Save the file with **Command + S**. A white dot on the file's tab in VS Code means there are unsaved changes.

You can include as much of your design system as you like. I'm keeping it to the things I use in project after project.

### Step 6: Preview the Package Before You Publish

Before anything goes public, check what's actually in the box. In the terminal, run:

```bash
npm pack --dry-run
```

npm lists what it would pack without creating or uploading anything. Check:

- Your scoped name and version at the top.
- The **Tarball Contents** list. You should see your fonts, logos, and CSS token file.
- Nothing private, like `.env` files, API keys, or client files. If it's in this list, it goes public.

### Step 7: Log In to npm

A package on the free npm plan is public: anyone can download it or install it in their project. Private packages need a paid npm plan. You can update or unpublish your package later, within npm's rules.

Make sure the terminal is in your package folder. If you're not sure, print the working directory:

```bash
pwd
```

Then log in:

```bash
npm login
```

Press **Enter** when npm asks to open the browser. Sign in, confirm with 2FA, and return to VS Code.

### Step 8: Publish the Package

Run:

```bash
npm publish --access public
```

npm lists the files it's publishing and asks you to authenticate. Press **Enter** to open the browser, approve the request, and return to the terminal.

The `--access public` flag matters for scoped packages. Without it, npm treats a scoped package as private, which needs a paid plan.

After a few minutes, npm emails you to confirm the package was published. Your package page lives at `npmjs.com/package/@your-scope/your-package`.

### Step 9: Install Your Package in a Test Project

Let's test it in a fresh, empty project.

1. In VS Code, choose **File > New Window**.
2. Choose **File > Open Folder**, create a new folder (I called mine `npm-test`), and open it.
3. Open the terminal and create a `package.json` file:

```bash
npm init -y
```

4. Install your package, using your own scoped name:

```bash
npm install @mikemurphyai/design-system
```

Two new items appear in the project:

- **`node_modules`:** open it, then open your scope folder. Your package is inside, with the fonts, logos, and tokens ready to use.
- **`package-lock.json`:** the receipt for what you just installed.

Open `package.json` too. Your package now appears under `dependencies`. Bingo.

## How Updates Work

The package has a version number, and every project that installs it uses the same design system. When you change a color or a font:

1. Raise the `version` number in `package.json`. npm won't publish the same version twice.
2. Run `npm publish` from your package folder.
3. In each project that uses the package, run:

```bash
npm update @mikemurphyai/design-system
```

Build it once, and any project can install it with `npm install` and your package name.

## Links

- [Node.js](https://nodejs.org)
- [npm](https://www.npmjs.com)
- [VS Code](https://code.visualstudio.com)
- [npm Docs: Creating and publishing scoped public packages](https://docs.npmjs.com/creating-and-publishing-scoped-public-packages)
- [npm Docs: Configuring two-factor authentication](https://docs.npmjs.com/configuring-two-factor-authentication)
- [npm Docs: package.json files field](https://docs.npmjs.com/cli/configuring-npm/package-json#files)

## Related Tutorials

- [How To Build Your First Website With Astro](/tutorials/astro/)
- [Remotion: How To Get Started Making Videos With Code](/tutorials/remotion/)
- [How To Install Claude Code On Mac Using Native Installer 2026](/tutorials/claudecodeinstall2026/)
