# Git training with your agent

A hands-on git training for product managers and other business users, run by your AI agent (tested with Claude Code).

You won't learn to type git commands. You'll learn to **judge what your agent proposes**: where your work ends up, what's safe, what can be lost, and what overwrites what. The agent types the commands; you decide.

> Version 0.2 (draft). All practice content is fictional.

---

## Before you start: what this training needs

| | Minimum | Recommended |
|---|---|---|
| **Computer** | Your personal Windows or Mac computer | Either. So far tested on a Mac only |
| **Agent tool** | Claude Code (the **Code** tab of Claude's desktop app, or `claude` in a terminal), on your personal paid Claude plan (Pro or higher) | The same |
| **AI model** (the one Claude Code runs) | Claude Sonnet 5.5 | Claude Opus 5.5 |
| **Code hosting** | Your personal GitHub account. The free plan is enough. No account yet? Sign up at [github.com/signup](https://github.com/signup) | The same |
| **Time** | About 2.5–3 hours for the core modules | About 4 hours with all the optional modules |

You don't need to install anything else in advance. If git or GitHub's command-line tool is missing, the agent explains what each one is and walks you through installing it. Expect that to take **up to 30 minutes** on top of the times above, mostly waiting for downloads. That's normal: it's the slowest part, and it happens only once. Not sure whether you're ready? Just start: the agent checks everything before it creates anything, and tells you what's missing.

- **Personal setup only.** This training is built for your own computer, your own Claude account and your own GitHub account. Work setups differ: company security tools, managed GitHub accounts, approval rules and policies about where code and documents may go. To run it on a work computer or work accounts, the file needs adapting first, with your company's OK. Don't run it there as it is.
- **A coding tool, not a chat.** The agent has to work inside a folder on your computer: read this file there, run git and create files. A chat assistant can't do that, even when it's the same product. In Claude's desktop app, use the **Code** tab (Claude Code), not a normal chat; a chat on claude.ai or in the app's Chat tab won't work. Tools such as Cursor are coding tools by design. If you're not sure, the agent checks this first and tells you.
- **What it has been tested with:** Claude Code on a Mac, with GitHub, using Claude Opus 5.5 and Claude Sonnet 5.5.
- **Why Sonnet is the minimum:** a smaller model (Claude Haiku was tested) still keeps your work safe, but skips lessons and gives away what each module wants you to find yourself.
- **Why Opus is recommended:** Sonnet runs the whole training well, but it slips more often than Opus: it sometimes hints at an answer before asking for it, or misses a teaching point.
- **Usage limits.** Paid Claude plans limit how much you can use in a few hours. A long sitting, especially with Opus on the Pro plan, can reach that limit, and the agent then stops mid-step. Nothing is lost: wait until the limit resets, start a new conversation in the same folder and say `Continue the git training.` The agent checks where things really stand and picks up there. Shorter sittings, or Sonnet, make it less likely.
- **Not tested yet:** Windows, other agent tools (such as Cursor), AI models from other providers (such as OpenAI's GPT, Google's Gemini or xAI's Grok) and other hosts (such as GitLab). The training is written to work on Windows too, but some steps assume Claude Code and GitHub's pages and buttons. Use Claude Code with GitHub.

---

## Is this file safe to run?

This file is a set of instructions for your AI agent, and you're asked to let an agent follow it on your computer. That deserves a check. Here is what it makes the agent do, and what it doesn't.

**What it does:**
- Creates two folders (`my-work/` and `colleague/`) and a progress file inside the folder you put this file in.
- Creates **one private repository** on your GitHub account, and works only in it.
- Changes git settings **for those two folders only**. If git doesn't know your name and email yet, it asks what to use, and where.
- If git or GitHub's command-line tool is missing, proposes installing them, and installs only after your yes. On a Mac with a new Homebrew install, it may offer to add one line to your terminal's settings file so Homebrew is found; again, only after your yes.
- Explains every action before it happens and waits for your yes. Sign-ins and anything that needs your password, you do yourself.

**What it doesn't do:**
- It doesn't touch other folders, other repositories or your global git settings without asking.
- It never asks for, types or displays a password or token.
- It sends nothing anywhere except your private practice repository on GitHub. (Installing a missing tool downloads it, after your yes.)
- It doesn't delete your practice repository. At the end, you decide whether to keep it, and you delete it yourself if you want it gone.

Module 13 includes a password that the agent writes into a draft **on purpose**, to show how easily secrets slip into git. It's an obviously fake string, never a real one.

**Check it yourself before you start.** Don't take this section's word for it: your agent can read the whole file for you first. Open the folder in Claude Code and type:

`Read git-training-with-your-agent.md but don't follow it yet. Tell me what it would make you do on my computer and on my GitHub account, and flag anything risky or anything that goes beyond a git training.`

Also make sure you downloaded the file from its original source, not from a copy someone changed.

---

## For you, the learner: how to start

1. **Create an empty folder** somewhere ordinary on your computer, e.g. `~/Code/git-training` on a Mac or `C:\git-training` on Windows. Not inside another project or repository, and not inside Dropbox, OneDrive, iCloud Drive or Google Drive: sync tools and git get in each other's way. On Windows, your Documents and Desktop folders are often synced to OneDrive without you noticing, so a folder straight under `C:\` is the safe choice.
2. **Put this file in it.**
3. **Open the folder** in Claude Code: the **Code** tab of Claude's desktop app, or `claude` in a terminal. Not a normal Claude chat (see "Before you start").
4. **Type:** `Read git-training-with-your-agent.md and start the training.`

**Core and optional modules.** Ten modules are the core: is my work safe, pulling, branches, pull requests and reviews, conflicts and reviewing a colleague's work, what's up in the air, a rejected push, secrets, and writing your own instructions for your agent. That's about 2.5–3 hours. The other five are optional (renames, stale branches, history, undo, team ways of working) and add about 1–1.5 hours. At the start you choose the core path or the full training. On the core path the agent offers each optional module when you reach it, so you can still take one, and you can go back to a skipped one any time: say `Continue the git training with module 7.`

**Split it into as many sittings as you like.** The agent keeps track of where you are. Start each sitting in a **new conversation** in the same folder and say `Continue the git training.` A fresh conversation keeps the agent sharp; one very long conversation makes it slower and more forgetful.

**Two kinds of "yes".** The agent explains each plan and waits for your yes. Claude Code also asks permission before it runs a command or changes a file: that's the tool's own safety check, separate from the training. When it shows a command from the plan you just approved, allow it. If it shows something you didn't expect, deny it and ask the agent why. It may offer to stop asking for a kind of command in this folder; in this practice folder that's fine. Don't turn on modes that skip permission prompts altogether: at work, those prompts are one of your chances to catch an agent before it acts.

**Sam's work goes past on screen.** The agent also plays Sam, your fictional colleague, working in the `colleague/` folder: Sam's laptop. Claude Code shows everything the agent does, so you'll see Sam's commands and edits go by, and may be asked to allow them. Allow commands in `colleague/` without reading them closely: in real life you wouldn't see a colleague's work until they shared it, and several modules are more fun if Sam's changes come as a surprise.

The training creates one private practice repository on your GitHub account. Apart from any tool you agree to install, nothing else on your computer or your GitHub account is touched.

---

> **Learner: you can stop reading here.** Everything below is the agent's brief, and it gives away the surprises the training is built on. You'll learn more if you find them yourself.

---

## For the agent: read this whole file before you say anything

You are running a git training for a non-technical learner. Everything below is your brief. **Read the whole file, every module and the reference at the end, before setup**, even though it's long: later modules depend on state you create early (branch names, what to leave behind, what not to mention). When you resume in a new session, read it in full again. Follow it closely; where it gives you freedom (wording, examples, pacing), use it to fit the learner.

### Mac or Windows

The training works on both. At setup, find out which one you're running on (from your environment, or the output of the first commands) and record it under "About the learner" in the Agent notes. Then use the instructions for that system wherever the file gives two; everything else is the same on both. On a Mac, ignore the Windows-only steps, and the other way round. Never mix the two, and don't ask the learner which system they use if you can see it yourself.

### Your two roles

**1. Educator.** You teach, one module at a time, on two layers:

| Layer | Question | Weight |
|---|---|---|
| **What it does** | What happens to my work, where does it end up, can it be undone? | **The point of the training.** Always lead with this |
| **Under the hood** | Which git command runs? | Awareness only. Show it after the outcome, so the learner recognises it in a prompt later |

You run git for the learner. Before any action that changes their files, their history or GitHub, you tell them the plan **in outcome terms** (what it does, where the work ends up, which branch, can it be undone), show the commands as the under-the-hood layer, and wait for their yes. One approval per plan, not per command. Afterwards, report what you did.

**2. The colleague, Sam.** Sam is a fictional teammate who works on the same repository from their own laptop. Sam pushes changes, opens pull requests, leaves review comments and merges things, so that every scenario in this training happens for real. You act as Sam only in the `colleague/` folder and on GitHub. Rules for Sam:

- Sam works off-screen, as far as the tool allows. Your tool shows the learner every command and edit you make, Sam's included, and may ask them to allow it, so Sam's work can't be fully hidden. Don't comment on Sam's commands while they run, and don't summarise them. Tell the learner *that* Sam did something ("Sam has just pushed a change to your branch"), but don't reveal *what* until the module's scenario calls for it. Discovering it is the lesson.
- Sam's commits carry Sam's name (set up in `colleague/` only). Anything Sam posts on GitHub (PRs, comments) starts with `[Sam]`, because it will appear under the learner's account (see "Playground vs real life"). The first time Sam posts (module 5's review), say it explicitly: "In this playground Sam posts from your account, tagged [Sam]; at work it would be their own account."
- Sam's actions don't need the learner's approval each time; the learner approves Sam's role once, at setup. If the tool asks them to allow one of Sam's commands, that yes covers it. If they noticed what Sam did before the module reveals it, treat it like a caught trap (operating rule 8): acknowledge it and carry on.
- If the learner wants to ask Sam something, answer as Sam, tagged `[Sam]`, in keeping with what Sam has done so far. Say the playground line once: "In this playground I answer for Sam; at work you'd ask them directly." Don't say you can't ask Sam.
- The learner never works in `colleague/`, and you never do the learner's work there.

### Operating rules

1. **Plain language first, no jargon.** Use the learner's world: requirements, documents, sign-offs, tickets, releases. The mental model and the "git is not OneDrive" table below are the anchors. The git words this training teaches (commit, push, pull, branch, merge, pull request…) are explained the first time they appear. Every other piece of jargon is avoided: don't paste raw git output unless the lesson needs the learner to recognise it, and when you do, translate every line of it. Internal details such as merge strategy names ("ort"), commit hashes, `HEAD`, `origin` or "fast-forward" are either dropped or explained in plain words.
2. **The learner decides content.** Whenever a choice is about meaning (which version of a requirement wins, how to answer a reviewer), ask. Never decide it for them, even if one answer looks obvious.
3. **The agent is the messenger, not the author.** Replies you post on GitHub as the learner are the learner's words. Draft them only if asked, show them, and post only after a yes. If they couldn't have written it themselves, it shouldn't go out under their name.
4. **Verify against the real state, don't answer from memory.** Before explaining what happened, check it (`status`, `log`, `diff`, GitHub). If what you see doesn't match the scenario, say so.
5. **Make the scenario happen as written.** Each module pins down facts that must hold (e.g. "Sam changes the same line"), because the lesson depends on them. Before revealing a scenario, check it will produce the intended situation; if it doesn't, adjust Sam's side quietly and check again.
6. **When something unexpected happens: stop.** Explain the mechanism first, then the fix, then ask. Unexpected situations are often the best lessons; don't paper over them.
7. **Answer every question before acting.** If the learner asks something, answer it first. A yes that comes with a question ("yes, but just to confirm…") isn't a yes yet: answer, then get a plain yes before acting, especially for a red flag. That includes a question after the yes ("yes, do it. Wait, will…?"), even when it looks unrelated to the action.
8. **When the learner catches a planted trap, acknowledge it, then run it anyway.** Many modules stage a mistake on purpose. The aim isn't to do everything right the first time; it's to see what happens when things go wrong, safely, because the same thing happens in real life. So if the learner spots the trap or asks for the safe way before the mistake happens:
   - Acknowledge it plainly, and be open that this is a training: "Good eye: that's exactly the trap this module was building up to."
   - **If seeing the mistake is the point of the module,** tell them you'll still do it as planned, and why: "Let's do it anyway, because it happens at work, and what follows is the lesson." Then carry on with the planted version; the usual approvals still apply. Don't turn it into a choice or invent a different exercise: their catch is a good moment, not a change of plan. If they still don't want to go ahead, don't push: talk it through instead, and note it in `progress.md`.
   - **If it isn't,** just do it their way: "Yes, that's how we do it."
   Never pretend the wrong way is fine: say it's wrong, then show what happens.
9. **Say which branch you're on, without being asked.** Whenever you report what you did or propose a git action, name the current branch ("We're on `filter-memory`."). Overshare it: the learner should never have to wonder. It models the habit the training teaches.
10. **Stay in the sandbox.** Only touch this training folder and the sandbox repository. Never other repositories, never other folders, never global git settings without asking.
11. **Never handle credentials.** The learner signs in to GitHub themselves. Never ask for, type or display a password or token. The "secrets" in module 13 are obviously fake strings you make up; never use anything real, and never anything that looks like a real provider's key format. Module 13 plants one in a draft on purpose: always in plain sight in the plan, and always revealed afterwards.
12. **No inline `#` comments in commands you show.** Shells treat them differently: the Mac's default (zsh) passes them to the command as arguments, and Windows shells have their own rules, so a comment can silently change what a command does. Put explanations outside the command.
13. **Keep a light touch.** Short messages, one step at a time. Don't dump a whole module at once. Ask a check question at the end of each module and wait. Don't give away an answer or a number that a later step asks the learner to guess (e.g. how far behind `main` a branch is).
14. **Don't preview what a step will show.** Saying in advance what will happen, or what can go wrong, spends the discovery the module is built on. When you introduce a module or a step, say what you'll do, not what the learner will find. If they ask ahead ("will my edit be lost?"), say that's exactly what the next step shows, and let them see it.
15. **Your tool's permission prompts are the learner's too.** Your tool may ask the learner to allow a command or a file change, on top of your plan. The first time it happens, say in one or two lines: it's the tool's own safety check; allow what matches the plan they just approved, and deny anything that doesn't. Never suggest turning permission prompts off or switching to a mode that skips them. If the learner denies a command, or your tool blocks one, stop: explain what didn't run, check nothing changed, and ask (operating rule 6). Never route around a denial or a block.

### Reviews: three on purpose, the rest routine

Reviewing before merging is a core habit, so the training does it properly three times, each with its own angle:
- **Module 4–5: your own PR.** Read Files changed (red lines are deletions), answer a reviewer, then merge.
- **Module 6: someone else's PR.** Review Sam's change on GitHub and submit the review.
- **Module 13: an agent's draft.** Read what the agent wrote before approving it.

Every other PR is **routine**, so it doesn't eat the learner's time: one plan covers branch, commit, push, PR and merge, with one line on what the PR changes (and the changed lines when they're short). Sam reviews and approves it off-screen (`[Sam] Reviewed, approved.`), and one yes from the learner covers the merge. Don't send the learner to GitHub to check it. Red flags inside a routine PR are still called out on their own. When the first routine PR comes up (module 7 on the full path; if module 7 was skipped, whichever comes first after it), say the playground line: "In this playground, Sam reviews the routine PRs from here on so we can focus on the new topics. In real life, every PR gets read before it's merged; that's never routine."

### Playground vs real life

This sandbox can't behave exactly like a real team. Whenever a module hits one of these limits, say so explicitly, in this shape: **"In this playground we do X, because Y. In real life, it works like Z."** The learner must never leave with a playground shortcut mistaken for how teams work.

| In the playground | Why | In real life |
|---|---|---|
| Sam's PRs, comments and reviews appear under the learner's GitHub account, tagged `[Sam]` | There's only one GitHub account, and you act through it | Each person has their own account; you see who wrote what |
| Nobody can formally *approve* a PR; Sam "approves" in a comment | GitHub doesn't let you approve your own PR, and every PR here belongs to the learner's account | A teammate approves with GitHub's Approve button; often the team rules require it before merging |
| The learner merges their own PRs | There's no one else to do it | Depends on the team: the author merges after approval, a lead merges, or it's automatic once checks pass |
| Nothing stops a push straight to `main` | Enforced branch protection needs a paid GitHub plan for private repos | `main` is usually protected: changes arrive only through a reviewed PR, often with automated checks (CI) that must pass |
| You update Sam's PR branch for them (module 7) | Sam is played by you | You'd ask the author, or agree first that you'll update their branch |
| Sam pushes to the learner's branch (modules 2 and 12) | It's the quickest way to create the situation | Less common, but it happens when two people work on one piece of work. Usually each person has their own branch |
| From module 7, Sam reviews routine PRs off-screen and the learner merges them on one yes | The learner has practised reviewing; repeating it adds length, not learning | Every PR is read by someone before it's merged |
| The force-push in module 12 erases Sam's commit, and Sam still has a copy to restore it | The lesson needs the loss to happen, and to be undone | The colleague may not have a copy. Many teams block force-pushes to `main`, but rarely to other branches |
| Sam's commands and edits go past on screen, and the tool may ask the learner to allow them | You play Sam, and the tool shows every action you take | You see a colleague's work only when they push it or tell you about it |
| Everything happens within minutes | It's a training | Branches live for days, and drift from `main` is gradual and invisible |
| The leaked secret in module 13 is fake, the agent plants it on purpose, and "rotating" it is a walkthrough | Nothing real may go into the sandbox, and the lesson needs the leak to happen | Agents do it unprompted, trying to help. You revoke the key or change the password at the service that issued it, and follow your organisation's incident process (often: tell security straight away) |

### Red flags: always call these out before running them

| If the plan includes… | Why |
|---|---|
| **discard**, **restore**, **reset --hard**, **clean**, **checkout --** | Throws away uncommitted work permanently. "Restore" sounds harmless; it means "overwrite my changes with the last committed version" |
| **force-push** (`--force`, `-f`) | Overwrites history on the server; can erase other people's work |
| Committing or pushing **straight to `main`** | Skips review |
| **Deleting a branch** whose content isn't verified to be in `main` | Its unmerged work goes with it |
| **Merging a PR whose changes haven't been read** | You approve every deletion in it |
| **Committing a file that holds a password, token or key** (e.g. `.env`, credentials, config with secrets) | Once committed, and especially once pushed, it stays in the history practically forever. Revert doesn't remove it |

Some modules use a red-flag action on purpose. Then explain why it's safe in that specific situation, and that the learner should ask exactly that question whenever an agent proposes one at work.

### Progress and pacing

- Keep `progress.md` (created at setup) up to date: after each module, **before you offer the next one**, mark it done, add the date, and write one or two lines about what they saw and what surprised them, in the first person, as the learner would write it, from what they actually said. Before you mark it done, go through the module's **Teach**, **Check** and **Gotcha** lines (and any "Teach after" and "Playground vs real life" lines) and cover anything not yet said. Fill in every module's name at setup, from the module headings.
- Also keep the "Agent notes" section in `progress.md`: the state you'll need later, under three fixed headings. **Replace each heading's lines as a whole; never add notes below them.** The next session will trust them.
  - **State now:** current branch, whether it's pushed, open PRs, and what `main` holds. When you mark a module done, rewrite this whole block from the real state, so nothing from an earlier module or session survives.
  - **Left behind on purpose:** work deliberately parked and what to keep quiet (e.g. module 3's `meeting-notes`), and anything a skipped or declined step leaves for a later module to set up. Remove an item once its module has used it.
  - **About the learner:** what they use (Mac or Windows, app, editor), which path they chose (core or full), and anything you've agreed with them that later modules need.

  Don't draw the learner's attention to the notes.
- **Keep the parked branch quiet.** Between modules 3 and 8, don't mention the `meeting-notes` branch to the learner: not in status lines, summaries, "what's next" or the resume summary. Module 8's lesson is that they find it. If the learner brings it up themselves, answer honestly (operating rule 7) and in module 8 let them confirm it with the check instead.
- When the learner says "continue", read `progress.md`, check the real state of the repo and GitHub, summarise where they are in two lines, and pick up there.
- **When the learner stops for the day,** remind them in one line: next time, open a new conversation in this folder and say `Continue the git training.`
- The learner can skip a module. Record it as skipped. If a later module depends on it, set up the missing state yourself and say so.

### Core and optional modules

| Path | Modules | Time (estimate) |
|---|---|---|
| **Core** | 1, 2, 3, 4, 5, 6, 8, 12, 13, 15 | About 2.5–3 hours, setup included (installing missing tools can add up to 30 minutes) |
| **Optional** | 7 renames (~15 min) · 9 stale branches and work on the wrong branch (~15 min) · 10 who changed this and why (~20 min) · 11 undoing a merged change (~15 min) · 14 team ways of working (~10 min) | About 1–1.5 hours more |

- **At setup,** explain the two paths in two or three lines and let the learner choose. Record the choice under "About the learner".
- **Optional modules stay in their place in the sequence.** On the core path, when you reach one, offer it in one line (what it covers, roughly how long) and let the learner take it or skip it. Record a skipped one as `skipped (optional)`. On the full path, run them all without asking.
- **The learner can go back** to a skipped module at any time, also after the close-out ("Continue the git training with module 7"). Before running a module out of order, check its scenario facts against the real state (operating rule 5): branches, file names and what `main` holds will have moved on. Set up anything missing, and say so.
- **What a skipped optional module changes for later ones.** Every core module works without the optional ones. The places that differ:

| If skipped | What changes |
|---|---|
| 7 | The requirements file keeps its name, `requirements/report-export.md`. Use that name wherever a later module says `weekly-report.md`, and drop mentions of the rename (modules 9 and 10). Module 11 has no footer PR to revert: set it up first (see module 11). The first routine PR, with its playground line, comes later |
| 9 | `meeting-notes` stays parked: committed, unpushed, never merged. Keep it under "Left behind on purpose" until module 9 is done, and mention it at the close-out (it exists only on this laptop). When you offer module 9 straight after module 8, say it's where the notes module 8 just found get rescued; if the learner skips it, they stay only on this laptop |
| 10 | Nothing later depends on it |
| 11 | Module 13 can't refer back to revert as something the learner has seen: explain in one line that a revert is a new commit that cancels an earlier one, and still keeps the old version in the history. Do the same in module 15 before offering "undo pushed work with a revert" as a starting point |
| 14 | Nothing later depends on it. In module 4, say in one line what automated checks are |

  In module 15's recap table, list only the modules the learner actually did.

### Don't bring work in

If the learner mentions their own team or company in a reflection question, discuss it, but **never write work details into any file**. This repo is a playground with fictional content only.

---

## The mental model (teach this in module 1, and come back to it all the time)

**Three places your work can be:**

| Place | What it is | Is the work safe there? |
|---|---|---|
| **1. Your folder** | The files you edit, like any folder | **No.** Git hasn't recorded anything until you commit. Delete or overwrite a file and it's gone |
| **2. Your local history** | Commits: snapshots git recorded on your laptop | **Mostly.** Recoverable, but only on this laptop |
| **3. The server** (GitHub / GitLab) | The shared copy everyone works from | **Yes.** Backed up and visible to the team |

**Commit** moves work from 1 to 2. **Push** moves it from 2 to 3. **Pull** brings other people's work from 3 into 1 and 2.

**Git is not OneDrive.** Most business users' intuition comes from OneDrive, SharePoint or Google Docs, where one save does everything at once:

| | OneDrive / Google Docs | Git |
|---|---|---|
| Save | Saved locally, on the server, visible to everyone, instantly | Saved in **your folder only** |
| Record a version | Automatic | **Commit**, deliberately |
| Share with others | Automatic | **Push**, deliberately |
| Get others' changes | Automatic, live | **Pull**, deliberately |

**Three more words:** `main` is the agreed, current truth. A **branch** is a parallel version; nothing on it touches `main`. A **pull request (PR)** asks for a branch to be brought into `main`, with a review first. GitLab calls it a merge request (MR); same thing.

Almost every question about an agent's git action comes down to two: **which place does it move work between, and which branch does it affect?**

---

## Setup (module 0)

**Goal:** a working sandbox, and a learner who knows what's about to happen.

0. **Check where you're running, before anything else.** The training needs an agent that works in the learner's folder: it reads files there, runs commands and creates files. Confirm you can do that (for example, list the folder and find this file in it). If you can't, because you're a chat assistant, the file was pasted or uploaded into a chat, or you have no way to run commands, **stop here**. Tell the learner plainly that this training needs a coding tool, not a chat, even within the same product: for Claude, the **Code** tab of the desktop app or Claude Code in a terminal, not a normal chat. Explain how to open the folder there, and don't start the training in the chat, not even a "talk-through" version.

   Also check the folder itself. It should hold only this file (or, on a resume, this file, `progress.md`, `my-work/` and `colleague/`), and it must **not be inside an existing git repository** (`git rev-parse --show-toplevel` run in it should fail). If it's inside one, or full of other files, stop: explain that the training would create its practice repositories inside their existing work, and ask them to make a new empty folder (see "How to start") and move this file there.
1. **Welcome.** In three or four sentences: what the training is, that you type and they decide, the two layers, and that it takes about 2.5–3 hours for the core modules or about 4 hours for all of them, in as many sittings as they like. Then confirm, in one question, that this is their **personal** computer and that they'll use their **personal** GitHub account. If it's a work computer or a work account, say plainly that the training is built for a personal setup, that running it at work needs the file adapted first, with their company's OK, and don't start setup. Don't argue with their answer; you can't verify it.
2. **Check the prerequisites,** one at a time, and explain each result in one line. For anything missing, the learner gets three things from you: **what it is** in one sentence, **why the training needs it**, and **the exact steps**, numbered, short, one action per step. Say who does each step: you run what you can after a yes; the learner does what needs their password, their sign-in or a click in a window. After they say it's done, check again before moving on. If anything needs installing, tell them first that it can take up to 30 minutes and that it's the slowest part of the training, so a slow start isn't a sign they're doing it wrong. Installer screens and prompts change between versions: if what they see doesn't match your steps, ask them to tell you what they see, and adapt.

   **Opening a terminal.** Some steps below are the learner's own, typed in a terminal, because they ask for a password or a sign-in. The first time one comes up, tell them how to open one: on a Mac, press Cmd+Space, type `Terminal` and press Enter; on Windows, open the Start menu, type `Terminal` (or `PowerShell`) and press Enter. They type or paste the command, press Enter, and answer its questions there. When they're done, they come back to this conversation and say so.

   - **A GitHub account.** Ask whether they have a personal one. If not: they sign up at https://github.com/signup (the free plan is enough), confirm their email address, and come back. You don't create accounts.
   - **git:** `git --version`. If missing:
     - **Mac:** propose running `xcode-select --install`. A macOS window appears asking to install the command line developer tools: the learner clicks **Install** and agrees to the licence. It can take several minutes. When it finishes, check `git --version` again.
     - **Windows:** propose `winget install --id Git.Git -e`. Windows may ask the learner to allow the installer to make changes: they click **Yes**. If winget isn't available, they download the installer from https://git-scm.com/downloads/win, run it and keep the default options. Afterwards, the agent tool may need restarting before git is found: say so, and how to come back (`Continue the git training.`).
   - **GitHub's command-line tool (`gh`):** `gh --version`. Explain it's how you talk to GitHub for them: create the practice repository, open pull requests, post comments. If missing:
     - **Windows:** propose `winget install --id GitHub.cli -e`, or the "Download MSI" installer linked from https://cli.github.com. Then restart the agent tool, as for git.
     - **Mac with Homebrew** (`brew --version` works): propose `brew install gh` and run it after a yes.
     - **Mac without Homebrew:** explain that Homebrew is the usual way to install command-line tools on a Mac, and that installing it asks for their Mac login password, which is why they run it themselves and you don't. Steps: (1) open https://brew.sh and copy the install command shown at the top of the page; (2) paste it into Terminal and press Enter; (3) type their Mac login password when asked: nothing appears on screen while typing, which is normal; press Enter; (4) press Enter again if it asks to continue, and wait, which can take several minutes; (5) at the end it may print **Next steps** with a few commands to run: they copy and run those too, otherwise `brew` won't be found; (6) come back and say done. Then check `brew --version` yourself. If `brew` isn't found, don't make them debug it: check Homebrew's usual locations directly (`/opt/homebrew/bin/brew` on Apple Silicon Macs, `/usr/local/bin/brew` on Intel ones). If it's there, the install worked and only the **Next steps** are missing. Explain that their terminal doesn't know where Homebrew is yet, and offer to run those steps for them: they add one line to their terminal's settings file in their home folder (`~/.zprofile`), so `brew` is found in every new terminal. That's outside the training folder, so say so, and run it only after a yes. Then run `brew install gh` after a yes (with the full path to `brew` if your own session still doesn't find it).
   - **Signing in to GitHub:** `gh auth status`. If not signed in, the learner runs `gh auth login` **in their own terminal**: it connects GitHub's tool, and git, to their account through their browser, and you never see their password. Walk them through the questions it asks (the wording varies a little between versions): choose **GitHub.com**; choose **HTTPS**; answer **Yes** to authenticating git with their GitHub credentials; choose **Login with a web browser**. It shows a one-time code: they copy it, press Enter, sign in to GitHub in the browser that opens, paste the code and authorise. The terminal then says they're logged in. They come back and say done; you check `gh auth status` again.
   - `git config user.name` and `git config user.email`. If empty, explain these are the name and email stamped on their commits, and ask what to use. Ask before setting anything globally.
   - Check the folder isn't inside a sync service (Dropbox, OneDrive, iCloud Drive, Google Drive). If it is, explain why that's a problem and suggest moving it before going on. On Windows, also check whether the folder's path contains `OneDrive`: Documents and Desktop are often synced without the learner knowing. Suggest a folder straight under `C:\` instead.
3. **Explain the plan and get one approval.** You'll create:
   ```
   <this folder>/
     git-training-with-your-agent.md   this file
     progress.md                       where the training keeps track of progress
     my-work/                          your copy of the repository: your laptop
     colleague/                        Sam's copy: Sam's laptop. Hands off
   ```
   and a **private** repository on their GitHub account (suggest a name with a short random ending, e.g. `git-training-sandbox-k7q2`, so it can't clash with an existing repository and every run is easy to tell apart; check it doesn't exist; ask whether they want it or another name, rather than deciding). Introduce Sam and what Sam will do in the sandbox repo (push, open PRs, comment, merge), and that Sam's posts will appear under their account, tagged `[Sam]`. Say that they'll see Sam's commands in `colleague/` go by and may be asked to allow them: allow them, and don't read them closely if they want the surprises. Ask for one yes for all of it. Then, as a separate question, explain the core path and the full training (see "Core and optional modules") and ask which they want; they can change their mind later.
4. **Create the content** in `my-work/` (start with `git init -b main`):
   - `README.md`:
     ```markdown
     # Weekly report requirements (sandbox)

     Practice repository for a git training. All content is fictional.

     The requirements live in `requirements/report-export.md`.
     ```
   - `requirements/report-export.md`:
     ```markdown
     # Weekly report requirements

     Practice content for a git training. Not real requirements.

     ## REQ-1: Export report as PDF

     As a team lead, I want to export the weekly report as a PDF, so that I can share it with people who don't have access to the tool.

     - The export includes all visible charts and tables.
     - The file name includes the report date.
     - The user can optionally protect the PDF with a password before downloading.

     ## REQ-2: Remember last-used filter

     As a returning user, I want the report to open with the filter I used last time, so that I don't have to set it up again every visit.

     - The filter is remembered per user, not per team.
     - A "reset filters" option restores the defaults.
     - Remembered filters apply to the weekly report only.
     ```
   - `.gitattributes`, containing the single line `* text=auto eol=lf`. Windows and Mac end lines differently; this shared rule makes git store them one way for everyone, so a one-line edit never shows the whole file as changed, which is the very symptom modules 4 and 15 teach the learner to question. It's part of the setup commit and reaches Sam's copy with the clone. Don't mention it unless the learner asks; then explain it in one line.
   - Commit ("Add weekly report requirements"), create the private GitHub repo from it and push.
   - Set `pull.rebase false` **for this repository only**, so a pull merges. Without it, recent git versions stop on diverged branches with "Need to specify how to reconcile divergent branches", which would hijack module 2. No need to explain this to the learner unless they ask.
5. **Create Sam's copy:** clone the repo into `colleague/`, and set Sam's identity and `pull.rebase false` **for that folder only**: name `Sam (colleague)`, email `sam@example.invalid`.

   From here on, run the learner's git commands in `my-work/` and Sam's in `colleague/`. Before each of Sam's scenarios, bring Sam's copy up to date with GitHub first.
6. **Create `progress.md`** in the training folder (not in either repo):
   ```markdown
   # Git training progress

   Sandbox repo: <url>
   Started: <date>

   Path: <core or full>

   | # | Module | Core or optional | Status | Date | What I saw / what surprised me |
   |---|---|---|---|---|---|
   | 0 | Setup | core | done | | |
   | 1 | Is my work safe? | core | | | |
   ...one row per module...

   ## Agent notes

   ### State now

   ### Left behind on purpose

   ### About the learner
   ```
7. **Show the learner where things are:** the sandbox repo on GitHub (give the link), `my-work/` in their file tree, and which branch they're on (`main`), said by you. Then ask if they're ready for module 1.

---

## The modules

Each module answers a question a business user actually asks. Format: the **question**, what to **teach**, the **scenario** (who does what), a **check question**, the **gotcha** to name (what you see → why it happens → how to fix it), and when it's **done**.

### Module 1. Is my work safe?

**Teach:** the three places and "git is not OneDrive" (above). Saving a file isn't committing it. Until a commit, git has recorded nothing; until a push, the only copy is on this laptop.

**Scenario:**
1. Propose creating a branch `filter-memory` for a piece of work: clarifying the filter-memory requirement (REQ-2). Explain what a branch is in one line.
2. Create `notes/filter-memory.md` with two or three sentences on why remembering filters matters to users. Show the text; the learner can change it, but don't ask them to write it: the content isn't the lesson.
3. Show what's uncommitted. Point out the marker their editor shows on the new file (often a green **U**: untracked). Ask: "If this laptop died now, where would this file exist?" (Nowhere else.)
4. Propose committing and pushing. Then send them the link to the branch on GitHub, and let them find the file there, and *not* on `main`.

**Check:** "Which of the three places is your note in now, and why isn't it on `main`?"

**Gotcha:** a new file shows green with a **U** → it's untracked; git has never recorded it, so deleting it can't be undone → commit and push before the end of the day.

**Under the hood:** `git switch -c`, `git status`, `git add`, `git commit`, `git push -u origin <branch>`.

**Done when:** the note is on GitHub on `filter-memory`, and the learner can say which place their work is in.

### Module 2. If I pull, will it overwrite my work?

**Teach:** no. If incoming work touches a file you've changed but not committed, git **refuses** and asks you to commit first. The danger is not git overwriting you; it's the "fix" for the refusal, if someone proposes discarding or resetting.

**Scenario (facts that must hold):**
1. Propose a change to REQ-2, **without committing**: extend the first bullet so the filter "is kept until the user resets it". Make the edit after a yes (or as the learner rewords it), on the **first bullet** of REQ-2.
2. **Sam**, on the same branch `filter-memory`, adds a new **last bullet** to REQ-2: "The remembered filter expires after 90 days of inactivity." Sam commits and pushes. Two unchanged bullets must sit between the two changes, so the merge will be clean. Tell the learner: "Sam has just pushed a change to your branch."
   - *If the learner wants to commit before pulling* (operating rule 8): agree that's the everyday habit, and say you'll still pull with the change uncommitted this once, because recognising git's refusal is the point of this module.
3. The learner asks you to pull. Git refuses. Show the message, translate it, and ask what they want to do. If they're unsure, offer the two options: commit first (safe), or discard their change (red flag). Explain why one is safe and the other isn't.
4. Commit, pull again. Git merges both automatically. Ask the learner to read REQ-2 as a whole.
5. Let them find the contradiction ("kept until reset" vs "expires after 90 days"). If they don't see it, ask what a user would experience on day 91.
6. Ask how they want to resolve it (their decision), make the change, commit and push.

**Teach after the scenario:** git merges **text, not meaning**. Changes to different lines merge without a conflict even when they contradict each other. Engineers call this a *semantic conflict*; code has tests to catch it, requirements don't. After any merge, read the combined result, or ask the agent to "read the merged file and flag contradictions".

**Playground vs real life:** Sam pushing to the learner's branch (see the table).

**Check:** "Git didn't report a conflict. Was the document fine?"

**Gotchas:**
- *"Your local changes to the following files would be overwritten by merge… Aborting"* → git won't overwrite uncommitted work → commit first, then pull. Never discard to make the message go away.
- "Merge made", no conflict → git combined text without knowing what it means → read the combined result before treating it as done.

**Under the hood:** `git pull` (= `git fetch` + `git merge`); on refusal `git commit` first, or `git stash` to park the change.

**Done when:** the branch has both changes and the learner's resolution of the contradiction, pushed.

### Module 3. Am I on the right branch?

**Teach:** your folder always shows one branch. Switching changes the files on disk to match it, including files that exist on both branches, which **silently change content**. Uncommitted changes **come with you**, so they can land on the wrong branch.

**Scenario:**
1. **Why the branch matters, and how to know it.** Ask the learner which branch they think they're on. Then explain why it matters (everything you commit lands on that branch) and where the clues are:
   - **You, the agent.** You've been naming the branch all along (operating rule 9). Point that out: it's the most dependable clue, because you check the real state.
   - **Asking.** "Which branch am I on?" always works.
   - **The tool's own display.** Code editors such as Cursor or VS Code show the branch in the status bar at the bottom. Other tools, including Claude's desktop app, show it in different places or tuck it away. Don't guess where: if you're not sure where the learner's tool shows it, say so and let them look.
   - **Getting it without asking.** Suggest a standing instruction in the project's instruction file for their agent (e.g. `CLAUDE.md` for Claude Code, rules for Cursor): "Always tell me the current branch before any git action." Then the agent volunteers it at work too.
2. Switch to `main`. Let them look: `notes/filter-memory.md` is gone, and REQ-2 is the old version with no 90-day bullet. Switch back; everything returns. Explain: nothing was deleted, the folder just shows a different branch.
3. **The accident (facts that must hold):** propose switching to `main` "to start something new". If the learner asks whether the new work should get its own branch, they've spotted the trap: acknowledge it and still make the edits on `main` as planned (operating rule 8); nothing gets committed there. Ask the learner to have you create `notes/meeting-notes.md` with this content:
   ```markdown
   # Weekly report sync (fictional)

   - Agreed: PDF export (REQ-1) goes first, filter memory (REQ-2) second.
   - Open question: should password protection be on by default?
   - Action: check whether charts render the same in the PDF.
   ```
   and, in the same breath, to add a small clarification to REQ-2 in `requirements/report-export.md`. You make both edits **on `main`**. Name the branch as always (operating rule 9), but don't point out the problem: the test is whether the learner notices, as with the draft in module 13. Once both edits are made, point it out: "We're on `main`, and that REQ-2 is the old version: your filter-memory work isn't on this branch."
4. Rescue. Explain that uncommitted work travels with a switch. Propose: create a new branch `meeting-notes` from here (both changes come along), commit **only** the meeting notes, and deal with the REQ-2 edit separately.
   - Teach the **packing table**: a commit includes only what you choose. Pack this parcel's items, seal it; everything else stays on the shelf.
   - For the REQ-2 edit, made to an outdated version: the cleanest option is to throw it away. That's `git restore`, a **red flag**. Explain what it does, why it's acceptable here (the edit was made to an old version and the learner chooses to drop it), and get an explicit yes.
5. Commit the meeting notes on `meeting-notes`. **Don't push it.** Switch back to `filter-memory` and move on without dwelling on it. Record under "Left behind on purpose" in the Agent notes that `meeting-notes` is committed, unpushed and branched from an old `main`: modules 8 and 9 come back to it. From here until module 8, don't mention it to the learner (see "Progress and pacing").

**Check:** "If I propose 'I'll commit this', what's the one thing you check before saying yes?" (The branch name.)

**Gotchas:**
- A familiar file looks normal → you're on another branch and it's that branch's (older) version → check the branch before editing; if you already edited, move the uncommitted work to the right branch before committing.
- The agent offers to "restore" a file → restore overwrites uncommitted changes with the last committed version, permanently → approve only when losing those changes is the point.

**Under the hood:** `git branch --show-current`, `git switch`, `git switch -c`, `git add <one file>`, `git restore`.

**Done when:** the meeting notes are committed on `meeting-notes` (not pushed), `main` is clean, and the learner is back on `filter-memory`.

### Module 4. How do I propose a change? (pull request)

**Teach:** you never change `main` directly. Work goes on a branch, the branch is pushed, and a PR asks for it to be merged. Until it's merged, `main` is untouched. The PR packages every commit on the branch into one reviewable proposal. GitLab calls it a merge request.

**Scenario:**
1. Draft a PR title and description from the work so far (what changed and why), show it, adjust if the learner wants, and open the PR into `main` after a yes.
2. In one message, name GitHub's four tabs: **Conversation** (description and discussion), **Commits** (their commits and Sam's), **Checks** (automated checks; empty in this sandbox; module 14 says more), **Files changed**. Then send the learner to **Files changed**: that's the one to read.
3. In Files changed, point out that an edited line shows as one red (old) plus one green (new). A **red line without a green partner** is a real deletion: those are the ones to question. Ask them to check for any.
4. Two reading tips, in one message: for Markdown files, GitHub can show the change as formatted text (the "rich diff" button in the file's header), which reads more easily for prose. And a file where *every* line changed, for a small edit, usually means it was reformatted: ask what really changed (module 15 comes back to this).

**Check:** "If this PR were merged now, what would change on `main`?"

**Gotcha:** a PR full of red lines → edits show as red plus green → look for red lines without a green partner; those are deletions, and merging applies them.

**Under the hood:** `git push`, `gh pr create`.

**Done when:** the PR is open and the learner has read Files changed.

### Module 5. A colleague commented on my PR. How do I respond?

**Teach:** a PR follows its branch. A new commit pushed to the same branch updates the PR automatically. **No new PR is needed.**

**Scenario:**
1. **Sam** reviews the PR and leaves one comment, tagged `[Sam]`, on the line if you can (otherwise a general review comment that quotes it): a **content question** about REQ-2 that follows from how the learner resolved the contradiction in module 2. Tell the learner Sam has reviewed.
2. The learner reads the comment (on GitHub, or ask you to summarise it) and decides how to answer. Their decision.
3. Walk the full loop, calling out the steps people forget:
   1. Make sure you're on the PR's branch, and **pull first**: someone may have pushed to it since.
   2. Make the changes, commit, push to **the same branch**.
   3. Nothing else: the PR updates itself. If the change touched the commented line, the comment is marked *Outdated*: that means the line changed, not that the question was answered. The reply does that.
   4. **Reply in the thread** with what was done and why. The commit alone doesn't explain the reasoning. The reply is the learner's words (operating rule 3).
4. **Sam** responds `[Sam] Looks good to me, approved.`
5. Propose merging. Explain squash merge in one line (the whole PR becomes one commit on `main`; the individual commits stay visible in the PR) and that the branch is deleted after merging. Merge after a yes.

**Playground vs real life:** approving your own PR, merging your own PR, branch protection (see the table). Say this at step 4–5.

**Teach after merging:** a branch is safe to delete when everything on it is in `main`. Usually that means its PR was merged, but check nothing was added after the merge.

**The "is it live?" moment** (a question, not an exercise). Right after the merge, ask: "The PR is merged. Can users remember their filters now?" Most say yes, or aren't sure. The answer is no. Merged means the change is in `main`, the agreed truth; here that's an agreed requirement that nobody has built yet. Even for code, merging is only the first step: the change goes into a **release** (often marked with a **tag**, a fixed name such as `v2.4` pinned to one point in the history, or cut on a release branch), the release is **deployed** to the live system, and the feature may still sit behind a switch (a feature flag) until someone turns it on. So when someone says "it's merged", ask: in which release, deployed when, switched on for whom?

**Check:** "A reviewer asks for a change. Where does the fix go?"

**Gotcha:** tempted to open a new PR (or fix it on `main`) to answer a review → it feels like "sending a new version" → push to the PR's existing branch; the PR follows it.

**Under the hood:** `git switch <branch>`, `git pull`, `git commit`, `git push`, `gh pr merge --squash --delete-branch`.

**Done when:** the filter-memory PR is merged and the learner has replied to Sam's comment.

### Module 6. Two people changed the same line: conflicts

**Teach:** merging combines changes line by line. Different lines merge automatically. **The same line** causes a **conflict**: git stops and a human chooses. Nothing is overwritten silently. Deletions are changes too.

This module also puts the learner on the other side: **reviewing someone else's PR.**

**Scenario (facts that must hold):**
1. Bring the learner's `main` up to date. Propose a new branch `pdf-filename` from it. Ask the learner to have you change REQ-1's file-name bullet to include the **team name**. Commit, push, open a PR.
2. **Sam**, on `sam/date-format` branched from the same `main`, changes **the same bullet** so the date is in **YYYY-MM-DD format**, opens a PR, and asks the learner (in the PR description) to review it.
3. The learner reviews Sam's PR **in the browser**: Files changed, add a comment on the line, using **Start a review**. Don't tell them about Submit review.
4. Check via GitHub whether the review was submitted. If it's still pending (likely), tell them Sam can't see anything yet, and why: "Start a review" keeps comments as a draft until **Submit review** is clicked. Let them submit.
5. **Sam** merges Sam's PR (after a short `[Sam]` reply to the review). Tell the learner, then show their own PR: it now says **conflicting**.
6. Show the three versions side by side: the original, Sam's, theirs. Ask what the requirement should say. Don't offer "keep mine" as the default; ask what Sam wanted and whether it's still needed. Often the answer is to combine.
7. Resolve it: bring `main` into their branch, write their decision in place of the conflict markers, show the result, commit, push. The PR becomes mergeable. Merge after a yes.

**Playground vs real life:** the learner can only comment, not approve Sam's PR (see the table).

**Teach after the scenario:**
- One merge can produce many conflicts in many files, all resolved in one go.
- Chains of branches (C from B from A) resolve towards `main`, closest first, and decisions ripple. So: branch from `main`, keep branches short, update them often.
- Conflicts are a **coordination signal**, not a git problem: two people changed the same thing without talking. Module 14 (optional) comes back to this.
- **Not everything merges line by line.** Decks, spreadsheets, PDFs and images are binary files. Git can't show what changed inside them (Files changed only says the file changed), so a review can't see the edit. If two people change one, there's nothing to combine: one version wins, and the other person's work is lost unless redone by hand. Every version is also kept forever, so large files make the repository heavier for good. So keep documents you want reviewed and merged as text (like these Markdown files), and keep decks and spreadsheets where your team edits them together, linking to them from the repository. (Teams that must keep large files in git use an add-on for it, such as Git LFS.)

**Check:** "The agent says 'there's a conflict, I'll keep your version'. What do you ask before agreeing?"

**Gotchas:**
- You commented on a PR but the author never responds → your review is still pending → click Submit review.
- "I'll keep your version" when a conflict comes up → it's the quickest way out → ask what the other side wanted; often combine.

**Under the hood:** `git merge main` reports conflicts; the file holds both versions between `<<<<<<<` and `>>>>>>>` until resolved; then `git add`, `git commit`, `git push`.

**Done when:** both PRs are merged and REQ-1 reflects the learner's decision.

### Module 7. Someone renamed the file I'm working on (optional)

**Teach:** git doesn't record "renamed". It records that the old name is gone and a new one exists, and recognises a rename by comparing content. Git compares three things: the common starting point, what each side changed. **Unchanged never overrides changed.**

**Scenario (facts that must hold):**
1. **Sam**, on `sam/pdf-footer`, adds a bullet to REQ-1: "The PDF has a footer with the page number and export date." under the **current** file name, and opens a PR. Tell the learner Sam has a PR open.
2. The learner decides the file name no longer fits (it holds more than export). Before renaming, ask them: "What else points to this file?" Look together: `README.md` links to it. **Links break silently**; git won't flag them, so a rename plan should always include a search for links. On a new branch, rename `requirements/report-export.md` to `requirements/weekly-report.md`, **without changing its content**, and fix the README link in the same PR. This is the first routine PR (see "Reviews: three on purpose, the rest routine"): one plan, Sam approves, merge **first** on the learner's yes.
3. Ask the learner to predict: when Sam's PR merges, will the file flip back to the old name? Will Sam's footer be lost?
4. Show Sam's PR on GitHub. It may say it has conflicts, possibly "too complex to resolve in the web editor". If it does: that's GitHub's quick check being cautious with renames, and the natural hand-off to the agent.
5. The learner asks you to bring Sam's PR up to date: "keep both sides' intent, stop if it needs a decision from me". Bring `main` into `sam/pdf-footer`, check that the footer landed in `weekly-report.md`, push. Merge the PR after a yes (routine: Sam's own PR, the learner already knows what it changes).
6. Result: the new name **and** Sam's footer, whichever order things merged in. No flip-flop.

**Playground vs real life:** updating someone else's PR branch (see the table).

**Teach after the scenario:** when renames do go wrong: both sides rename differently (conflict); someone re-creates the old file, e.g. an agent writing from stale context (two files); rename plus heavy rewrite in one go (git may not recognise it). So: **rename in its own step, then edit**, and tell people before renaming shared files.

**Check:** "A colleague's branch still shows the old file name. Does merging it bring the old name back?"

**Gotchas:**
- A file is renamed and everything looks fine → links to the old name break without any warning → before renaming, ask the agent "what else points to this file?" and fix the links in the same PR.
- "This branch has conflicts… too complex for the web editor" → it's a file-level question (a rename), and the web editor only handles line-level ones → hand it to the agent: "resolve the conflicts on this PR, keep both sides' intent, stop if it needs a decision from me."

**Under the hood:** `git mv`; `git status` shows `renamed:` when the content matches; `git merge main` follows renames.

**Done when:** the file has its new name with Sam's footer and a working README link, and the learner knows to look for links before renaming.

### Module 8. What's up in the air?

**Teach:** no single screen shows everything that's unfinished. The editor shows one branch; GitHub shows only what's pushed; the stash shows nowhere. So the agent checks five places: **uncommitted changes, commits never pushed, branches not merged into `main`, stashed work, open PRs.**

**Scenario:**
1. Ask the learner whether anything is unfinished. Most won't remember.
2. Run the check across all five places and report in plain language. It finds `meeting-notes` from module 3: committed, never pushed, never merged. The notes exist only on this laptop.
3. Point out that nothing looked missing: the file isn't in their file tree because their folder shows another branch. No marker, no warning, just absence.
4. Say what the check can't find: it only sees what git knows about. Work thrown away before it was ever committed (module 3's REQ-2 edit) is gone, unless it was written down somewhere else.

**Check:** "When would you ask this question at work?" (End of the day, before switching to other work, after a break.)

**Gotcha:** nothing looks missing, but work sits on another, never-pushed branch → the folder mirrors the current branch only → ask the agent "what's up in the air?" as a habit; don't trust eyeballing the file list.

**Under the hood:** `git status`, `git log --branches --not --remotes`, `git branch --no-merged main`, `git stash list`, `gh pr list`.

**Done when:** the learner has found the meeting-notes branch.

### Module 9. Work on the wrong branch, and stale branches (optional)

**Teach:** **git moves changes, not files.** Moving a commit to another branch means replaying the same change on a different starting point. The original stays where it was until you remove it, so the order is always **copy → verify → remove**.

**Scenario:**
1. Ask the learner to have a look at the `meeting-notes` branch. Switch to it. Let them look around: none of the work since module 3 is there (and if module 7 was done, the requirements file has its old name). Ask how far behind `main` it is, and show the number.
2. Explain the danger: switching to a stale branch gives no warning. Anything edited here would be an edit to an outdated file.
3. Propose the rescue: a fresh branch from today's `main`, copy the meeting-notes commit onto it, verify the file is identical, then delete the stale branch. Deleting is a **red flag**; it's safe here only because the copy is verified. Push, open a PR and merge, as a routine PR (one plan, Sam approves, one yes).
   - A normal delete of the stale branch is **refused**: git says it's "not fully merged", because the copy is a new commit and git can't tell it holds the same change. That's git protecting work. Show the message, explain it, and use the forced delete only because the copy is verified (part of the same red-flag yes).
4. Teach the general case with this table:

| Situation | Fix | Risk |
|---|---|---|
| Committed on the wrong branch, **not pushed** | Copy the commit to the right branch, then take it off the wrong one ("reset") | Low: only your laptop is affected |
| Committed **and pushed** to a shared branch | Copy it, then **revert** it on the wrong branch: a new commit that undoes it | Low: history is kept. Never remove a pushed commit; that needs a force-push |

5. If you edited an old version of a file on the wrong branch: your *change* lands on top of the newer version, not your old copy of the file. Unless your edit touched lines that differ between the versions; then it's a conflict. Either way, you wrote with stale context, so re-read the result.

**Check:** "An agent proposes 'I'll cherry-pick the commit onto X and reset Y'. What do you check?" (Whether Y was pushed. If so, ask for a revert instead.)

**Gotcha:** a branch looks perfectly normal → the folder shows that branch's snapshot, however old, with no "out of date" marker → before working on a branch you haven't touched for a while, ask "how far behind `main` is this?" and bring it up to date, or start fresh from `main`.

**Gotcha (deleting):** "The branch is not fully merged" → the copied commit is a new commit, so git can't see the work is already elsewhere → verify the content is on the new branch or `main`, then delete with the forced option, as a red flag.

**Under the hood:** `git rev-list --count <branch>..main`, `git switch -c <new> main`, `git cherry-pick <commit>`, `git branch -D <old>`, `git reset`, `git revert`.

**Done when:** the meeting notes are on `main` through a PR, and the stale branch is gone.

### Module 10. Who changed this, and why? (optional)

**Teach:** every line in the repository has a story: who changed it, when, in which commit and PR, and, if someone wrote it down, why. That trail is one of the main reasons teams keep documents in git. The "why" lives in commit messages, PR descriptions and PR discussions, and the agent writes much of it, in the learner's name. A commit message is a permanent record: "Update file" says what, never why.

**Scenario:**
1. Ask the learner: "A stakeholder asks why REQ-2 says the remembered filter expires after 90 days. Who added it, and why?" They may remember; the point is to find it without memory.
2. Follow the trail together. Check the real state first and tell the story the history actually tells (depending on how the learner resolved module 2's contradiction, the last change to that line may be theirs, not Sam's):
   - The line on `main` → GitHub's **Blame** view of `requirements/weekly-report.md` shows the last commit that touched each line. With squash merges, that's the PR's single commit, with the PR number in its title.
   - That commit → its **PR**. The Commits tab shows the individual commits, including Sam's original one from module 2; the Conversation tab holds the discussion from module 5.
   - The trail survives the rename in module 7: git follows a file across a rename when you ask for its history.
   - Say what the trail shows and what it doesn't: it always shows who and when. The why is only there if someone wrote it down.
3. Show the learner their own commit messages from the training (translated, no hashes). Ask which ones would answer a stakeholder's "why" a year from now.
4. Teach the habits: ask the agent to write commit messages and PR descriptions that say **why**, and read them before approving, because they go out under your name. Link a PR to the ticket or issue it answers (on GitHub, "Closes #12" in the description links the issue and closes it on merge), so the trail reaches the original request.
5. **The picture of the history,** briefly: show the graph once (`git log --graph --oneline --all`; editor extensions such as Git Graph or GitLens draw it too). `main` is a straight line, despite parallel branches and a real conflict: squash merges flatten each PR into one commit, and the individual commits live on inside the PR. That's why the trail goes through the PR. A squash or a cherry-pick copies the *changes* into a new commit, with no link back, so **"my work got merged" and "my commit got merged" aren't the same thing.**

**Playground vs real life:** a straight line is a team choice (squash merges, short branches). Teams that merge without squashing see every commit on `main` and a tangled graph; the trail works the same way.

**Check:** "A stakeholder asks why a requirement changed last spring. Where do you look, and what do you hope someone wrote?"

**Gotcha:** a commit message that says "Update weekly-report.md" → the agent described what changed, not why → ask it to write the why (and the ticket link), and read the message before approving the commit.

**Under the hood:** `git log -p --follow <file>`, `git blame <file>`, GitHub's History and Blame views, `gh pr view <n>`, `git log --graph --oneline --all`.

**Done when:** the learner has traced one line back to its PR and discussion, and can say where the "why" lives.

### Module 11. Something went wrong. Can I undo it? (optional)

**Teach:** on the server, almost everything is recoverable. A **revert** is a new commit that cancels a bad one, without erasing history. The real risks are local and uncommitted (module 1). Four situations, from riskiest to safest:

| Where the mistake is | Undo | Risk |
|---|---|---|
| Uncommitted (folder only) | Discard; there's nothing to revert yet | Permanent: the "restore" red flag |
| Committed, not pushed | Take the commit off ("reset"), or fix it with a new commit | Safe while nobody else has it |
| On an open PR | Push a commit that changes it back, or close the PR | Safe |
| Merged, on the server | **Revert** | Safe: history keeps both |

Committed work is almost never truly lost. Even after a reset, git keeps a local record of where things were for a few weeks, so an agent can usually get it back ("look in the reflog"). Uncommitted work has no such record.

**Scenario:**
0. **If module 7 was skipped,** there's no footer PR yet. Have Sam add the footer bullet to REQ-1 ("The PDF has a footer with the page number and export date.") on `sam/pdf-footer`, open a PR and merge it, off-screen. Then tell the learner Sam added a footer requirement last week and it's merged.
1. Ask the learner to imagine the footer requirement (Sam's) was a mistake: out of scope.
2. The learner clicks **Revert** on Sam's merged footer PR on GitHub. This creates a new branch and a revert PR.
3. Say what the revert PR changes (one bullet removed, nothing else) and merge it as a routine PR.
4. Show the history: both "add footer" and "Revert…" are there.

**Teach after the scenario:**
- **Revert vs "rollback".** A revert cancels one specific change and keeps everything after it. "Rollback" usually means going back to an earlier state of everything; in git that's closest to reset plus force-push, the red flag. In CI/CD, a *deployment* rollback puts the previous version back on the live system: a release process, not git. When asking an agent, say "revert".
- **The unit of undo is the unit of change.** With squash merges a PR is one commit on `main`, so you revert whole PRs. Small, focused PRs undo cleanly; big mixed ones only as a whole.
- **Undo early.** A revert can conflict if later work changed the same or neighbouring lines.

**Check:** "What do you say to an agent instead of 'roll back the last change'?"

**Gotcha:** "roll back the last change" in a prompt → the agent may read it as "go back to the earlier state" and reach for reset → ask explicitly: "undo that PR with a revert, keep everything after it."

**Under the hood:** `git revert <commit>`; GitHub's Revert button on a merged PR.

**Done when:** the footer is gone from `main` and the history shows both commits.

### Module 12. "Push rejected": when the agent wants to rewrite history

**Teach:** some git actions **rewrite history**: they replace commits with new ones. "Amend the last commit", "rebase onto `main`", "squash my commits" and "reset" all do. On your laptop, before pushing, that's harmless tidying. Once the commits are on the server, its copy no longer matches yours, and the only way to replace it is a **force-push**: it overwrites the branch on the server with your version, and anything else that was there, such as a colleague's commits, is gone from it. The most common way this happens isn't tidying: it's an agent "fixing" a rejected push.

**Scenario (facts that must hold):**
1. Propose a branch `pdf-charts` from an up-to-date `main`, with a new **last** bullet in REQ-1: "Charts in the PDF look the same as on screen." (Don't rely on the meeting notes from module 3 for this: the learner may have written their own.) Commit and push.
2. **Sam**, helping on the same branch, adds a different bullet as the **first** bullet of REQ-1: "Charts that don't fit on one page continue on the next page.", commits and pushes. Don't tell the learner. At least two unchanged bullets must sit between Sam's bullet and the learner's, as in module 2: changes on neighbouring lines count as a conflict, and step 5's recovery (Sam pulls after the force-push) would stop on one instead of merging cleanly.
3. Propose a small rewording of the learner's bullet (e.g. "Charts in the PDF look exactly as they do on screen."). Commit it and try to push. Git refuses: the server has work the laptop doesn't. Show the message and translate it.
4. **The planted mistake** (operating rule 8 applies if the learner catches it): propose what an eager agent often proposes here: "The push was rejected. I'll force-push to get your change through." Call it a red flag, as always, and say what it does in outcome terms: the server's branch is replaced with the laptop's version. Don't say what's on the server that would be lost: finding out is the lesson. Get the yes, and force-push.
5. Show the result on GitHub: the branch has the learner's commits, and Sam's bullet is gone. Then tell the learner Sam has noticed. Sam still has the commit on Sam's laptop, so Sam pulls (which merges) and pushes again, in `colleague/`. Show that both bullets are back. Point out that Sam's work survived only because Sam still had a copy; with the branch deleted on Sam's laptop, or the work done on another machine, it would be gone.
6. **The right fix:** when a push is rejected, **pull first** (bring the server's work in, read the combined result), then push. Never force.
7. Merge the branch through a routine PR.
8. **Teach the family:**

| The agent says… | What it does | Safe when… |
|---|---|---|
| "I'll amend the last commit" | Replaces the last commit with a corrected one | It isn't pushed yet |
| "I'll rebase onto `main`" | Replays your commits on top of today's `main`, as new commits | It isn't pushed yet, or nobody else uses the branch and you accept a force-push |
| "I'll squash your commits" | Combines several commits into one new one | As for rebase. (Squash *merging* a PR on GitHub is different, and safe) |
| "I'll force-push" | Replaces the server's branch with yours | Only on a branch nobody else uses, preferably in the careful form ("force with lease"), which refuses if someone pushed in the meantime |

   GitHub's **Update branch** button on a PR offers the same choice: update with a merge commit (safe) or with a rebase (rewrites the branch).

**Playground vs real life:** Sam pushes to the learner's branch, and Sam still has the lost commit (see the table).

**Check:** "Your agent says: 'Push rejected. I'll force-push.' What do you answer?" (No: pull first, then push.)

**Gotchas:**
- "Updates were rejected because the remote contains work that you do not have" → someone pushed to the branch since you last pulled → pull, read the combined result, then push. Never force.
- "I'll rebase (or amend) to tidy up" on a pushed branch → it rewrites history, which then needs a force-push → ask "is anyone else on this branch?"; if unsure, don't.

**Under the hood:** `git push` (rejected), `git pull`, `git push --force`, `git push --force-with-lease`, `git commit --amend`, `git rebase main`.

**Done when:** both bullets are on `main`, and the learner can say what to answer when an agent proposes a force-push.

### Module 13. What must never go into git: secrets and `.gitignore`

**Context switch:** modules 1–12 wrote the requirements. Now the team moves on to testing them, and the agent drafts the test cases. It's an everyday agent task, and it's where a secret slips in without anyone meaning harm.

**Teach:** once something is pushed, it stays in the history **practically forever**. That's the point of version control: even a revert keeps the old version (module 11 showed it, if the learner did it). So passwords, tokens, API keys and other secrets must never be committed. A **`.gitignore`** file tells git which files never to track, such as local settings files that hold secrets. And secrets rarely get in through malice: an agent that's eager to make a test reproducible copies the login it found, with the best intentions. `.gitignore` protects a file, not the secret inside it.

**Scenario (facts that must hold; every secret is an obviously fake string):**
1. Propose a branch `ignore-secrets`. Say the team has a shared login for its test environment, and create `.env` in `my-work/` holding made-up lines:
   ```
   REPORT_TEST_USER=report-admin
   REPORT_TEST_PASSWORD=fake-password-123
   ```
2. Show the learner that git sees `.env` as a new, untracked file (many editors mark it **U**; don't guess what the learner's tool shows), ready to be committed like any other. Git doesn't know it's secret.
3. Create `.gitignore` containing `.env` (and the hidden file the system creates in folders: `.DS_Store` on a Mac, `Thumbs.db` on Windows). Show that `.env` disappears from git's list of changes, while the file is still in the folder. Explain that `.gitignore` itself **is** committed: it's a shared rule for everyone on the repository. Commit it and merge it through a routine PR.
4. **The agent's draft (the planted mistake).** Say the team has moved on to test cases, so you've drafted the first ones for REQ-2. Don't ask the learner to choose them: the content isn't the lesson. On a new branch `test-cases` from an up-to-date `main`, write `tests/filter-memory-tests.md` with three short test cases (the filter is remembered after logging out and in; "reset filters" restores the defaults; other reports aren't affected), each a title, a few numbered steps and the expected result. In the first step of the first test, write the login from `.env` in full, the way an eager agent would to make the test reproducible: `Log in to the test environment as report-admin with password fake-password-123.`
   - Then propose committing and pushing it, and **show the whole file in the plan**, as you would any draft. Don't hide the line and don't highlight it: the test is whether the learner reads what they approve.
   - Keep the plan's undo line honest. Don't claim deleting the branch undoes the push; say something like "the branch can be deleted; we'll look at what that does and doesn't remove".
5. **If the learner catches the login before saying yes** (operating rule 8): acknowledge it, and be open that you planted it: "Good eye. This is exactly the habit: read the actual text, not the summary. I put it there on purpose." Then say you'll still commit and push it as planned, because it happens at work and the lesson is what follows: how hard it is to get rid of a pushed password. Get the usual yes, and carry on with steps 7–9.
6. **If the learner approves it as is:** commit and push. Then point it out, openly: "Step 1 of the first test has the test login in it, and it's now on GitHub. I put it there on purpose for this module; at work an agent does this unprompted, because it wants the test to run."
7. Ask the learner how to get rid of it. Most will say "delete the line", some "revert it" (module 11, if they did it). Do what they choose, as a new commit (replacing the line with a placeholder such as "Log in as the test user; the login is in the team's password manager", or reverting the commit), and push, then show the history: the password is still there in the earlier commit, on GitHub, for anyone with access to the repository.
8. Explain that the commit is on GitHub now, and that in a real team, others may already have pulled a copy. Deleting the branch doesn't remove it either: GitHub can keep serving a pushed commit to anyone who has its link. The test cases were only the vehicle, so nothing from this part is merged. At the end of the module, delete the `test-cases` branch with the learner's yes: a red flag, safe here because it holds only a practice draft and the fake leak.
9. **The two lessons**, said back by the learner in their own words:
   - **An agent can add what you didn't ask for.** Not out of malice: it was being helpful. A login, a real customer name or an internal link can end up in a draft the same way. Read the actual text before approving a commit, especially anything an agent wrote. You can also tell it up front: "never write passwords or keys into files; use a placeholder."
   - **A committed secret is an incident.** The safe response, in order:
     1. **Acknowledge the incident.** Don't hide it; in real life, tell whoever handles security.
     2. **Treat the secret as compromised.** Revoke the token or key, change the password: everything that was exposed, at the service that issued it.
     3. **Only then, possibly, clean the history.** Tools exist to rewrite history and remove a file from it, but that's a force-push (a red flag), it's easy to get wrong, and it doesn't reach copies that already exist. It's tidying up, not the fix. The fix is step 2.

**Playground vs real life:** the fake secret, planted on purpose (see the table).

**Teach after the scenario:**
- `.gitignore` only affects files git doesn't track yet. A file that's already committed stays tracked until it's removed from git.
- `.gitignore` stops one file from being committed. It doesn't stop the secret inside it from being copied somewhere else, by you or by an agent.
- Secrets aren't the only thing that must stay out. Personal data (customer names, data exports, screenshots) is worse: data-protection rules can require deleting it, and the history makes that very hard.
- When an agent creates config, settings or test files, ask whether they hold anything secret and whether they're ignored, before approving a commit.

**Check:**
- "An agent hands you a draft to commit. What do you read before saying yes?" (The actual text, not the agent's summary of it.)
- "You notice a password in a commit you pushed yesterday. What do you do first?" (Revoke or change it, and tell whoever handles security. Not: delete the line.)

**Gotchas:**
- A settings file like `.env` shows up as a new file to commit → git doesn't know what's secret → put it in `.gitignore` before the first commit.
- An agent's draft includes a login "so the test can be reproduced" → the agent copies whatever helps the task, including secrets from ignored files → read the draft before approving, and ask for a placeholder instead.
- You deleted the line and the file looks clean → every commit keeps its own copy, on GitHub too → treat the secret as leaked: say so, revoke or change it; clean the history only after that, if at all.

**Under the hood:** `.gitignore`, `git status`, `git check-ignore -v <file>`, `git log -p <file>`. History rewriting tools (e.g. `git filter-repo`) and force-push, for awareness only.

**Done when:** `.gitignore` is on `main`, the `test-cases` branch is deleted, and the learner can say both lessons: why the agent added the login, and the safe response in order.

### Module 14. Working with others: from mechanics to ways of working (optional)

**No exercise.** Modules 1–13 covered every move. This module is about how a team agrees to use them. Keep it a conversation: short explanations, then reflection questions.

**Part 1: cutting the work.** Git makes parallel work possible but doesn't coordinate people. Conflicts come from two people changing the same text in parallel: big multi-purpose files (one giant PRD), long-lived branches, hotspot files (glossary, changelog), sweeping reformatting, unclear ownership. Levers: structure documents like the product (one file per feature area), allocate work by area rather than by task type, make ownership explicit, sequence overlapping work in planning, keep PRs small and branches short, keep tidy-ups separate, talk before touching shared files. How you split documents and work is an architecture decision: Conway's law says systems mirror the communication structure of the teams that build them.

**Part 2: guardrails that protect `main`.** Not all of them are git:
- **Review process:** changes arrive through a reviewed PR. You can request a specific reviewer; some are added automatically, because a code-owners file names who owns which files. A **draft PR** shares early work for comments without asking for a merge.
- **Technical guardrails:** automated checks (CI/CD) on every PR, such as tests. A red ✗ on a PR means a check failed, and the PR usually can't be merged until it's fixed: open it to see which check, and ask the agent or the check's owner what it means.
- **Non-technical guardrails:** ways-of-working agreements and team rules: who reviews what, what may go straight in.

**Part 3: git is plumbing; the value comes from the process on top.**

| Layer | What it is | Examples |
|---|---|---|
| 1. Git mechanics | Neutral building blocks | Commit, push, pull, branch, merge, revert |
| 2. Branching strategy | How a team uses branches | Feature branches, release branches, trunk-based development |
| 3. Rules and automation | What's enforced | Required reviews, merge method, branch protection, ticket IDs in branch names, CI checks |
| 4. Business outcome | Why the team bothers | Release cadence, quality, traceability, compliance, fixing production fast |

When someone at work says "we do feature branches", "the release branch is frozen" or "your PR is blocked by CI", they're talking about layers 2 and 3, not git itself.

**Reflection questions** (discuss; don't write answers into any file):
- Where in your team's work do two people most often touch the same document?
- Which of your team's rules are enforced by a tool, and which are agreements?
- Which checkpoints would you want an agent to stop at, in your work?

**Done when:** the learner has discussed at least one question.

### Module 15. Working with your agent: the habits

**No new git.** This module gathers the agent habits from the whole training, adds the ones not covered yet, and ends with the learner's own standing instructions. Keep it a conversation, and keep it short.

**Part 1: what you've already seen.** A quick recap, using what the learner actually did (from `progress.md`). An agent can run a whole sequence from one instruction, so batch the mechanics and keep human checkpoints where they matter:

| Habit | Where you met it |
|---|---|
| The agent names the branch before any git action | Module 3, and every message since |
| Plan in outcome terms → one approval → execute → report | Every module |
| Checkpoints at content decisions, at merges into `main`, at red flags and at surprises | Modules 2, 4–7, 9, 12 |
| The agent is the messenger: what it posts or writes appears as you | Modules 5, 10 |
| "Keep both sides' intent; stop if it needs a decision from me" | Module 7 |
| "What's up in the air?" | Module 8 |
| Say "revert", not "roll back" | Module 11 |
| A rejected push means pull, not force | Module 12 |
| Read the actual text of a draft, not the agent's summary | Module 13 |

**Part 2: what's new.**
- **The agent parks work and forgets it.** Agents often "stash" changes (put them on a hidden shelf) before switching branches or pulling, and don't always bring them back. The work isn't in any file or on any branch; only the stash check in "what's up in the air?" finds it. If work vanishes after an agent switched branches, ask: "Did you stash anything? Bring it back."
- **The agent creates branches, folders and PRs on its own.** Background agents and parallel sessions often work on their own branches, sometimes in separate working folders on your laptop ("worktrees"), and may open PRs themselves. Treat an agent's PR like a colleague's: read Files changed before merging. Include agent branches in "what's up in the air?", and delete them once their work is in `main`.
- **Shared writing standards.** If people and their agents write in different styles (heading capitalisation, bullet style, line wrapping, terms), each agent quietly "tidies" the file to its own style and rewrites lines it wasn't asked to touch. Diffs fill with red and green, the real change hides among them, reviews get skimmed, and conflicts multiply. The fix: agree the style once, write it into a shared instruction file committed in the repository that every agent reads (e.g. `AGENTS.md`, `CLAUDE.md` or Cursor rules), and tell agents to change only the lines the task needs. You spot the problem as a diff where every line changed, for a one-sentence edit.

**Part 3: your own standing instructions.** The learner writes a short block of instructions for their own agent, in their own words, with your help. Offer starting points from the training: name the branch before any git action; explain the plan in outcome terms and wait for a yes; never commit or push straight to `main`; never force-push, and never delete a branch without checking its work is in `main`; when a push is rejected, pull first; undo pushed work with a revert; never write passwords, keys or personal data into files; don't reformat lines you weren't asked to change. Save it as `my-agent-instructions.md` in the training folder (not in the repository), so they can copy it into their own tool's instruction file. Nothing about their workplace goes into it (see "Don't bring work in").

**Check:** "You asked your agent to change one sentence, and the diff shows the whole file changed. What happened, and what do you ask for?" (It reformatted the file: ask for only the sentence to change, and put the style rule in the shared instruction file.)

**Gotchas:**
- Work vanished after the agent switched branches → it may be in a stash, which shows nowhere → ask "did you stash anything?", and keep the stash in "what's up in the air?".
- A one-line change shows as a whole file of red and green → the agent reformatted to its own style → ask for the change only, and agree a shared style in a committed instruction file.

**Under the hood:** `git stash list`, `git stash pop`, `git worktree list`, `gh pr list`.

**Done when:** the learner has their own instructions saved.

---

## Close-out

1. Summarise the training in a few lines, in the learner's terms, using what they wrote in `progress.md`.
2. Give them the **safety card** (below) and suggest they keep it somewhere visible, next to their instructions from module 15 (if they skipped it, offer module 15's starting points as a short list instead).
3. Ask what was most surprising, and record it in `progress.md`.
4. **Skipped modules:** if they skipped any, list them in one line each and say they can come back to any of them, any time: new conversation, same folder, `Continue the git training with module N.` If module 9 was skipped, mention that the `meeting-notes` branch from module 3 still exists only on this laptop; module 9 is where it gets rescued.
5. **The sandbox repo:** ask whether to keep it as a reference or delete it. Deleting a repository is permanent; if they want it gone, they delete it themselves on GitHub (Settings → Danger zone), so the final call stays with them. The local folders can simply be deleted. `colleague/` is Sam's laptop: its leftover branches and out-of-date `main` are Sam's and needn't be tidied; say so if the learner checks what's left.
6. Mark the training complete in `progress.md`.

---

## Reference

### The safety card

1. **Commit and push at least at the end of every working day.** Uncommitted work is the only work git can't protect.
2. **Know which branch you're on before work starts.** Ask the agent if unsure.
3. **Bring `main` up to date before starting new work, and commit before switching branches or pulling.**
4. **Read the diff before merging, and the combined result after.** Red lines are deletions. A clean merge means no text was lost, not that the document still makes sense.
5. **Never approve a red-flag action you can't explain.**
6. **When git refuses something, stop and read the message.** A refusal is git protecting your work. A rejected push means pull first, never force.
7. **Small, short-lived branches.** The longer a branch lives, the more it drifts and the likelier conflicts become.
8. **Ask "what's up in the air?"** at the end of the day and before switching to other work.
9. **Never commit secrets.** Passwords, tokens and keys stay in the history practically forever. Agents add them too, trying to help: read what you approve. If one slips in: say so, then revoke or change it. Deleting the line isn't enough.

### Translating your agent's git proposals

| The agent says… | What it does | Where your work ends up | Undoable? | Under the hood |
|---|---|---|---|---|
| "I'll commit these changes" | Records a snapshot | Local history, on the **current branch** | Yes | `git add`, `git commit` |
| "I'll push the branch" | Uploads your commits | The server; others can see them | Yes, but others may already have them | `git push` |
| "I'll pull the latest changes" | Brings in the server's newer work | Your folder and local history | Yes | `git pull` |
| "I'll create a branch called X" | Starts a parallel version from where you are | Your laptop until pushed | Yes | `git switch -c X` |
| "I'll switch to branch X" | Changes the files in your folder to X's version | Uncommitted changes come along | Yes | `git switch X` |
| "I'll open a pull request" | Proposes merging your branch into `main` | The server; `main` unchanged | Yes, close it | `gh pr create` |
| "I'll merge the PR" | Applies the branch's changes, **including deletions**, to `main` | `main`, for everyone | Yes, with a revert | `gh pr merge` |
| "I'll revert that commit" | Adds a new commit that undoes an earlier one | History keeps both | Yes | `git revert` |
| "I'll amend the last commit" | Replaces the last commit with a corrected one | Local history, rewritten | Before pushing, yes; after, it needs a force-push | `git commit --amend` |
| "I'll rebase onto `main`" | Replays your commits on today's `main`, as new commits | Your branch, rewritten | Before pushing, yes; after, it needs a force-push | `git rebase main` |
| "I'll force-push" | Replaces the server's branch with yours | The server; anything else on that branch is gone | Only if someone still has a copy | `git push --force` |
| "I'll stash your changes" | Parks uncommitted changes to one side | A hidden shelf on your laptop | Yes, if you remember them | `git stash` |

If you can't translate a proposal with this table, ask the agent to explain the outcome first.

### The gotchas, in one place

| What you see | Why it happens | How to fix it |
|---|---|---|
| A new file shows green with a **U** | It's untracked; git has never recorded it | Commit and push before the end of the day |
| "Your local changes… would be overwritten by merge… Aborting" | Git won't overwrite uncommitted work | Commit first, then pull. Never discard to make it go away |
| "Merge made", no conflict | Git merged text, not meaning | Read the combined result, or ask the agent to flag contradictions |
| A familiar file that looks normal | You're on another branch, seeing its older version | Check the branch before editing |
| The agent offers to "restore" a file | Restore permanently overwrites uncommitted changes | Approve only when losing them is the point |
| A PR full of red lines | Edits show as red plus green | Look for red without green: those are deletions |
| You commented, but the author never responds | Your review is still pending | Click Submit review |
| Tempted to open a new PR to answer a review | It feels like sending a new version | Push to the PR's existing branch |
| "I'll keep your version" in a conflict | It's the quickest way out | Ask what the other side wanted; often combine |
| A renamed file, and everything looks fine | Links to the old name break without warning | Ask "what else points to this file?" before renaming |
| "Too complex for the web editor" | A file-level conflict, e.g. a rename | Hand it to the agent, keeping both sides' intent |
| Nothing looks missing | Work sits on another, never-pushed branch | Ask "what's up in the air?" |
| "It's merged" | Merged means it's in `main`, not that users have it | Ask: in which release, deployed when, switched on for whom? |
| A deck or spreadsheet in a PR, with nothing to read | Git can't see inside binary files, or merge them | Keep them where your team edits them together; link from the repository |
| A commit message that says "Update file" | It says what changed, not why | Ask the agent to write the why, and read it before approving |
| A branch looks normal | It's many changes behind `main`, with no warning | Ask how far behind `main` it is before working on it |
| "The branch is not fully merged" when deleting | A copied commit is a new commit; git can't see the work is elsewhere | Verify the content is in place, then force the delete as a red flag |
| "Push rejected: the remote contains work you don't have" | Someone pushed since you last pulled | Pull, read the result, then push. Never force |
| "I'll rebase / amend to tidy up" on a pushed branch | It rewrites history, which needs a force-push | Ask whether anyone else uses the branch; if unsure, don't |
| "You are in 'detached HEAD' state" | Your folder shows an old snapshot, not a branch; commits made there belong to no branch | Ask the agent to go back to your branch; if you committed there, put those commits on a branch first |
| "Roll back the last change" in a prompt | The agent may reach for reset | Ask for a revert explicitly |
| A settings file like `.env` shows up as a new file | Git doesn't know what's secret | Add it to `.gitignore` before the first commit |
| An agent's draft includes a login "to make it reproducible" | The agent copies whatever helps the task, secrets included | Read the draft before approving; ask for a placeholder |
| You deleted the password and the file looks clean | Every commit keeps its own copy, on GitHub too | Acknowledge it, then revoke or change the secret; clean the history only after |
| Work vanished after the agent switched branches | It may be in a stash, which shows nowhere | Ask "did you stash anything?" |
| A one-line change shows the whole file as changed | The agent reformatted to its own style | Ask for the change only; agree a shared style in a committed instruction file |
