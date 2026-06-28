# Kimchi Mobile App — Exploration

> **Status: exploratory brainstorm, not a committed roadmap.** This document
> captures product thinking and a candidate MVP scope for a Flutter-based
> companion app. Nothing here is scheduled or promised. It exists to give a
> future build a running start and to pressure-test whether the idea is worth
> building at all.

## TL;DR

Kimchi runs long, semi-autonomous agent work (`ferment auto`) that occasionally
needs a human — to approve a risky action, answer a blocking question, or sign
off on a finished phase. Today that human-in-the-loop gate is chained to your
terminal. **The mobile app's one job is to break that chain: your phone buzzes
only when the agent genuinely needs you, and you respond in two taps.**

We are *not* porting the TUI to a phone. Nobody wants to write code on a phone,
and a terminal emulator on a 6" screen is a worse version of the thing you
already have. The wedge is the thing kimchi uniquely has that most coding tools
don't: **autonomous runs that can outlive your attention span.**

Framing: **kimchi mobile = mission control for autonomous agent runs.** Or, less
politely: *babysit your coding agent from the bus.*

## Why a mobile app benefits kimchi

A coding agent running unattended for 40 minutes has three states where it
stalls and you have no idea unless you are staring at the terminal:

1. **Blocked** — it needs an architectural decision or a clarification.
2. **Permission requested** — a risky bash command, a write outside scope.
3. **Phase complete** — it wants sign-off before continuing to the next phase.

Each of these is a moment where the agent is idle, burning wall-clock time,
waiting on a human who isn't looking. The mobile app converts that dead time
into a push notification and a one-tap response. Concretely, it:

- **Unchains autonomy from the terminal.** Kick off a ferment, walk away, get
  pinged only when needed. This makes `ferment auto` meaningfully more useful.
- **Shortens the stall-to-resume latency.** The gap between "agent blocked" and
  "human answered" is the hidden tax on every long run. A phone in your pocket
  shrinks it from "whenever I next look at my laptop" to "30 seconds."
- **Surfaces work kimchi already tracks.** Ferment progress, phases/steps,
  grades, and per-phase/per-model cost are all already computed server-side.
  The phone just renders them.
- **Differentiates kimchi.** "Run agents you can actually walk away from" is a
  sharper story than "another coding agent in your terminal."

## Scope decisions (locked for this exploration)

| Decision | Choice | Consequence |
|---|---|---|
| **Core purpose** | The leash (monitor + approve), not a full client | Phone is read-mostly with a few high-value write actions. No code editing, no terminal emulator in v1. |
| **Connectivity** | Lean on teleport | Phone is another client of the existing teleport server. Minimal new backend; the gap is a structured event channel, not infrastructure. |
| **Audience / timing** | Exploratory; power users first | Optimize for kimchi heavy users running long ferments. Growth story is secondary and later. |
| **Stack** | Flutter | Cross-platform, good at streaming lists + status cards + push + diff rendering. |

## Why teleport makes this tractable

The teleport subsystem already provides the hard parts of a mobile backend. See
[`docs/teleport.md`](./teleport.md). The phone reuses, rather than reinvents:

| Teleport capability | What the phone gets for free |
|---|---|
| **Server-side long-lived sessions** | Sessions keep running after every client disconnects. The phone can attach to a run that started on a laptop. |
| **Remote API endpoint** (`KIMCHI_REMOTE_ENDPOINT`) | A single, already-authenticated surface for the phone to talk to. |
| **WebSocket attach/detach** | The phone is just another (lazy) client. The transport already handles reconnection, token refresh near expiry, and degraded states. |
| **Workspace/session status model** | `active / disconnected / idle / completed / unreachable` maps directly to a mobile session list. |
| **API-key auth** | Reuse the existing auth path; no new identity system for v1 (pairing UX TBD — see open questions). |

### The one real gap

Teleport streams **raw PTY bytes** — a terminal scrollback. "The leash" needs
**structured events**: `blocked`, `permission_requested`, `phase_complete`,
`run_failed`, `run_done`, each with enough payload to render a response card and
route a push notification. You cannot reliably drive a notification or an
approve/deny card off a stream of terminal escape codes.

So the critical-path work is **not** mobile infrastructure — it's defining a
small **agent event protocol** that the orchestrator emits and the teleport
server can fan out to subscribed clients (including push). This is the
load-bearing dependency for the whole idea, and it is also useful independent of
mobile (the web/desktop clients could consume the same events). If this protocol
doesn't exist or can't be added cleanly, the project should stop here.

## Architecture sketch

```
┌─────────────┐     agent events      ┌──────────────────┐   WS / push   ┌────────────┐
│  kimchi     │  (blocked, perm,      │  teleport server │  ───────────► │  Flutter   │
│ orchestrator│  phase_done, …)       │  (event fanout + │               │  app       │
│  on sandbox │ ───────────────────►  │   push relay)    │  ◄─────────── │ (the leash)│
└─────────────┘                       └──────────────────┘   responses   └────────────┘
       ▲                                                                        │
       └──────────────── resume / approve / answer (routed back) ──────────────┘
```

1. The orchestrator emits structured lifecycle events alongside its normal PTY
   output.
2. The teleport server fans events out to attached clients and, for
   notification-worthy events, to a push relay (APNs / FCM).
3. The Flutter app receives a push, shows a response card, and sends the user's
   decision back through the server to the waiting agent, which resumes.

Read-only surfaces (ferment progress, cost) are plain request/response against
the remote API; only the live feed and the leash events need the socket.

## MVP feature list ("the leash")

Strictly scoped to the unique value. Everything else is explicitly deferred.

### In scope (v1)

- **Push notifications** on: `blocked`, `permission_requested`, `phase_complete`,
  `run_failed`, `run_done`.
- **Response cards** — approve / deny a permission, or answer a blocking
  question, inline from the notification or the app, without opening anything
  else.
- **Live activity feed** — a streamed, read-only view of the agent's current
  phase and recent tool calls for one run. (Render structured events richly;
  fall back to a lightly-formatted PTY tail for everything else.)
- **Session list** — the runs you can attach to, with teleport status
  (`active / disconnected / idle / completed`).
- **Pairing + auth** — connect the app to your kimchi account/sandboxes via the
  existing API-key path (exact UX is an open question).

### Explicitly deferred (not v1)

- Code/file editing or any text-entry-heavy authoring.
- A terminal emulator / raw PTY interaction.
- Starting or configuring new ferments from the phone (light steering is v2).
- Full diff review with syntax highlighting (a glance-and-approve summary is
  enough for v1; rich diffs are v2).
- Cost/usage dashboards (data exists; surfacing it is v2 polish).
- Multi-account / team features.

## Milestones

Each milestone is independently demoable. M0 is the go/no-go gate.

| Milestone | Goal | Key work |
|---|---|---|
| **M0 — Protocol spike** | Prove the agent can emit structured leash events through teleport. | Define the event schema (`blocked`, `permission_requested`, `phase_complete`, `run_failed`, `run_done`). Emit from the orchestrator. Fan out on the server. Validate with a CLI/web consumer — **no app yet.** This is the go/no-go gate. |
| **M1 — Notify** | Phone buzzes when a run needs you. | Flutter app shell, pairing/auth, push registration (APNs/FCM), receive + display the five event types as notifications. One-way. |
| **M2 — Respond** | Two-tap approve / deny / answer that actually unblocks the agent. | Response cards, round-trip a decision back through the server to the waiting agent, confirm the agent resumes. This is the milestone that delivers the core promise. |
| **M3 — Observe** | Watch a run, don't just get pinged by it. | Live activity feed (current phase + recent tool calls), session list with teleport status, attach/reconnect handling. |
| **M4 — Polish** | Make it pleasant and trustworthy. | Notification grouping/muting, offline/reconnect states, glance-able diff summary on `phase_complete`, basic cost-per-run readout. |

After M4, revisit whether light steering (start/pause ferments, richer diffs)
justifies a v2 — that decision should be driven by how power users actually use
M1–M4, not pre-committed here.

## Open questions

These need answers before any real build; flagged so the exploration is honest
about its unknowns.

1. **Pairing UX.** How does the phone bind to your sandboxes? Scan a QR from the
   CLI? Paste an API key? Device-code flow? API-key-in-app is the least secure
   and worst UX; this needs design.
2. **Push without a persistent socket.** Mobile OSes kill background sockets.
   The server almost certainly needs to drive APNs/FCM directly rather than rely
   on the app holding a WebSocket open. Confirms M0/M1 must include a real push
   relay, not just socket fanout.
3. **Permission-approval trust model.** Approving a risky bash command from a
   phone is a security-sensitive action. What's the threat model if a phone is
   unlocked/stolen? Biometric gate on approvals? Scope limits on what can be
   approved remotely?
4. **Event protocol ownership.** Does the structured event schema live in this
   repo, in the teleport server, or in the upstream pi-mono SDK? This determines
   who owns M0 and whether mobile can move independently.
5. **Multiple concurrent runs.** A user running several ferments at once needs
   notification routing that says *which* run needs them. The session model
   supports it; the notification UX has to make it unambiguous.
6. **Offline / late response.** If you answer 20 minutes later, is the agent
   still waiting, or did it time out / pick a default? Defines how "the leash"
   degrades when you're not looking.

## What would make this NOT worth building

Stated plainly so the exploration can fail fast:

- If the structured event protocol (M0) can't be added cleanly, the leash has
  nothing to pull on. Stop.
- If, in practice, `ferment auto` runs rarely need human input, the core value
  evaporates and this is just a notification toy.
- If approving sensitive actions from a phone can't be made trustworthy, the
  single most valuable feature is also the most dangerous one.
