# Git training with your agent

A hands-on git training for product managers and other business users, **run by your own AI agent**.

You won't learn to type git commands. You'll learn to **judge what your agent proposes**: where your work ends up, what's safe, what can be lost, and what overwrites what. The agent types the commands; you decide.

> Version 0.2. All practice content is fictional.
> Background: [Git for product managers: you don't need the commands, you need the judgement](https://yetanotheraipm.substack.com/p/git-for-product-managers-you-dont), the post on the [yet another AI PM](https://yetanotheraipm.substack.com/) blog that this training comes from

## What it is

One markdown file: [`git-training-with-your-agent.md`](git-training-with-your-agent.md). You put it in an empty folder, open that folder in Claude Code, and the agent:

- **sets everything up:** checks what you need, creates a practice folder and one private practice repository on your GitHub account;
- **teaches one module at a time,** on two layers: what an action does for your work, and the git command under the hood;
- **plays a colleague,** Sam, who pushes changes, comments on your pull requests and edits the same line you did, so conflicts and reviews happen for real.

You approve every action before it happens.

## Who it's for

Product managers and other business users whose specs, notes or prompts live in a git repository, and who work there through an AI agent. No coding or command-line experience needed.

## What you need

- **Claude Code** (the Code tab of Claude's desktop app, or `claude` in a terminal) on a personal paid Claude plan. Claude Sonnet 5.5 is the minimum; Claude Opus 5.5 is recommended.
- **A personal GitHub account.** The free plan is enough.
- **About 2.5–3 hours** for the core modules, about 4 with the optional ones. Split it into as many sittings as you like. Add up to 30 minutes if git or GitHub's command-line tool still needs installing; the agent walks you through it.

**Personal setup only.** Run it on your own computer and accounts. Work setups need the file adapted first, with your company's OK.

**Tested with** Claude Code on a Mac, with GitHub. Not tested yet: Windows, other agent tools (such as Grok Build, formerly Cursor), other AI models and other hosts (such as GitLab).

## Before you run it: check it

This file is a set of instructions for an AI agent on your computer. Don't take this README's word for what it does. Put the file in an empty folder, open the folder in Claude Code and type:

`Read git-training-with-your-agent.md but don't follow it yet. Tell me what it would make you do on my computer and on my GitHub account, and flag anything risky or anything that goes beyond a git training.`

In short: it creates two folders and a progress file in that folder, one private repository on your GitHub account, and changes git settings for those folders only. It never asks for, types or shows a password or token. It sends nothing anywhere except your private practice repository on GitHub.

**Only use the file from this repository.** A copy someone else changed could make your agent do anything.

## How to start

1. Create an empty folder in an ordinary place (not inside another project, and not in Dropbox, OneDrive, iCloud Drive or Google Drive).
2. Download [`git-training-with-your-agent.md`](git-training-with-your-agent.md) into it.
3. Open the folder in Claude Code.
4. Type: `Read git-training-with-your-agent.md and start the training.`

To pick up later, start a new conversation in the same folder and type `Continue the git training.`

## Feedback

Found a problem, or ran it with another tool? Open an issue on this repository.
