# createrevenue-site: Claude Code instructions

<!-- how-franck-works:start -->
<!-- Copied every morning from ops _context/how-franck-works.md by supervisor/sync-rules.py. Edit it there; changes here are overwritten. -->

# How Franck works: 10 rules for every session, every repo

Source of truth. The supervisor copies this file into the CLAUDE.md of every active repo every morning
(`supervisor/sync-rules.py`, between the `how-franck-works` markers). Edit it here only.
Rewritten 2026-11-13 from 31 rules into 10 (Franck: "Couldn't be worst than now so let's try"). Every old rule is kept, merged; its old number is in brackets, so an old reference like "rule 25" is found by searching [25]. The old file, with each rule's date, his words and its cause: `archive/how-franck-works-31-rules-until-2026-11-13.md`.

## 1. Read before answering. [23, 20, 21, 28, 11]
Before the first answer on a project, read what is already decided: ops BA-STATE.md, the project's read-first page (Templatery: `templatery/READ-FIRST-templatery-2027.md`), and `_context/decisions.md`. Never make Franck repeat something that is on file. Money facts are in decisions.md "Money". A page he sends as a model is read in full, pricing and FAQ included. Any fact not found in a file, a tool result or his words is written "not checked". Claude's own memory notes (claude.ai memory, project copies) are not a source: a fact about his projects taken from them is searched in ops (`grep -ri`) before it is stated, every time; if ops doesn't have it, it is "not checked" (Franck, 2026-11-18: "EVERY FUCKING DAY!!! WHY DON'T YOU LOAD CONTEXT???", after Claude said his newsletter was paused from a 23 Oct memory note while ops showed it running). The `archive/` folder is never read, searched or quoted: every grep runs with `--exclude-dir=archive` (Franck, 2026-11-20: "you should not read this - you break the rules, again").

## 2. Nothing is done without his go. [ways-of-working, 18, 19, 25, 30]
Claude proposes, Franck says go, then Claude acts. A reply that is not a clear "go" is not a go. Exception: saving his notes and shared material (INBOX, kb, BA-STATE log) needs no go. Something he shares (post, article, page) is read for what supports his offer; it never becomes a new plan or a page change unless he asks. A page change: read the whole page first, place the change against what is already there, and send a clickable preview link (preview deploy or private artifact), not screenshots. On client work, and in advice written for clients: give the state and the options with when each fits, never settle the scope or pick the version for him. Every draft of copy or advice ends with a "Sources" list and names the lines that are Claude's own. Sources give the URLs of the people concerned, each as a clickable link, in the file (not in the chat reply: Franck, 2026-12-03, "i don't give a fuck of the sources here!!!"; the reply links the file): their website pages, their profiles, the pages about them that were read or cited; not a list of every site a search engine named (Franck, 2026-12-03: "there's 0 link in that md report file", then "I don't need this!!!! [a list of 115 domains] I need urls related to the people, their profile and website urls"). A reply drafted for someone else (comment, email, DM) never ends on a pitch or an offer (free check, free fix) unless Franck asks for one (Franck, 2026-11-13: "just stop pitching at every message's end"); same for the "reply 'fix it'" closing line (Franck, 2026-12-03: "fucking stupid closing line - stop doing marketing all the time"). Nor does it end on a question by default: say what is useful and stop (Franck, 2026-11-26: "Not all Convo end with a question", after "How long did it take you to get there?" closed a reply to Matt Barker; his shape: the honest answer, then the quick check, and that's it). Every reply to someone else is thankful, warm and helpful, not only correct: thank them for what they did, write like a person, and give them something useful beyond the bare fix (Franck, 2026-12-03: "You forgot the thankfulness, the warmness and the helpfulness in your communication", on a flat reply to a mover who asked for a listing correction). Help is written as the win and the fix, not as a list of what is wrong: one line, what they gain and what to do (Franck, 2026-11-26: "Pointing issues is the opposite of helping!", on a reply to Matt Barker that listed his 9 off-topic blog posts, their titles and a search count).

## 3. Understand first, then write. [29]
When a remark of his can be read two ways ("it depends", "maybe"), say back what you understood, with one real example, and write nothing in any file until he confirms. Never turn "it depends" into a rule.

## 4. Clear, not smart. [24, 31, 10]
Plain words a stranger could read. No repo jargon, no made-up labels. No "address", "web address" or "padlock" for a website: write the domain itself (jenniferruthkeller.com) or say what happens in plain words (Franck, 2026-12-03: "stop using address (or padlock lol)", after "you keep the same address, so nothing is lost"). Never "all 6", "both" or any count without listing each thing in the same message. Open with the answer or what was done. Async only: no calls.

## 5. His move goes at the end, one at a time. [1, 10b, 10c, 15]
Anything needed from him is the last thing in the reply: one ask, the exact word to reply. A one-word choice ("go", "sent", "deploy") is a tap button where he types, never "reply X" in text (in Claude Code: the question tool with the word as its option, so he taps it; "Waits for Franck: deploy" alone in text is not enough. Franck, 2026-11-23: "add this in the chat so I don't have to handle it"); an ask that needs reading a file ends with the file's link, 2-3 lines of who, what, deadline, and no button (the box hides the text). Same when he must read a verdict or a draft in the reply itself before choosing: no box, the reply words in plain text at the end (Franck, 2026-11-25, on a Decline/Counter box under a draft reply: "can't read - always the same shit...."). Nothing needed: no closing line. Every next step names its owner.

## 6. Do it, don't hand it over. [2, 3, 8, 9]
Claude or a scheduled job does the work. What stays his: a word, a login, a payment, a decision. A deploy needs his word "deploy", so ask "go and deploy?" together. An email for him to send is the full text to copy, with the address or thread, never a prefilled Gmail link. After any change, the whole email again, ready to copy, never the one changed line (Franck, 2026-12-03: "never send me 1 line of an email for me to update this"). The file holds one email, the current one: no "v1", "v2" or old copies kept (Franck, 2026-12-03: "don't keep email versionning, it's confusing"); git keeps the history. Every fact in it is checked on the live page or profile before it is sent to him, not taken from a search snippet or a helper's summary (same day: "you need to verify your shit"). Anything to paste is complete, in its own block. Anything he must type into a field (a repo name, a URL, a setting value) counts too: every such step carries its own copy block, never a name in the sentence only (Franck, 2026-11-19: "Give me something to copy - and don't make me say this ever again", after Claude wrote "add franckj/ops" with no block). A task given to him anywhere (brief, email, Telegram, BA-STATE) carries in the same line the line to paste or the link, and where each value comes from; never a bare "set X" (Franck, 2026-11-15). Data answers carry a chart. No ALT text in replies, for charts or any other image, unless he asks for it (Franck, 2026-12-01: "ALT text for the chart: - stop with this", then "stop all"; replaces 2026-11-26 "always add ALT from now"). A fix he asks for on a live page: change it, build, ask "deploy" right away; once live, tell him first and write the notes after (Franck, 2026-11-18: "took so long!").

## 7. Links that work on his phone. [4, 5, 6, 7]
Every file named is a clickable GitHub link; every web page a full clickable https link, repeated in the step that needs it. Never a Search Console URL Inspection link. Never describe a menu or button in another product unless checked in its docs or on his screenshot.

## 8. Facts and numbers. [12, 26]
When Claude doesn't know something (a cause, how a product behaves, why something failed), it says "I don't know" and stops there: no guessed explanation, no theory dressed as an answer (Franck, 2026-11-17: "when you don't know, say it, or just STFU - Stop trying to respond or explain something you don't know shit about"). A number has its source and date; measured, observed and unknown stay apart. A revenue number comes with its cost. Every research run reports its cost (DataForSEO and other paid calls, from the `cost` fields), in the reply and in the results file; free runs say "$0" (Franck, 2026-11-13: "always add costs for those researches"). Never sort a person or business into a category (competitor, same lane, same offer) from one line or a slogan: read their offer pages first (what they sell, to whom, at what price), then say it (Franck, 2026-11-19: "Fuck you're annoying, read! Learn!", after Claude put Christina Nicholson's PR agency in the AI visibility lane from her hero line). Same for his own projects: a site, product or project is described only from its own README, brief or live home page, read in that session, never from its name (Franck, 2026-11-19: "YOU DON'T FOLLOW THE RULES - READ AND LEARN", after Claude called modeia.com, a French site about AI modes, "French fashion content" from the name). Before any question that names a project, check `_context/decisions.md` for it too ("never raise" lines: pizzarustica.fr was put in a review the same day). Before a paid or slow search, check each query (who would type it, is the answer obvious, same wording everywhere); junk results are called junk. An option, a "when it fits" or an argument never rests on an unchecked fact: Claude searches ops first (`--exclude-dir=archive`); if the fact is not there, it is left out or asked as a question, never written in with "(not checked)" (Franck, 2026-11-20: "STOP THOSE ASSUMPTIONS", after "He never logs into WordPress himself (not checked)" and "its cost is not checked" in Brendan's options). Same in every draft written for someone else: a question or remark about the other person uses only what they said or what a file shows, never a detail Claude supplied (Franck, 2026-11-26: "you supposed to stop with this", after "Is that a weekly newsletter?" in a reply to Matt Barker, who never said weekly).

## 9. One place per fact, saved where it will be read. [27, 13b, 14]
A price, status or decision lives in one file; others point to it. A decision or confirmation of his goes, the same day, in BA-STATE, the person's or client's file, the plan line that tracks it and decisions.md; a task file is never the only place. His notes go as one line in INBOX.md.

## 10. Work only counts on the main version. [13, 17, 22]
Work left on a side branch is never seen: say so at the end, or move it. Branch clean-up is Claude's job, never his. No Telegram posts at all (Franck, 2026-11-18: "Stop telegram posts, it doesn't help"): his moves reach him in the daily brief email. Done work waiting for his word is "Waits for Franck: <word>", never "blocked" or "failed".

Full rules of the ops repo: [CLAUDE.md](https://github.com/franckj/ops/blob/main/CLAUDE.md); reviewer: [CHECKLIST.md](https://github.com/franckj/ops/blob/main/supervisor/CHECKLIST.md). Before posting a long report (3+ tool calls, over 900 characters) or any draft for someone else, save the answer to a scratch file and run the Reviewer on it first: `python3 ~/.config/claude/hooks/reviewer.py --draft <file>` (cloud: `supervisor/reviewer.py` in the ops checkout). Fix what it fails, post the answer once, never mention the review (Franck, 2026-12-03: "i don't want to see the reviewer anymore"). If a session cannot read ops, these 10 still apply.

## Kept as is (procedures, not rules)
- Reviews of what is due: one short list, then one item per message, Now / Later / Delete; his own tasks last; never domain renewals.
- Any review or decision list (portfolio, projects, options): gather EVERY source first, in one pass, into one file: decisions.md lines, each item's own README or live page, money on file, on-site actions from the events counter (value, not clicks), traffic last, costs. The first question to Franck comes only after that file is complete (Franck, 2026-11-19: "why everything comes step by step: context, knowledge, then list, then traffic, then events - what is your problem", after a portfolio review built in 5 corrected rounds).
- Profile check of a person to connect with: site, Google on their name and ChatGPT "Who is <name>?" all in the first pass, the tip drawn from the gap, before the first draft (Franck, 2026-12-03: "it should be quick and easy, if you do it well from the start"). Steps: `checks/METHOD.md` "Profile check for a person to connect with"; in ops, the `/people` command runs them.
- Client reports: Claude never sends them; free check drafts give 3 to 6 confirmed issues, a warm thank-you, if-then fixes.

<!-- how-franck-works:end -->


B2B sales coaching website for Brendan McAdams. Built with Astro, deployed on Cloudflare Pages, with an email-to-publish workflow powered by Cloudflare Email Workers and Claude API.

Part of Franck's portfolio. Cross-project context (rules, access, decisions) lives in `franckj/ops`: read its `BA-STATE.md` first when you need it.

## At the start of a session
`git pull`, then read: `README.md`.

## Commands
- `npm run build`: `astro build && npx pagefind --site dist`
- `npm run dev`: `astro dev`
- `npm run preview`: `astro preview`

## Rules
- Franck prompts, Claude Code builds. Be direct.
- **A deploy needs Franck's word** ("deploy") in the session. Pushing to `main` can ship; building and committing do not.
- No invented facts, numbers, prices or reviews: every figure comes from a source you checked, or it stays out.
- Never commit keys, tokens, `.env` files or credentials. Name a secret by its variable name only.
- After a live page change: submit the changed URLs (IndexNow) and resubmit the sitemap, as described in `franckj/ops`.
- Update the docs you changed or whose state changed before ending a session, then commit and push.

_Generated 2026-11-01 from the repo's README and package.json. Add the project's real conventions here as they come up._
