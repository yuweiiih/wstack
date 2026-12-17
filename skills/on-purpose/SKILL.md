---
name: on-purpose
description: Before changing existing behaviour, calling it a bug, telling a customer it is broken, or flagging a teammate's choice in a review, look for the recorded decision behind it, and ask before acting when there is none. Use when asked to fix or change something that works as written, or when something looks wrong but is not plainly broken.
---

# Ask before you change it

When you're asked to change something that's already there and you can find no record of why, ask before you change it, not after.

## When this applies

You are about to do one of these to behaviour that already exists and works as written:

- change, restyle or remove it, including when someone has asked you to fix it
- report it as a bug or a problem
- tell a customer it is broken or will be fixed
- flag it as wrong in a review of someone's pull request

A request to fix it tells you someone dislikes the behaviour. It does not tell you why the behaviour is there.

Skip this for anything plainly broken, such as a crash, lost data or a typo. Nobody decided those. Fix them.

## Look for the record

Search for the thing by the name the team uses for it. Use the tools that are already connected, and do not ask for new access.

- The code around it, and the commit and pull request that introduced it.
- Tickets and documents in the team's tracker.
- Team chat.
- Meeting notes.

Search each place once. Stop when you have a clear answer. If two records disagree, see the last section.

## If you find no record

Hold that one action. Do not make the change, tell the customer it is a bug, promise a fix, or post the review comment.

Making the change and then telling the person to check with the author before it ships is asking after. The diff already exists by then, and a test you added for the new behaviour fails if anyone restores the old one.

Ask first. Your message says:

- what the behaviour is, with the file and line
- who added it and when, if the history shows that
- each place you looked and found nothing
- the question, which is whether this is deliberate
- what you will do on each answer, so that one reply is enough

Then carry on with the rest of the task. Only the unexplained item waits.

How the code looks is not evidence either way. A line that looks deliberate and has no record still gets the question.

When the answer comes back, offer to write the reason down where the next person will find it, such as a comment on the line or the team's decisions file. Then nobody has to ask again.

## If you find a record

- It was decided on purpose. Leave it alone and cite the record. If the task still asks for the change, say that it reverses a decision and name who made it.
- It was reported as a mistake, or nobody intended it. Carry on.
- The records disagree, or the decision is old and the situation has changed. Show both sides and ask which to follow.
