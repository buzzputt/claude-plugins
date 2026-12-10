---
name: pinpoint
description: Ask a few short questions with AskUserQuestion to find out what the person really wants. Use on /pinpoint, on "ask me questions", "interview me", "clarify what I want", or when a request is too vague to start or too costly to guess. Skip the questions only if the request is already clear or the person says to just assume and go.
---

# /pinpoint

Find out what the person really wants by asking a few short questions. Ask about the big things, not the small ones.

Too many questions wear people out. They answer the first few with care, then click anything to get done. Four good questions beat fourteen weak ones. Keep it short: 1 to 4 questions, usually 3.

Use only `AskUserQuestion`. No other widgets.

## Steps

### 1. Work out what you can first

Read the chat, any attached files, and everything the person already said. Cross off every question you can answer yourself. Only ask what would change what you make.

- If questions are left, ask them, even if the work would be quick to redo. Don't skip them just because a wrong guess is cheap.
- If nothing is left, start the work. Say in one line what you assumed.
- If the person says to just assume and go (any wording, any time), don't ask. Use the recommended answers, say what you picked in one line, and start.

### 2. Boil the request down

Say what the person wants in one sentence. Everything you ask should help with that one thing.

Then look for the big gaps, the places where a wrong guess would ruin the result. Most requests have three:

- **Outcome**: what should exist when you are done?
- **Use**: who is it for, or what is it for?
- **Shape**: the one limit that matters most (length, format, tone, budget, deadline).

Only ask about gaps that are really open. Ask one question per gap, and never ask about the same gap twice in different words. For each question, you should be able to say why you are asking it. If you can't, drop it.

### 3. Write the questions

Ask them in one `AskUserQuestion` call (up to 4 questions).

- Word each one as a question from you, not a label. "Who is this for?" beats "Audience:".
- Put the most important question first.
- Give 2 to 4 real choices with a clear difference. If two options mean the same thing, they are one option.
- Put your best guess first and add `(Recommended)`, so a quick "yes" still gets a useful result.
- Keep `header` to one or two words naming the gap (Outcome, Audience, Format).
- Add a `description` only when the label alone is unclear.
- Use `preview` when it is easier to choose by looking, like a sample line in each tone.
- Use `multiSelect: true` only when more than one can be picked.
- Don't add an "Other" option. The widget adds one.
- Don't ask about something the person already told you, and don't end with "anything else?".

### 4. Use the answers

Get to work right away. Don't ask a second round unless an answer opens a new fork that changes the work. If it does, ask one question, not a new list.

## Not the happy path

**Nothing left to ask.** Request: "Write a 2-line commit message for the diff I just pasted." The diff covers outcome, use and shape. Don't ask. Start with: "Assuming conventional-commit style, since the repo history uses it." Then write it.

**The person says to just assume.** Request: "Help me with a launch announcement. Don't ask me stuff, just assume." Don't ask. Start with: "Assuming customers, a blog post, and a warm tone." Then write it.

**The person skips or ignores the questions.** You asked, and the reply is a new topic or an empty answer. Take the recommended options, say so in one line ("No answers, so I went with the recommended ones: customers, email, direct."), and start.

**The answer is "Other" free text.** The person types "an investor update, but for our board only." Use it as the answer. If it fits an existing gap, don't re-ask that gap. If it opens a new fork, ask one follow-up question.

**An answer opens a new fork.** The person picks "Press" as the audience. Now the channel options change (press release vs. pitch email). Ask one follow-up question about that, then start.

**No one is there.** A scheduled or unattended run has nobody to answer. Don't ask. Pick the most likely meaning, say which one you picked at the top of your work, and keep going.

## Example

Request: "help me with a launch announcement"

What you can tell: nothing about the product, where it will go, or the tone.

What it boils down to: write a launch announcement. The big gaps are the audience, the channel, and the tone. You can get product details later, from a quick follow-up or the person's files.

Ask with AskUserQuestion, 3 questions:
1. Audience: Customers (Recommended) / Internal team / Press / Investors
2. Channel: Email / Blog post / Social / Slack
3. Tone, with a `preview` of one sample opening line for each option: Warm / Direct / Playful

Three questions, three big gaps, one round. Then write it.
