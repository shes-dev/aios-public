# Two slots, one stream, two columns (proposed)

A proposed, optional way to run AIOS with several agents at once without making the Human follow several chats.

![Two Executor slots and the coordinator chat write into one log stream; the roadmap's first panel shows it as two columns, Need to do and Need to know](../docs/diagrams/two-slots-two-columns.svg)

## The problem

With two Executors working in parallel and an Architect chatting with the Human, the Human ends up reading three running conversations to find the one question that needs them. Facts and asks get lost in chat, and nobody can say later what the Human was told.

## The shape

1. **Two Executor slots.** Each slot works one `Active` task from QMD. When its task waits (CI, a deploy, the Human), it reviews the other slot's finished task instead of sitting idle, so every task gets its `.review.md` from the slot that did not write it.
2. **One coordinator chat.** The Human talks to one Architect session only. The Architect writes prompts, owns QMD, nudges idle slots and runs any watches (a mailbox, a sheet).
3. **One log stream.** Every slot and the coordinator chat append to the same append-only log in the builder repository, one line per step, in time order: `<UTC time> <writer> <task or topic> <text>`. A line can carry a card:
   - `ntd`, **Need to do**: an action the Human must take now, written as `what the Human does | why`.
   - `ntk`, **Need to know**: a fact, result or risk, written as `what | why it matters`.
4. **Two columns.** A reader turns the stream into the roadmap. Its first panel, above everything else, is two columns side by side: **Need to do** on the left, **Need to know** on the right. The Human reads only these two columns.

## Example: a pizza ordering site

The Human wants an online ordering site for a pizzeria. The Architect queues `0011 checkout` and `0012 menu page`.

```text
09:02  slot1  0012  menu page tests 3/5, failed 0
09:03  slot2  0011  review 0011 checkout: PASS
09:04  c      chat  ntk Checkout is live | customers can pay online
09:05  slot1  0012  ntd Type yes in Slot 1's thread | the menu goes live
```

Slot 1 builds the menu while Slot 2 reviews the other slot's finished work. The Human opens the roadmap and sees one red card under **Need to do** ("type yes in Slot 1's thread") and one blue card under **Need to know** ("Checkout is live"). They type yes in Slot 1's thread, the card disappears, and nothing else asked for their attention.

## Rules

- **A card is the only way to ask or tell the Human.** A question without a Need to do card hasn't been asked; a fact without a Need to know card hasn't been told. The chat may repeat a card, never carry it alone.
- **Need to do holds only what is due now.** A future step stays in its QMD row. A card goes away in the same turn the answer arrives.
- **Need to know stays until read.** One plain sentence per item, about the effect, not the mechanics.
- **A card is not an approval.** The Human answers by typing in the thread of the session that acts; the card says where.
- **Nobody paraphrases a slot.** Progress reaches the Human only through the stream and what the reader draws from it.
- **The stream is in Git, so it holds no private text:** no email bodies, addresses, names, passwords or keys.

## Why it helps

- The Human answers one question at a glance: *do I need to do or know anything now?*
- Several agents can run in parallel while the Human's attention stays on one page.
- The stream is a durable record of what each agent did and what the Human was told, in line with AIOS's rule that state lives in Git, not in chat.

This sits on top of the core loop in [WORKFLOW.md](WORKFLOW.md) and changes none of it: prompts, responses, reviews and QMD work as before.
