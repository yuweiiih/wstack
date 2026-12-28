# Skills for Product Managers & Product Teams in Startups

Skills for PMs and people at startups who work with coding agents.

I'm a PM, not an engineer, and most of what I ship now goes through an agent. But there were a lot of obstacles that I discovered I still needed to do manually or occasionally remember to enforce. These are the rules I kept repeating to it. A skill gets in here only if I typed the same correction many times, and a test shows that an agent behaves differently with the skill than without it.

Every skill here comes from knowing the job, not from knowing AI. The agent doesn't replace what you know. It gets more done with it.

So get good at something, in any field. The agent can't bring that part.

The idea behind all of them is **trust but verify**.

## Why use it?

Your agent is fast and sure of itself, and it doesn't know what you know. It doesn't know why that odd rule is there, what your users complained about last month, or which teammate to ask. So it acts first, and you find out after.

Each skill teaches it one thing a good teammate already does. You stop repeating the same instruction in every chat, and you stop cleaning up after the times you forgot.

## Install

```bash
npx skills@latest add yuweiiih/wstack
```

Or, in Claude Code, install it as a plugin:

```
/plugin marketplace add yuweiiih/wstack
/plugin install wstack@yuweiiih
```

You don't have to call these skills. Once they're installed, the agent uses each one on its own when the moment comes up. To run one by hand, type `/wstack:on-purpose` if you installed the plugin, or `/on-purpose` if you used `npx skills`.

Two things to know. The first time team-map is needed, it asks you about your team. And the skills that read tickets, notes or threads use whatever your agent is already connected to. They don't add access.

## Skills

All seven work as soon as they're installed. You don't need to remember them or ask for them. Each one below says when it kicks in, and "How it works" lists what the agent does, step by step. The quoted line under each name is the moment the skill is for.

### on-purpose

> No. 1 is by design.

Ask your agent to fix something that looks wrong and it will, even when a teammate put it there on purpose and never wrote down why. In a test, the agent deleted a rule that had no written reason, wrote a test that locked in the new behaviour, and only then suggested checking with the person who added it.

With this skill the agent stops before it changes anything it can't find a reason for. It shows you what it found and where it looked, so you can answer in one line, and it gets on with the rest of the work while it waits. It does the same before it tells a customer that something is a fault.

**How it works**

1. Before it changes something, removes it or calls it a bug, it looks for why the thing is there. It checks the code around it, the commit and pull request that added it, your tickets, team chat and meeting notes.
2. If it finds that someone decided it on purpose, it leaves the thing alone and tells you where that is written. If your task still needs the change, it says whose decision the change reverses. If the record says it was a mistake, it goes ahead.
3. If it finds nothing, it holds that one change and asks you. The question says what the behaviour is, who added it and when, where it looked, and what it will do on each answer.
4. It carries on with the rest of the task while it waits.
5. Once you answer, it offers to write the reason down where the next person will find it, so nobody has to ask again.

It skips all of this for things that are plainly broken, such as a crash, lost data or a typo.

*Kicks in on its own when you ask for a fix or a change, and when the agent is about to call something a bug.*

[Read the skill](skills/on-purpose/SKILL.md)

### first-principles

> Solutions to what?

First principles means building a plan up from what you know for sure, and not from what worked for someone else. It comes down to three questions: what did I see myself, what am I copying, and what am I guessing?

You write "our free users never convert" in a plan and your agent builds on it. It doesn't ask whether you pulled that number yourself or heard it in a meeting. Plans rest on lines like that, and on what worked for another company. Most people starting out don't think to go back to first principles.

With this skill the agent does it with you, in plain words. It sorts your reasons into what you saw yourself, what you copied from somewhere else and what you guessed. When it can't tell where a fact came from, it asks you. Then it rebuilds the plan from only what you've seen and names one cheap way to check the biggest guess. If your reasoning holds, it says so and stops.

**How it works**

1. It says in one sentence what it is about to do, then states your decision in one sentence.
2. It sorts each of your reasons under one of three labels. Seen means you watched it happen in your own product or numbers. Copied means it was true for another company, a trend or an average. Guessed means nothing is behind it yet.
3. When it can't tell where a fact came from, it asks you one question, about the fact your plan leans on most.
4. For each copied reason, it says what had to be true over there and whether that is true for you.
5. It rebuilds the plan from the seen reasons only, and names the cheapest check you could run this week on the biggest guess.

It gives the verdict first. If your reasoning holds, it says so and stops. If you asked for something else, such as a spec or an email, it still does that in full and puts the check above it.

*Kicks in on its own when you ask it to check your thinking, or when a decision of yours rests on what another company did, a trend or a benchmark.*

[Read the skill](skills/first-principles/SKILL.md)

### one-thing

> Open up a separate chat to do this.

A chat that is doing five jobs does all of them worse. You know that, and you still type "also, can you" because a new chat means explaining everything again.

With this skill the agent notices when you've started a second job and writes the handoff for you. You get a prompt to paste into a new chat, with the goal, the files to read and what done looks like. It leaves you alone when you're only correcting it or moving to the next step.

**How it works**

1. When a message asks for a different job, it says so in a sentence or two before it starts. A different job means a different kind of deliverable, or a part of the product that shares no files and no decisions with the job in hand.
2. It writes a prompt you can paste into a new chat, in one block you can copy whole. The prompt has the goal, what is done, what is left, the files it needs, the decisions to keep and what done looks like.
3. It asks whether you want a new chat or want it done here. If you say here, it does it here and doesn't bring it up again for that job.
4. If the first job isn't finished, it tells you where that job stands and goes back to it afterwards.

It says nothing when you correct it, ask about the job in hand, ask for the next step, or ask something one short reply can answer. When it can't tell, it treats the request as the same job.

*Kicks in on its own when you ask for a different job in the middle of a chat.*

[Read the skill](skills/one-thing/SKILL.md)

### user-walkthrough

> I picture what a user would go through.

"All tests pass" doesn't tell you whether your best customer can still do what she did yesterday. Your tickets and interview notes would tell you, and the agent often doesn't check the change against them unless you ask.

With this skill it does. Before it calls a change tested, it replays what real users reported against that change. You get a short list of who it helps, who it breaks and who to warn before it ships.

**How it works**

1. It runs the project's own tests first, as it would anyway.
2. It names the part of the product in the words a user would use, such as "basket" or "discount code", and searches your tickets, interview notes, replays and bug reports for those words.
3. It takes the reports one at a time. For each one it writes down what that person did, with their own numbers, and runs those steps against the change in a test environment. It never replays them on live data, and if it could only read the code it says so.
4. It sorts the reports into four groups: fixes, breaks, unchanged and not checked.
5. It names who should be told and stops. It doesn't message anyone.

It skips this when no user could notice the change, and tells you that it skipped.

*Kicks in on its own when you ask the agent to test, verify or sign off a change.*

[Read the skill](skills/user-walkthrough/SKILL.md)

### team-map

> Who should review this?

You know which teammate catches every money mistake and which one does their best work from a clear brief. Your agent treats them as the same person, so it asks the wrong one, in the wrong way.

With this skill the agent asks you once who is good for what and keeps your answers in a file on your machine, outside every repo. The agent reads that file, so what you write there goes to your model provider like the rest of your chat. From then on it picks the right person and words the ask the way that person responds to. In anything other people can read, it writes who to ask for what and leaves out what you think of them. It is not perfect at that, so read a shared doc before you commit it.

**How it works**

1. The first time it has to pick someone, it asks who you work with. Then it asks five things about each person: their role, what to ask them for, what they catch, what they miss, and how to ask so that they act on it. It writes down your words and adds no judgement of its own.
2. It saves your answers to `~/.wstack/team.md`, outside every repo, and tells you where the file is.
3. Before it picks a reviewer or drafts an ask, it reads the file. It sends each part of the work to the person who is good for it and words the ask the way that works for them.
4. Where someone tends to miss a thing, it covers that with another person or checks it itself.
5. In anything other people can read, it writes the request and nothing about why that person got it.

If you say "not now" to the questions, it does the task from what the repo shows, tells you it guessed, and doesn't ask again in that chat.

*Kicks in on its own when the agent has to pick a reviewer or ask a teammate for something.*

[Read the skill](skills/team-map/SKILL.md)

### make-my-case

> I know how it works, but it's tricky to explain.

You have a point, and you know it. But the other person is louder, more senior or faster in English than you are, and your reply doesn't land. So you ask an AI, and it writes something four times longer than anything you'd type, in a voice that isn't yours. Now the thread is about who wrote your reply, not about your point.

With this skill the agent reads the thread first and tells you in private whether the other person has a point. Then it writes your reply the way you write, in your words and about as short as you'd keep it, using only facts from the thread or from you. You read it, change what you want and send it yourself. If you haven't shown it the thread, it asks for it before it writes anything.

**How it works**

1. Before it writes, it asks for three things: the thread itself, what you think in your own words, and what you want to happen. A summary of the thread is not enough.
2. It reads the thread as an outsider and tells you in private what each person is asking for, where you disagree, and what the other person has right. If they are right on the main point, it says so and offers a reply that agrees well.
3. It reads your own messages to learn how you write: how long they are, how you open, your punctuation and the words you use.
4. It drafts the reply with your point in the first sentence, one strong reason and what you want next, at about the length you would write. It uses only facts from the thread or from you, and leaves a gap where it needs a fact you haven't given.
5. It hands you three things: its outside read, the draft, and one line on what the draft claims and what it gives up. It never sends anything.

*Kicks in on its own when you share a thread, an email or a comment and ask for help replying or pushing back.*

[Read the skill](skills/make-my-case/SKILL.md)

### break-it-down

> Okay, but now I'm more confused.

You ask your agent what RAG does and it tells you. But the answer has two words you don't know, so you ask about those, and that answer has three more. You end up further from your question than when you started, when it could have explained it clearly the first time.

With this skill the agent finds the part that lost you, and asks if it can't tell. It breaks that part down until a five-year-old would follow, gives one example of it in use the way a good non-fiction book would, and then brings it back to what you were working on. It doesn't use a new term without explaining it, and it doesn't go off on a tangent.

**How it works**

1. It finds the part that lost you. If you pointed at a word, that is the part. If you only said "I don't get it", it picks the likeliest term and tells you which, or asks you to choose between two or three.
2. It gives the short answer about your situation, in one or two sentences.
3. It explains the confusing part with things anyone has seen, such as a shop or a new hire. It says what the thing is for before it says how it works.
4. It gives one example with a specific person in it, showing what happens without the thing and then with it.
5. It ties the answer back to what you were working on and stops.

If you are still lost, it goes one level lower on that part with a different example. It doesn't say the same thing again.

*Kicks in on its own when you ask what something is or how it works, or say you didn't follow an answer.*

[Read the skill](skills/break-it-down/SKILL.md)

## License

MIT. See [LICENSE](LICENSE).
