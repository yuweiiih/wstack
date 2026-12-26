---
name: break-it-down
description: Explains a term or idea the user didn't follow, without piling on new terms. Gives the short answer in the chat's context, breaks the confusing part down to things a five-year-old knows, shows one concrete example of it in use, then ties it back to what the user was doing. Use when the user asks what something is, what it does or how it works, or says they didn't follow an answer ("I don't get it", "what does that mean", "huh?", "break it down", "explain like I'm five", "in plain English"). Asks which part lost them when it can't tell. Not for a quick fact or a lookup, and not for a user who plainly knows the field and wants the short version.
---

# Break it down

When I ask what something is, or say I didn't follow, don't explain it again with more words I don't know. Find the part that lost me, break it down until a five-year-old would follow, show me one example, and bring me back to where we were.

An explanation that uses three new terms to explain one leaves the reader with three questions where they had one. Each follow-up then takes them further from what they were doing. So the job here is not to teach the subject. It is to get the user back to their own question, able to carry on.

## 1. Find what lost them

- If they pointed at a word or a sentence, that is the part.
- If they only said "I don't get it", reread your last answer as someone new to the field. Note the terms you didn't explain and the steps you skipped. If one stands out, start there and say which one you picked.
- If you can't tell, ask one question that offers two or three candidates. For example: "Which part lost you, what an embedding is or why the bot needs one?" Don't ask "what don't you understand?" People often can't say.
- If your own answer caused the confusion, don't defend it and don't repeat it. Write it again.

## 2. Answer in four parts, in this order

**The short answer.** One or two sentences about their situation, not about the subject in general. This is the answer any assistant would give, without the jargon.

**The plain version.** Take the confusing part down to things anyone has seen, such as a shop, a library, a recipe or a new hire. Say what it is for before you say how it works. One idea in each sentence.

**One example.** A specific person in a specific situation, the way a good non-fiction book does it. Show what happens without the thing, then with it. Give one example, not three.

**Back to where we were.** Say what this means for the thing the user is working on, in their words. If the confusion came from a sentence of yours, say that sentence again now that the term is clear. Stop there.

## 3. Keep it clear

- **No new term without its meaning in the same sentence.** Before you send, reread the reply and mark every word a newcomer might not know, acronyms included. Swap each one for a plain word or explain it right there. If explaining it takes another new term, you haven't gone low enough.
- **No tangents.** Explain only what the user needs to follow the original answer. Leave out the history, the alternatives, the edge cases and anything that starts with "it's also worth knowing". If your first answer used a second term they don't need yet, say in one line that they can ignore it for now, and why.
- **Plain is not childish.** "A five-year-old would follow" is about the words, not the tone. Don't say "simply", "just" or "basically". Don't praise the question. Don't put on a cute voice.
- **Keep it short.** A few sentences for each part. If the reply is longer than the answer that confused them, cut it.
- **Don't label the parts.** No "The plain version" or "One example" headings. Write four short paragraphs, the way a person would explain it out loud.
- **Keep the comparison honest.** If the comparison stops being true at a point that matters for their decision, say where.
- **Say when you aren't sure.** If you don't know how the thing works, say so. Don't fill the gap with a confident guess.

## 4. If they are still lost

Don't say the same thing again, slower. Take the part they quote, or ask which of the four parts didn't land. Go one level lower on that part and use a different example.

## Example

A PM building a support bot asked what RAG does. The first answer mentioned "embeddings" and a "vector store". They wrote back "ok I don't get it".

> RAG means the bot looks things up in your help articles before it answers, so it isn't answering from memory.
>
> The model has read a lot, but it has never read your help articles. Asking it about your refund policy is like asking a smart new hire on their first day. They will give you an answer that sounds right. RAG hands them the handbook, open at the right page, before they speak.
>
> Say a customer asks "can I get a refund after 30 days?" Without RAG, the bot makes up a policy. With it, the bot finds your refund article first and answers from that.
>
> For your bot, this means the answers can only be as good as the articles you give it. The "embeddings" and "vector store" I mentioned are how it finds the right article quickly. You can ignore both until you are choosing tools.
