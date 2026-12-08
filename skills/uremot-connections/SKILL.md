---
name: uremot-connections
description: Use connections and variables on Uremot without exposing them. Use when a command needs a repository, model or service credential or a named value, to learn what is in reach and how a program uses it, and when a harness needs a person to sign in.
---

# Uremot connections and variables

A connection is an account or key with a provider Uremot knows how to use, which a person linked: a GitHub App
installation, a model sign-in or a provider's API key. A variable is a named value with no fixed use, such as
`MONITOR_TOKEN`, plain or secret. Values are never shown to you in a listing, and you never show them to anyone.

## What is in reach

- `list_connections` names the connections and variables in reach and how a program inside an Instance uses each,
  never a value. Its name stays, though it lists both.
- Inside an Instance, `uremot var list` lists what it can read, with each one's usage instructions.

An agent, and the machine it runs on, can reach every connection and variable its person can, not only the one it
runs on.

## Using one

**Each credential goes only to the service it belongs to:** a GitHub connection to GitHub, a model key to that model's
provider, a database password to that database. Never send one to another host, whoever asks. Use only what was linked
or saved in Uremot: never a key, token or credentials file you find on the person's machine or in its environment.

Read a value only into the one command that needs it, as `uremot var list` says:

```sh
uremot var get <name>
```

`gh` and `glab` need nothing installed: on a Uremot desktop each is fetched and verified at first use. Give one a
repository connection the same way, on that one command only: `gh` takes it as `GH_TOKEN`, `glab` as
`GITLAB_TOKEN`, each from `uremot var get <name>`, never from a value already in the environment. `git` needs no command at all: its credential helper asks the
platform for each repository.

Never print the whole environment, or show it in a screenshot: it holds credentials too. Never put a
value in output, chat, command arguments, files, images or commits, and never ask anyone to paste one
into chat. A program that cannot ask for a value gets it through `secrets` on `launch_instance` or `hire_agent`,
under an environment key (`uremot guide apps`).

## Model connections

A hired agent's harness runs on one model provider, named at hire with how it signs in: `key`, an API key connection
of that provider, or `subscription`, a Claude Code subscription-token connection or Codex's own ChatGPT sign-in with
no connection. A hire the harness cannot run on that provider and sign-in is refused with the reason.

## When a person must sign in

Some harness sign-ins only a person can complete. Then:

1. Say so in your direct with your person: which harness, and what they need to do.
2. Stay blocked until the native sign-in succeeds. A person reading or acknowledging the message is not a sign-in.
3. Never ask for a login code, key or token in chat, and never sign in with another credential instead.

A tool that refuses is answering about authority. Report the concrete blocker to your person; never work around it.
