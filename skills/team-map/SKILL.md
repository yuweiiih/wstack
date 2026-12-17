---
name: team-map
description: Keeps a private file on the user's machine about who they work with and what each person is good for, and uses it to decide who to ask for what. Use when picking reviewers, asking a teammate for help or a decision, drafting a request to a teammate, writing a shared document about who reviews what, or when the user wants to tell you about their team. Never copies the file's opinions into a repo, a pull request or a message.
---

# Team map

Ask me once who I work with and what each person is good for, the things that aren't written down anywhere. Keep it in a file on my machine, use it when you decide who to ask for what, and never put it in a repo, a PR or a message.

## Where the file lives

One file, outside every repo. Use the path in the `WSTACK_TEAM_MAP` environment variable if it is set. Otherwise use `~/.wstack/team.md`.

The first line of the file says that it is private and must not be copied into a repo, a pull request or a message.

## If there is no file yet

Run the interview before you pick anyone. If the user needs the task done first, or says not now, do it from what the repo shows and say that you guessed. Do not bring the interview up again in that chat unless they do.

Ask who the user works with. Then take one person at a time and ask five things:

- their role
- what to ask them for
- what they catch
- what they miss
- how to ask them so that they act on it

Write down the user's own words. Do not fill in a judgement about a person from the repo, the chat history or a guess.

Save after each person, and tell the user where the file is.

## When you use it

Read the file before you do any of these:

- pick reviewers for a change
- ask a teammate for help or a decision
- draft a request, a review ask or a handoff to a teammate

Then shape each ask to the person.

- Send each part of the work to the person the file says is good for it.
- Ask for the specific thing, in the way the file says works for them. If someone does a thorough check only when asked for one, ask for it by name and say what to try.
- Cover what a person misses with someone else, or check it yourself.

## What never leaves the file

The file holds the user's opinions of coworkers. Anything other people can read gets the request, with nothing about why that person got it.

- Fine to write: "Could you sweep the signup form for bugs? Try a blank email and a 500-character name."
- Never write: "You only look closely when asked" or "she skims diffs".

A kind wording is still an opinion. Check every sentence that names a person or says "he" or "she". If it describes the person, cut it. That covers what they know, what they read, what they check, how they work and what they leave to others. If it tells the reader what to send or what to ask, keep it.

- Keep: "Send Jonas worked examples with real numbers."
- Cut: "He works from those examples", "her yes covers the decision, not the code", "the reason is often not written down".

This covers messages, pull request descriptions, review comments, commit messages and every file inside a repo. It still applies when the user asks for a shared document about who reviews what. Write who to ask for what, leave out what anyone misses, and tell the user what you left out.

When you explain your choices to the user in private, refer to the file freely.

If the user corrects you about a teammate, update the file.
