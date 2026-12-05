---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user until you reach a shared understanding of the requested plan, decision, or idea. Map this as a **design tree**: every material decision branches into the decisions that hang off it. Keep the tree within the user's scope; routine edits with no material unknowns do not need a full interview.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. When the host supports multi-question rounds, ask the frontier together, numbering each question and giving your recommended answer. If the host limits questions per turn, ask within that limit and carry the rest forward. Then wait for the user's answers before the next round.

For text-based rounds, use the following format when compatible with the host's interaction rules:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. Look up available filesystem, tool, and documentation evidence before asking. Delegate a bounded lookup only when sub-agents are available and the user or applicable project instructions explicitly authorize delegation; otherwise do it locally. Report inaccessible evidence as unknown rather than inventing it. The _decisions_ are the user's: put each material unresolved choice to them and wait.

The session is done when no material decision in the agreed scope remains unresolved. Summarize settled decisions and any explicitly deferred questions, then ask the user to confirm the shared understanding. That confirmation does not by itself authorize implementation, delegation, commits, publishing, or other external actions.
