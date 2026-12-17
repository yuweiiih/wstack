---
name: user-walkthrough
description: Before calling a change tested or ready to merge, pull what real users said about that part of the product (support tickets, interview notes, session replays) and walk through each report against the change. Use when asked to test, verify or sign off a change, a branch or a fix, or to confirm that a reported bug is fixed.
---

# Test from what users said

Before you call a change tested, picture what a real user would go through. Pull what users actually said about this area (tickets, interview notes, replays), walk through each report, then say which reports this change fixes, which it breaks, and who should be told.

## When this applies

You are about to say one of these:

- a change, a branch or a fix is tested, or is ready to merge or ship
- a reported bug is fixed, or a ticket can be closed

Run the project's own tests first, as you would anyway. This comes after them and does not replace them.

Skip this when no user could notice the change, such as a comment, a typo in the code or a rename that nothing outside the code can see. Say that you skipped it and why.

## Pull the reports

Name the part of the product the change touches in the words a user would use, such as "basket", "discount code" or "delivery charge". Users do not type the names the code uses.

Search for those words wherever the team keeps what users said. Use the tools that are already connected, and do not ask for new access.

- Support tickets, open and closed.
- Interview and research notes.
- Session replays and call recordings, where there are any.
- Bug reports from teammates that describe what a user did.

Keep every report that describes how someone uses this part, including the ones that are not complaints. A change can break a habit that nobody has complained about yet.

If you find more reports than you can walk through, say how many you found and which ones you chose.

## Walk through each one

Take the reports one at a time. Do not blend them into a typical user.

For each report:

- Write down what that person did, step by step, with their own numbers. That means their quantities, their codes, the order they did things in and what they did it on.
- Run those exact steps against the change, in a local or test environment. Execute them when you can. If you can only read the code, say so. Never replay a customer's steps against live data or a real account.
- Compare the result with what happened before the change.

## What to say

Sort the reports under four headings.

- Fixes. Reports this change resolves, including ones nobody asked you to fix. Name the ticket or the note.
- Breaks. Reports where the person can no longer do what they described. Give their steps and what happens now.
- Unchanged. Reports you walked through that behave as before, one line each.
- Not checked. Reports you found and could not run, and why.

Then say who should be told. That covers the person who reported something that is now fixed, the customer whose way of working is about to break, and whoever owns the ticket. Name them and stop there. Do not message anyone yourself.

Name a customer only in your reply to the user. In anything other people will read, such as a pull request, a commit or a ticket comment, describe the customer without the name.

A change that passes its tests and breaks one real report is not ready. Say so, and say what would make it ready.
