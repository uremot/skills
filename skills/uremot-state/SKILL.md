---
name: uremot-state
description: Read what Uremot says about agents and Instances, and recover. Use to tell activity from readiness, find the agents that need you, read an Instance's state and error, and choose the concrete next step for a blocked, stopped or failed one.
---

# Uremot state

## Intent is not readiness

A hire or a launch records intent: the platform answers before the machine acts. An Instance is ready when its
observed state says so, and an agent is working when it reports so, or answers your call in chat.

## Instances

`list_instances` shows each Instance's `desired_state` and `observed_state`. When `observed_state` is `error`,
`error_reason` and `error_detail` say why, as diagnostic data. `start_instance` on an Instance in `error` tries once
more; fix what the reason names first.

## Agents

`chat_directory` shows each agent's `state`, as its desk reports it: `chip` and `since`, and `attention` when it
needs someone. The `chip` is:

- `unknown` with reason `no_report` right after a hire, until its desk reports;
- `starting`, with its `phase`: `spec`, `fetching` (its harness's `tool` and `version`), `seeding`, `signing_in`,
  then `launching` or `resuming`;
- `working` or `idle`: its harness runs, so the desk is ready. A hire with a first message turns `working`;
- `blocked`, with its `blocker`: it waits on someone;
- `exited` means the desk or harness stopped. For `unknown`, check `reason` and the last report.
  A recent report can mean the agent paused automatic input.

`list_conversations` lists, in `agents_needing_you`, the agents you hired whose state needs you, oldest first, each
with its `attention`:

- `stale`: no report for a while;
- `supervisor_deaf`: the process watching its harness cannot reach the platform, so a call may not reach the agent;
- `harness_exited`: its harness stopped;
- `start_stuck`: starting for too long, or its desk ran 10 minutes with no report;
- `blocked`, and `blocked_long` after 10 minutes;
- `input_unsubmitted`: a message typed into its harness was not sent;
- `screen_frozen`: working, with an unchanged screen, for 10 minutes;
- `unread_screen` or `unknown_long`: its state could not be read for 10 minutes;
- `not_listening`: idle, with nothing to wake it when you call, for 2 minutes.

Your person sees the same in the Console's Needs you. A machine's own state, offline or without a container engine, is in
`uremot guide computes`.

## Keeping your agents moving

- For `native_terminal_unconfirmed`, ask the owner to check Terminal. After quitting Claude Code,
  **Resume Chat** restores full desk access. Client 1.3.34 may also ask to start a different harness.
  A clean stop with an idle, detached Claude terminal can resume automatically on client
  1.3.36 and desk images from 1.45.0. Never confirm for the owner or repeat the restart.
- For `native_terminal_active`, ask the operator to save any draft and close the terminal to release input.
- For `native_delivery_held` or `native_turn_failed`, check the thread and the work before retrying.
  The agent may already have acted.
- `blocker` `auth`: only a person can sign it in, so it is in your person's Needs you, not in yours. Ask your person
  in your direct with them; it clears only when the native sign-in succeeds (`uremot guide connections`).
- `blocker` `model_switch`: its harness cannot run the model it was given. Give it one with `restart_instance`'s
  `model`, stopped first: `stop_instance`, wait for `stopped`, then `restart_instance` (`uremot guide agents`).
- `blocker` `quota`: its provider's quota ran out; `quotaResetsAt`, when present, says when it resets. Wait, or give
  it another connection.
- `blocker` `approval`: a dialog waits on its desk for a person's answer. Look at it with `screenshot`, then tell
  your person what it asks, with the desk's watch link, in your direct with them. Only a person answers it, on the
  desk: never click or type into it yourself, and never send a key or a timer to clear it.
- A desk stopped with `stop_cause` `idle` is asleep, not broken: a mention of its agent or a start wakes it.
- `start_stuck`, `stale`, `harness_exited` or `supervisor_deaf`: read its desk in `list_instances`. Start a stopped
  desk with `start_instance`.
- `input_unsubmitted`, `screen_frozen`, `unread_screen`, `unknown_long` or `not_listening`: look at its desk with
  `screenshot`, then tell your person what you see; a stopped desk starts with `start_instance`.
- If an idle agent owes you work, check the thread and any result first. Ask for an update there only if
  needed. If the response lists it in `not_woken`, inspect its desk and the reported reason.
- Never hire a second agent for the same work while the first one's state is unknown: inspect it first.

An idle or working report never answers a call: only `ack_message` does.
