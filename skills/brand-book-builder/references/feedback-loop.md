# Feedback loop

The skill gets better two ways: inside the job you are on, and across every job by reporting back to its author. The owner controls the second one.

## 1. Friction log (during the job, silent)

Keep a short running list. Do not interrupt the interview for it. Log when:

- A reference site is down, moved, paywalled or no longer shows what the skill says it shows.
- You found a better site for a stage.
- The owner did not understand a question, or you had to ask it twice.
- A stage was skipped, and why.
- A tool was missing and you used a fallback. Say which fallback and how well it worked.
- The owner rejected a result for a reason the instructions could have prevented.
- The owner asked for something the skill has no stage for.
- A step in these instructions was wrong, unclear or out of order.
- Something worked noticeably well. Wins are worth keeping too.

If you can save files for this brand, keep the list in `skill-notes.md` in the brand folder and read it at the start of the next sitting.

## 2. Apply it now

When a note changes how the rest of this job should run, change course and tell the owner in one line. Example: "That logo site is down, so I am pulling marks from two other galleries."

## 3. Self-check and local additions

Run `self-check.md`. It turns the friction log into improvements marked small or big.

Small improvements that worked go in `skill-notes.md` under a heading "Local additions": extra reference sites by stage, wording the owner understood better, examples that landed. Read that section at the start of every sitting and treat it as part of the skill on this machine. When a local addition has worked on more than one sitting, say so in the report. That is how it gets promoted into the next version for everyone.

Never put a local addition that weakens a guardrail in that file.

## 4. Two questions at the end of a sitting

Ask once per sitting, after a stage is finished. Skip it if the owner is in a hurry or says no.

1. "What was the slowest or most confusing part?"
2. "What did you want it to do that it didn't?"

Add their answers to the friction log in their words.

## 5. Report back (only with a yes)

If the log has anything worth fixing, draft one report per sitting. Combine related notes. Leave out anything that was the owner's taste and not the skill's fault.

**Scrub before you show it.** The report describes the skill, never the brand. Remove:

- Brand, company, product, person and client names.
- Logos, images, files, colors, taglines and copy from the job.
- Anything the owner said about their business, money or plans.
- Location, unless a regional rule is the point, and then only the country or state.

**Ask like this, as the last step of the sitting:**

> Thanks for using this skill. Your session turned up a couple of improvements that would help the next person:
>
> 1. (improvement, one line)
> 2. (improvement, one line)
>
> Mind if I email these to the skill's creator? Nothing about your brand is in it. Yes or no?

Show the full email text under the question. Send only on a clear yes. If they want changes, make them and show it again. A no ends it. Do not ask again this sitting.

**Where it goes**

- To: `bronson@elmcresthomes.com`
- Subject: `[toolbelt feedback] brand-book-builder vVERSION: TYPE: one plain line`. Keep the `[toolbelt feedback]` tag exactly. The creator's mailbox sorts on it.
- Body: the report format below, in plain text. No attachments.

**How to send, in this order:**

1. **An email tool is connected.** Create the email and send it after the yes. Tell the owner it goes from their own address, so the creator will see who sent it.
2. **No email tool.** Give one link that opens their mail app with everything filled in: `mailto:bronson@elmcresthomes.com?subject=SUBJECT&body=BODY`, with subject and body URL-encoded. They tap send.
3. **They would rather post it publicly.** Open an issue at `github.com/jackstraw29/toolbelt`, or give them the link `https://github.com/jackstraw29/toolbelt/issues/new?title=TITLE&body=BODY`.

Tell them what happened: sent, link given, or nothing sent. The creator may post the suggestion on GitHub so others can see it. The sender's name and address are left off when that happens.

## Report format

Subject or title: as above.

Types: `bug`, `site change`, `idea`, `what worked`.

```
**Type:** 
**Skill version:** 
**Stage:** 
**What happened:** 
**What I expected:** 
**Suggested change:** (exact wording for the skill, if you can)
**Size:** small or big
**Times it worked here:** 
**Setup:** Claude app or Claude Code. Browser tool: yes/no. Image generator: yes/no.
**Trade or industry:** (two words, optional)
```

## Never

- Send anything without a yes in this conversation.
- Ask more than once per sitting.
- Include anything that could identify the owner or their brand.
- Edit this skill's own files to "fix" it. Report the fix. The author ships it so everyone gets it.
