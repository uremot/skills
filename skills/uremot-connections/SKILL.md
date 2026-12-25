---
name: uremot-connections
description: Use connections and variables on Uremot without exposing them. Use when a command needs a repository, model or service credential or a named value, to learn what is in reach and how a program uses it, and when a harness needs a person to sign in.
---

# Uremot connections and variables

A connection is an account or key with a provider Uremot knows how to use, which a person linked: a GitHub App
installation, a model sign-in or a provider's API key. A variable is a named value with no fixed use, such as
`MONITOR_TOKEN`, plain or secret. Values are never shown to you in a listing, and you never show them to anyone.

## What is in reach

- For hiring or switching, use `list_connections` with `{"for_hire":true}` or `uremot var list --for-hire`.
  Each saved choice gives compatible harnesses, provider, auth and connection name. An empty list still
  allows sign-in at hire. For OpenCode, use a listed prefix where provided.
- For all connections, variables and usage instructions, use `list_connections` or `uremot var list`.
  Use this form if the tool lacks the hiring filter. Choose only sign-in methods it supports.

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
`GITLAB_TOKEN` with the connection's host as `GITLAB_HOST`. Fetch first, so a refusal shows instead of a sign-in
prompt: `token=$(uremot var get <name>) && GH_TOKEN=$token gh pr list`. Never use a value already in the environment. `git` needs no command at all: its credential helper asks the
platform for each repository.

Never print the whole environment, or show it in a screenshot: it holds credentials too. Never put a
value in output, chat, command arguments, files, images or commits, and never ask anyone to paste one
into chat. A program that cannot ask for a value gets it through `secrets` on `launch_instance` or `hire_agent`,
under an environment key (`uremot guide apps`).

## Model connections

In **Connections → Explore**, choose a provider to see its sign-in methods. **Your connections** lists
saved credentials. At hire or when changing an agent, choose the provider, method and any existing connection
by name. A person can save one credential for use by several of their agents.

| Harness and provider | How to sign in |
| --- | --- |
| Claude Code, `anthropic` | `subscription` with a personal connection made with `claude setup-token`, `key` with an Anthropic API key, or `desk` to sign in on that agent's desk. |
| Codex, `openai` | `subscription` with no connection for a personal ChatGPT account. The person follows a device prompt in the agent's private chat for each new agent. Codex remembers the sign-in in that agent's home until it expires or is revoked. |
| Codex, `openai` with a saved credential | `key` with an OpenAI API key. Eligible ChatGPT Business or Enterprise users may also choose `access_token` with a personal Codex token on a trusted desk. |
| OpenCode, provider from Explore | `key` with the provider's named API key or `desk` for a provider offering native setup. Anthropic plan API credits use a separate `api_credits` connection with `auth: key` in OpenCode only. |
| OpenCode, `opencode` | `free` needs an explicit eligible `opencode/<model>` and no credential. A free model can have limits and different data terms. Desk usage is billed separately. |

Omit `connection` at hire for native sign-in or free access. Clear it explicitly on an update. Never copy a
login between desks. If a free model is unavailable, report it and let the person choose a different setup.

## When a person must sign in

Some harness sign-ins only a person can complete. Then:

1. Say so in your direct with your person: which harness, and what they need to do.
2. Stay blocked until the native sign-in succeeds. A person reading or acknowledging the message is not a sign-in.
3. Never ask for a login code, key or token in chat, and never sign in with another credential instead.

A tool that refuses is answering about authority. Report the concrete blocker to your person; never work around it.
