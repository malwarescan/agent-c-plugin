<p align="center">
  <a href="https://agentc.croutons.ai/claude"><img src=".github/banner.jpg" alt="Agent C for Claude: your fixes, made where you work" width="100%"></a>
</p>

<p align="center">
  <a href="https://agentc.croutons.ai/claude">Website</a> ·
  <a href="plugins/agent-c/README.md">Plugin docs</a> ·
  <a href="https://agentc.croutons.ai/support">Support</a> ·
  <a href="https://agentc.croutons.ai/privacy">Privacy</a>
</p>

# Agent C for Claude

[Agent C](https://agentc.croutons.ai) finds what keeps a small business out of ChatGPT, Claude and Gemini answers, and writes the fix. This plugin lets Claude Code make those fixes in your website's code. Nothing goes live: every change waits for you to review.

## Add it to Claude Code

```bash
claude plugin marketplace add malwarescan/agent-c-plugin
```

```bash
claude plugin install agent-c@agent-c
```

Then type `/mcp` in Claude Code, choose **agent-c** and sign in with your Agent C email. There's no key to copy.

## Or connect the Claude app

In Claude, open **Settings**, then **Connectors**, and choose **Add custom connector**. Name it Agent C, paste this address and sign in:

```text
https://api.croutons.ai/mcp
```

## What Claude can do with it

- **Read your open fixes.** Each one says what's wrong, why it matters, the exact change, where it goes and how to check it worked.
- **Make the change in the right file.** Claude finds the file behind the page, keeps your wording, and asks about anything it would otherwise guess, like a phone number.
- **Tell you how AI sees you.** How often ChatGPT, Perplexity, Gemini and the other assistants you check name your business, and who they name instead.
- **Check again after you ship.** Start a fresh Agent C check once your change is live, at most once an hour.

## What it never does

Claude makes changes in your files and stops. It doesn't publish, deploy, push to your live branch or merge. It can't approve fixes or change your Agent C account, and it sends Agent C nothing from your repository.

## Try it

Open your website's folder in Claude Code and ask:

> Apply the Agent C fixes in this repo.

You need an [Agent C](https://agentc.croutons.ai) account with a checked website. See [plugins/agent-c](plugins/agent-c/README.md) for the commands and exactly what the plugin includes.

## License

MIT, for the plugin files. The Agent C service has its own [terms](https://agentc.croutons.ai/terms).
