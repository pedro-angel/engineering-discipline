---
name: root-cause-before-fix
description: Use when something went wrong outside code (a missed or late event, a stale or wrong record, a skipped or repeated step, a failed handoff between agents or people), or when the user says the agent missed something or that something should not have happened; before proposing or promising any fix.
---

# Understand the Failure Before Fixing It

A process failure has several contributing causes, and the one within reach is rarely the only one. Before any fix, rebuild what happened from records, find where the operating model let it through, and only then propose fixes at that level. For a defect in code, use a code-debugging method such as `superpowers:systematic-debugging`.

## When to use

- A record, list, status or report was wrong or stale when someone read it.
- An event happened, and the agent or person who should have known did not.
- A routine skipped a step, ran a step twice, or ran on old data.
- The user reports a miss, or says "this should not happen" or "why did you not know".

Not for a slip the user only wants corrected, such as a typo: correct it and say so in one line.

## Red flags

- "The cause is obvious: I did not do X."
- "From now on I will…": a promise with no carrier. The next session does not remember it.
- "I will add a check" before knowing why the information was missing.
- Taking the blame instead of naming the mechanism.
- One cause only.
- The fix comes from a second-hand summary, not from the records.
- The fix would not have changed this timeline.

## The rule

1. **Repair the symptom only when it is cheap and reversible**, such as removing a stale item, and say that this is a repair, not the fix.
2. **Rebuild the timeline from records, not memory.** Each event gets a time, an actor and a source: a message, a log row, a commit, a tag, a telemetry event. Mark what is inferred.
3. **For each actor, state what it knew at each time**, and where the information that would have prevented the failure was at that moment.
4. **Compare with the operating model.** State what the written rules say should have happened, and the first point where reality diverged. When no rule covers the case, that is a finding.
5. **Name the contributing causes**, usually several: the trigger, the missing signal, the missing check, the state read from a copy instead of its source, the rule or pressure that pushed the other way.
6. **Propose fixes as options.** Each one names the cause it addresses and what it would have changed in this timeline. Keep the repair separate from the change to the model. A change to the model goes where the next session will read it (a rule, the instructions, a prompt, a check), never only into a promise.
7. **Reply in this order, one line per item:** what happened; each cause; each option with the cause it addresses; the recommendation and what needs the user's decision. The timeline and the evidence go into the written record, and the reply links to it.

## Example

The user asks: "Why is the tag push still on my to-do list? I pushed it at 06:30."

Records: the tag exists since 06:30. The to-do writer started at 06:34. At 06:44 the coordinator received a log row saying the tag was pushed and passed it to another thread unread. At 06:50 the list was published from the 06:34 snapshot. The written model says owners report events in the log. It does not say that the to-do writer checks each item against its source, or that the coordinator reads the rows it routes.

Reply: "Removed. The list was written from a 06:34 snapshot, and the 06:44 note saying you had pushed the tag was passed on unread. Causes: items are not checked against their source (the tag itself) before publishing, and routed notes are not read. Options: (1) the writer checks each item against its source just before publishing; (2) the coordinator reads each routed note and updates the list. I recommend both. They change the writer's prompt and the coordinator's instructions. Shall I draft them?"

## Enforcement

A machine cannot judge whether an analysis went deep enough. What it can check is the trail: the analysis is written where decisions are recorded, every timeline entry cites a source, and each adopted fix names the cause it addresses. A hook that checks replies can also test that a reply proposing a fix for a reported failure states its causes.

## Related

- [evidence-over-deference](../evidence-over-deference/SKILL.md)
- [measured-claims-over-overclaiming](../measured-claims-over-overclaiming/SKILL.md)
