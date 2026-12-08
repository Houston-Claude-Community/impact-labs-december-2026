# Getting set up

Do this before Saturday if you can. If you get stuck, come anyway and we'll get you going in the first hour.

There are two steps: a Console account for your credits, and Claude on your laptop.

## Step 1: Set up your Console account

Everyone gets $100 in Claude API credits for the day. We'll share a link at the start, and **it only works for a Claude Console account under the same email you used to register on Luma.**

1. Go to [platform.claude.com](https://platform.claude.com).
2. Sign in with the email you registered with. Create an account if you don't have one.

That's it for now. You'll redeem the credits on Saturday morning.

The Console is where API credits live. It's separate from a Claude.ai subscription. If you already have a Claude subscription, you're welcome to build with that too.

## Step 2: Get Claude on your laptop

Pick the path that sounds like you.

### Path A: I'm comfortable in a terminal

Install Claude Code.

**Mac, Linux, or WSL**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows PowerShell**

```powershell
irm https://claude.ai/install.ps1 | iex
```

**Windows CMD**

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

The installer shows no progress while it downloads, so give it a minute. When it finishes, open a new terminal window and check that it worked:

```bash
claude --version
```

If a version number prints, you're done. Full instructions and troubleshooting: [code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup)

### Path B: I've never opened a terminal

That's fine. Download the Claude desktop app from [claude.com/download](https://claude.com/download), install it, and sign in.

You can build a working project there without touching a command line.

### Somewhere in between?

If you'd like to try the terminal for the first time, there's a guide written for first-timers: [code.claude.com/docs/en/terminal-guide](https://code.claude.com/docs/en/terminal-guide)

## Windows notes

- Give yourself a few extra minutes. The steps differ a little from a Mac.
- Not sure whether you're in PowerShell or CMD? PowerShell's prompt starts with `PS C:\`. CMD's starts with `C:\`.
- If you see `'irm' is not recognized`, you're in CMD. Use the CMD command.
- If you see `The token '&&' is not a valid statement separator`, you're in PowerShell. Use the PowerShell command.

## Get this repo

If you're on Path A and use git:

```bash
git clone https://github.com/Houston-Claude-Community/impact-labs-december-2026.git
```

If you don't use git, click the green **Code** button at the top of the repo page and choose **Download ZIP**.

## What to bring

A laptop and a charger. Breakfast and lunch are on us.
