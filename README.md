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

All seven work as soon as they're installed. You don't need to remember them or ask for them. Each one below says when it kicks in. The quoted line under each name is the moment the skill is for.

### on-purpose

> No. 1 is by design.

Ask your agent to fix something that looks wrong and it will, even when a teammate put it there on purpose and never wrote down why. In a test, the agent deleted a rule that had no written reason, wrote a test that locked in the new behaviour, and only then suggested checking with the person who added it.

With this skill the agent stops before it changes anything it can't find a reason for. It shows you what it found and where it looked, so you can answer in one line, and it gets on with the rest of the work while it waits. It does the same before it tells a customer that something is a fault.

*Kicks in on its own when you ask for a fix or a change, and when the agent is about to call something a bug.*

[Read the skill](skills/on-purpose/SKILL.md)

### one-thing

> Open up a separate chat to do this.

A chat that is doing five jobs does all of them worse. You know that, and you still type "also, can you" because a new chat means explaining everything again.

With this skill the agent notices when you've started a second job and writes the handoff for you. You get a prompt to paste into a new chat, with the goal, the files to read and what done looks like. It leaves you alone when you're only correcting it or moving to the next step.

*Kicks in on its own when you ask for a different job in the middle of a chat.*

[Read the skill](skills/one-thing/SKILL.md)

### user-walkthrough

> I picture what a user would go through.

"All tests pass" doesn't tell you whether your best customer can still do what she did yesterday. Your tickets and interview notes would tell you, and the agent often doesn't check the change against them unless you ask.

With this skill it does. Before it calls a change tested, it replays what real users reported against that change. You get a short list of who it helps, who it breaks and who to warn before it ships.

*Kicks in on its own when you ask the agent to test, verify or sign off a change.*

[Read the skill](skills/user-walkthrough/SKILL.md)

### team-map

> Who should review this?

You know which teammate catches every money mistake and which one does their best work from a clear brief. Your agent treats them as the same person, so it asks the wrong one, in the wrong way.

With this skill the agent asks you once who is good for what and keeps your answers in a file on your machine, outside every repo. The agent reads that file, so what you write there goes to your model provider like the rest of your chat. From then on it picks the right person and words the ask the way that person responds to. In anything other people can read, it writes who to ask for what and leaves out what you think of them. It is not perfect at that, so read a shared doc before you commit it.

*Kicks in on its own when the agent has to pick a reviewer or ask a teammate for something.*

[Read the skill](skills/team-map/SKILL.md)

### make-my-case

> I know how it works, but it's tricky to explain.

You have a point, and you know it. But the other person is louder, more senior or faster in English than you are, and your reply doesn't land. So you ask an AI, and it writes something four times longer than anything you'd type, in a voice that isn't yours. Now the thread is about who wrote your reply, not about your point.

With this skill the agent reads the thread first and tells you in private whether the other person has a point. Then it writes your reply the way you write, in your words and about as short as you'd keep it, using only facts from the thread or from you. You read it, change what you want and send it yourself. If you haven't shown it the thread, it asks for it before it writes anything.

*Kicks in on its own when you share a thread, an email or a comment and ask for help replying or pushing back.*

[Read the skill](skills/make-my-case/SKILL.md)

### first-principles

> Solutions to what?

You write "our free users never convert" in a plan and your agent builds on it. It doesn't ask whether you pulled that number yourself or heard it in a meeting. Plans rest on lines like that, and on what worked for another company. Thinking from first principles means starting from what you have seen yourself, but people starting out don't think of it right away.

With this skill the agent does it with you, in plain words. It sorts your reasons into what you saw yourself, what you copied from somewhere else and what you guessed. When it can't tell where a fact came from, it asks you. Then it rebuilds the plan from only what you've seen and names one cheap way to check the biggest guess. If your reasoning holds, it says so and stops.

*Kicks in on its own when you ask it to check your thinking, or when a decision of yours rests on what another company did, a trend or a benchmark.*

[Read the skill](skills/first-principles/SKILL.md)

### break-it-down

> Okay, but now I'm more confused.

You ask your agent what RAG does and it tells you. But the answer has two words you don't know, so you ask about those, and that answer has three more. You end up further from your question than when you started, when it could have explained it clearly the first time.

With this skill the agent finds the part that lost you, and asks if it can't tell. It breaks that part down until a five-year-old would follow, gives one example of it in use the way a good non-fiction book would, and then brings it back to what you were working on. It doesn't use a new term without explaining it, and it doesn't go off on a tangent.

*Kicks in on its own when you ask what something is or how it works, or say you didn't follow an answer.*

[Read the skill](skills/break-it-down/SKILL.md)

## License

MIT. See [LICENSE](LICENSE).
