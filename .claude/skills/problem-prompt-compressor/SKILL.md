---
name: problem-prompt-compressor
description: Explicitly invoked skill that takes a bug report, feature request, refactor need, or architectural problem — in any format (casual or structured) — and compresses it into a precise, actionable Claude prompt of ≤100 words. Use this skill when the user explicitly asks to "generate a Claude prompt", "compress this problem", "write a prompt for this issue", "break this down for Claude", or says things like "use the problem prompt skill" or "turn this into a Claude prompt". The output is ONLY the compressed prompt — no explanation, no preamble, no plan. Just the prompt itself, ready to paste into Claude Code or Claude chat.
---

# Problem Prompt Compressor

Converts messy, verbose, or vague problem descriptions into a tight ≤100-word prompt Claude can immediately act on.

## Your Job

When triggered, read the user's input — however it's formatted — and produce a single compressed prompt block. Nothing else.

## Input Handling

Accept any of:
- Casual text: "yo the login is broken when user has no email set"
- Structured: Title / Type / Context / Expected vs Actual
- Mix of both

Extract the essential signal:
1. **What** — the problem, bug, or feature
2. **Where** — file, module, service, or layer (if mentioned)
3. **Why it matters** — user impact or business reason (if inferable)
4. **Constraints** — tech stack, existing patterns, do-not-break zones (if mentioned)

Discard filler. Compress ruthlessly.

## Output Format

Output ONLY this block — no preamble, no explanation after:

```
[TASK TYPE: Bug Fix | Feature | Refactor | Design]
[SCOPE: file/module/service name if known]

<compressed prompt here — ≤100 words, imperative tone, specific and actionable>
```

## Prompt Writing Rules

- **Imperative voice**: Start with a verb — "Fix", "Implement", "Refactor", "Design"
- **Be specific**: Name files, functions, APIs, or flows if the user mentioned them
- **Include the constraint**: stack, existing pattern, or what must not break
- **No fluff**: No "please", no "I want you to", no "the goal is"
- **Hard limit**: ≤100 words for the prompt body (not counting the tag lines)

## Examples

### Input (casual)
> the voice bot drops call mid-session when livekit reconnects, only happens on asterisk side, openai realtime stays connected

### Output
```
[TASK TYPE: Bug Fix]
[SCOPE: LiveKit ↔ Asterisk ARI bridge]

Fix call drop on LiveKit reconnect events in the Asterisk ARI bridge. OpenAI Realtime session stays alive but Asterisk-side call terminates. Investigate reconnect event handling in the LiveKit agent — ensure ARI call state is preserved or re-attached on WebSocket reconnect. Do not restart the OpenAI session. Log reconnect lifecycle. Reference existing ARI bridge session management code.
```

---

### Input (structured)
> Title: Add retry logic to campaign dialer
> Type: Feature
> Context: Kafka consumer triggers outbound calls via Asterisk. If call fails (busy/no answer), we need up to 3 retries with 5-min delay.
> Stack: Node.js, Kafka, Redis, Asterisk ARI

### Output
```
[TASK TYPE: Feature]
[SCOPE: Campaign dialer — Kafka consumer / Asterisk ARI]

Implement retry logic for failed outbound calls in the Kafka campaign consumer. On busy or no-answer, schedule up to 3 retries with 5-minute delay using Redis TTL keys to track attempt count per call. Integrate with existing Asterisk ARI call initiation flow. Do not retry on user-rejected or DND-flagged numbers. Stack: Node.js, Kafka, Redis, Asterisk ARI.
```

---

## Edge Cases

- **Too vague** (no scope, no detail): Ask ONE clarifying question — "What's the affected service or file?" — then generate the prompt.
- **Already well-structured**: Compress directly, don't ask questions.
- **Multiple problems in one input**: Pick the primary one, note "Additional issues detected — generate separate prompts?" at the end.
- **Word count over 100**: Cut context first, keep the action and constraint.