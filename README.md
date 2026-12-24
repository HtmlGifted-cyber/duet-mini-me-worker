# Duet Mini-Me Worker (general template)

A general-purpose helper worker for Claude Duet. It is a template: whoever installs it fills in their own placeholders, connects only the accounts they choose, and approves each action that changes anything.

## What it does
- Keeps Claude Duet's ten skills in one place and loads only the one a task needs.
- Reads, checks and drafts. It never publishes, sends, pays or renews without explicit approval for that exact item.
- Writes a short report after each job: done and proven, claimed but not checked, next step.

## Install (general steps)
1. Unzip this folder into a workspace you control.
2. Open `config/worker.template.json`, copy it to `config/worker.json`, and fill in your own values. Leave a field blank if you don't use it.
3. Connect only the accounts or folders you want this worker to use. Nothing is connected by default.
4. Ask the assistant: "Set up this worker using README.md and config/worker.json." It should confirm each connection with you before using it.
5. Test with a fictional task first, for example a draft reply to a made-up message.

## Rules it keeps
- Never stores passwords, tokens, PINs, payment details or account numbers. Keep those in your own password manager.
- Never writes your name, email or handle into shared files unless you put it there.
- Posts, emails, uploads, renewals and purchases need your approval for each item.
- A "done" claim needs proof before it is passed on.
