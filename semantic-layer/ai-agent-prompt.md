# Prompt for your AI agent

**Give this to the AI agent at work, with the guide and diagrams** · [Contents](README.md)

The agent reads the material, looks at the work already done, asks what it needs, then writes the plan and checklist.

## The prompt

```text
Help me turn a guide into a work plan for our own project. Take these steps in order.

1. READ THE MATERIAL. The guide, "Semantic layer and metadata context layer", has 13 pages
and 15 diagrams. I may send screenshots out of order. Sort them by number: "3.2" is guide
page 3, section 2, and each diagram says "4 of 15". List anything missing or hard to read,
and ask me for the ones you need. Do not guess what they say. The businesses, tables and
figures in the guide are invented, so never treat them as facts about our work.

2. LOOK AT OUR WORK SO FAR. Go through what you can already see here: files, code, notes,
tickets and past chats. List what you checked and what you could not open. Split what you
learn into FOUND (say where) and ASSUMED (say why).

3. ASK BEFORE YOU PLAN. Ask me up to ten questions, only where the answer would change the
plan, most important first. Then stop and wait. Log what I can't answer as open questions.

4. WRITE THE PLAN, as one document in plain language:
a. Goal, and what is in and out of scope
b. Where we are now: found, assumed and still unknown
c. How we should work: the practices from the guide that fit us, with section numbers
d. Phases in order, starting small. For each one: result, owner, needs first, done when
e. Checklist of every task: [ ] task | owner | needs first | done when
f. Risks, open questions and decisions we need
Write "to confirm" for any owner or date you don't know. Never make one up.

Keep the plan, and anything about our work, inside our work systems. Do not put it on the
public page this guide came from.
```

## How to use it

1. Send the prompt first, then the screenshots. If the agent can open files, the two PDFs hold the same material. The guide PDF has 16 pages and no section numbers, so tell the agent that.
2. Answer its questions. It should stop and wait for you before it writes the plan.
3. Save the plan in your work systems. Nothing about your work belongs on this public page.
