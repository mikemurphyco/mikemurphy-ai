---
title: "Git for Beginners: How To Use Git in VS Code (Commit, Push, Restore)"
description: "Learn what Git commits are, how to push your changes to GitHub, and how to restore a previous version of a file using the VS Code Timeline."
pubDate: "2026-12-31"
draft: false
type: "tutorial"
slug: "gitvscode"
permalink: "/gitvscode/"
canonicalUrl: "https://mikemurphy.ai/tutorials/gitvscode/"
contentEra: "ai"
visibility: "public"
author: "Mike Murphy"
featuredImage: "/assets/media/2026/12/git-vs-code.jpg"
featuredImageSource: ""
categories:
  - "Tutorials"
  - "VS Code"
  - "GitHub"
tags: []
topics:
  - "git"
  - "github"
  - "vs-code"
  - "version-control"
youtube: []
video:
  url: "https://youtu.be/CGGaf5bkISc"
  chapters: |
    00:00 Intro: About The Tutorial
    00:23 What is Git?
    01:01 Git Commits (Snapshots)
    01:25 Git Version Control
    01:43 Requirements
    02:11 The Git Demo
    02:32 Demo Folder Breakdown
    03:13 Show/Hide .git Folder
    03:58 Git (Local) + GitHub (Cloud)
    04:50 Sample.md Doc
    05:05 Open in VS Code
    05:28 U (Untracked)
    06:26 Take A Snapshot (Commit)
    07:09 Stage Changes
    07:36 Commit Message
    07:49 Commit & Push
    08:30 Show Git Commits
    09:14 Open Timeline Panel
    10:18 Text Diff Editor
    10:48 Change Document
    12:01 M (Modified)
    12:32 Commit (Snapshot)
    13:23 Stage Changes
    13:46 Commit Message
    14:32 Change your mind?
    14:49 Show Git Commits
    15:23 Save As Local
    17:14 Verify on GitHub
search:
  include: true
  boost: 1.0
---

Maybe you're like I was for a long time. You understand the idea of Git and version control, but if you had to roll a project back to an earlier version, you'd have no idea how to do it yourself.

Let's fix that with a grilled cheese recipe. We'll save it, change it, push it to GitHub, and then bring the original back.

## What You Will Learn

You'll use Git in VS Code to save versions of a file, sync them to GitHub, and restore an earlier version.

- Understand commits, staging, and pushing
- Recognize untracked and modified files in VS Code
- Commit your changes and push them to GitHub
- Find and compare earlier versions in the Timeline
- Restore a file from a previous commit

## What is Git?

Git is version history for a project folder. It's free, open source, and runs on your computer. Git notices when files change, but you decide when to save a version.

A few terms make the rest much easier:

- **Repository (repo):** A folder that Git is watching.
- **Commit:** A snapshot of your work at one point in time. Think of it as a save point with a name.
- **Stage:** Choose which changes go into the next commit.
- **Push:** Send your commits to GitHub.

Git and GitHub aren't the same thing. **Git** keeps the history on your computer. **GitHub** hosts a copy of your repo in the cloud.

## What You Need

- [VS Code](https://code.visualstudio.com)
- [Git](https://git-scm.com) installed on your computer
- A [GitHub](https://github.com) account
- A project folder connected to an empty GitHub repo

Need help with that last one? Follow [Git & GitHub for Beginners](/tutorials/git/) first. It walks through creating a repo and connecting it to GitHub.

I'm using a Mac, so the shortcuts below are for macOS.

## Step-by-Step

### Step 1: Check that your folder is a Git repo

Open your project folder in Finder and press **Shift + Command + .** (period) to show hidden files. If you see a `.git` folder, Git is set up. That's where your version history lives. Press the shortcut again to hide it.

If there's no `.git` folder, open Terminal, `cd` into your project folder, and run:

```bash
git init
```

This makes the folder a repo on your computer. You still need to connect it to GitHub before you can push.

### Step 2: Add a file to practice with

Drag your project folder onto the VS Code icon to open it. Create a file named `sample.md`, paste in this recipe, and save it:

```markdown
# How to Make a Grilled Cheese

## What You Need

- 2 slices of bread
- 2 slices of cheese
- Butter

## Steps

1. Butter one side of each slice.
2. Put the cheese between the slices, butter side out.
3. Cook on medium-low until both sides are golden.
```

Look for the **U** next to `sample.md`. It means **untracked**. Git can see the file, but it isn't tracking its changes yet.

### Step 3: Make your first commit and push it

1. Click the **Source Control** icon in the left sidebar. You'll see your pending changes.
2. Click the **+** next to **Changes** to stage everything. To stage one file, click the **+** beside that file instead.
3. Enter a commit message: `Add recipe`
4. Click the arrow next to **Commit** and choose **Commit & Push**.

The commit saves the snapshot on your computer. The push sends it to GitHub. Refresh your repo on GitHub and you'll see `sample.md`.

Back in VS Code, the **U** is gone because Git now tracks the file.

### Step 4: Open the Timeline

The Timeline shows the history of the file you have selected. In the **Explorer**, right-click `sample.md` and choose **Open Timeline**.

You can also press **Shift + Command + P** and search for **Focus on Timeline View**.

There's your first commit, **Add recipe**. The Timeline can also list local file saves, which aren't Git commits. To hide them, use the Timeline's filter and uncheck **Local History**.

### Step 5: Change the file and commit again

Two slices of cheese is fine. Four is better. Change the ingredient line to:

```markdown
- 4 slices of cheese
```

Save with **Command + S**. An **M** appears next to the file, which means **modified**. Saving updates the file, but it doesn't create a commit.

In **Source Control**, click `sample.md` to compare the versions side by side. Red shows what's being replaced. Green shows what's new.

Stage the change, enter `Double the cheese` as the message, and choose **Commit & Push**. Your Timeline now has two commits.

### Step 6: Restore the original version

Second thoughts about all that cheese? Let's go back.

This replaces the whole file, so commit any current edits you want to keep first.

1. Select `sample.md`, then click **Add recipe** in the Timeline. The left side is blank because the file wasn't tracked before that commit. The right side shows the original recipe.
2. Click inside the recipe on the **right side**.
3. Choose **File > Save As**. If VS Code shows its own file picker, click **Show Local** to open the Finder window.
4. Select `sample.md` in your project folder, click **Save**, and confirm that you want to replace it.

You're back to two slices of cheese on your computer.

For a small file, you can also copy everything on the right side, paste it over the current version, and save.

### Step 7: Commit and push the restored file

GitHub still has four slices. Git treats your restore as another change, so it needs its own commit.

1. In **Source Control**, click `sample.md` and check that four slices is changing back to two.
2. Stage the change.
3. Enter `Restore original recipe` as the message.
4. Choose **Commit & Push**.

### Step 8: Check your history on GitHub

Refresh `sample.md` on GitHub. It should show two slices of cheese. Click **History** and you'll see all three commits, newest first:

1. **Restore original recipe:** 2 slices
2. **Double the cheese:** 4 slices
3. **Add recipe:** 2 slices

Restoring the file didn't erase anything. The four-slice version is still there if you change your mind again. Pretty cool.

## Links

- [VS Code](https://code.visualstudio.com)
- [Git](https://git-scm.com)
- [GitHub](https://github.com)
- [Source Control in VS Code](https://code.visualstudio.com/docs/sourcecontrol/overview)

## Related Tutorials

- [Git & GitHub for Beginners: Turn Any Project Into a Repo Using VS Code](/tutorials/git/)
- [How To Open VS Code From Terminal with Code Dot](/tutorials/codedot/)
- [How To Install Claude Code Extension in VS Code](/tutorials/claudecodeextension/)
