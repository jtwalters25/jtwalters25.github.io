# Draft Queue — Blog Ideas for Duet

Site: jeremiahwalters.com (repo: jtwalters25/jtwalters25.github.io)
Purpose: This file is the idea queue Duet picks up from. Each item below is a seed, not a finished article. Expand one item at a time into a full post following the site's existing formula, on its own branch, as its own PR titled "Draft: <Title>". Do not merge. Merging publishes to the live site.

Source of these seeds: Jeremiah's LinkedIn post queue (bank maintained by Remy, last updated Dec 3, 2026), plus blog ideas discussed with Remy on Dec 3, 2026. The LinkedIn text is Jeremiah-approved, verbatim. Keep the argument and his voice when expanding; do not invent new claims about his work or life.

## The formula (from the existing published posts and draft PRs #1-#16)

- Field notes layout: copy the head and styles from an existing post in `writing/` so the page matches. No new scripts or dependencies.
- About 750 words for a standard post (Warrior in the Garden length); longer only when the item is a technical deep explainer.
- Cover: `images/covers/<slug>.jpg`, 1200x630, matching the other covers.
- Homepage: new post becomes the featured card in `index.html`; the previous featured post moves into the grid below it. Note: other open draft PRs also edit `index.html`, so a small conflict fix may be needed at merge time, whichever merges second.
- Topic tags from the existing set: AI Engineering, Engineering Practice, Leadership, Career, Life.
- Cite real sources where the existing posts do (books, official guidance). Never fabricate citations.
- Check desktop, phone (diagrams/code scroll sideways instead of shrinking), and dark mode.

## Voice rules (Jeremiah's, non-negotiable)

- First person, participant, not expert. Implicate himself; no verdicts pronounced on other people, no holier-than-thou positioning.
- Scenes, not slogans. Plain, unpolished register.
- No em dashes or long dashes anywhere. Use commas, periods, or restructure.
- No closing question. End on a statement. No engagement bait.
- Microsoft work at principle level only. Never name his internal team. No mention of any voluntary exit or separation program.
- No "squad" — only "team".

---

## A. Ready LinkedIn posts — expand these first

### A1. Single point of failure
Theme: People at work. Suggested tags: Leadership.
Suggested blog angle: the design flaw we would never ship in a system, built into teams on purpose and called seniority. Expand the vacation test and the "writing it down, teaching it, letting somebody else run it" remedy.

> I have been the single point of failure before.
>
> Everything routes through you because you know the system. It feels like proof you matter.
>
> Most of the time it is fear. If the team can run without you, maybe they will.
>
> So the team learns to wait for you instead of learning the thing.
>
> A single point of failure is the oldest design flaw there is. We would never ship a system built that way, but we build teams that way and call the person senior.
>
> Senior is writing it down, teaching it, and letting somebody else run it.
>
> If everything breaks when you are on vacation, that is not leverage. That is a dependency you called job security.

### A2. Posting less
Theme: Personable. Suggested tags: Career, Life.
Suggested blog angle: using LinkedIn for connection instead of broadcast; posting less does not help job seekers, introductions do.

> I have been posting less on here.
>
> I keep seeing people in my feed who lost their job and are looking for work, and part of me felt like my posts were taking up space theirs needed more.
>
> That is probably not how the algorithm works. But it is how it felt.
>
> I am rethinking it though. This site is a tool. The point of it is connection. And right now a lot of people in this industry feel silo'd and alone in a search that already messes with your head.
>
> Posting less does not help them. Reaching out does. Sharing their post does. Making the introduction does.
>
> I do not have some ultimate pull. But I have genuine connections, and like me, most of them are fine with an introduction or a third degree connect request that comes through somebody they trust.
>
> So I am going to use this thing for what it is actually for.

### A3. Who takes the blame
Theme: People at work. Suggested tags: AI Engineering, Leadership.
Suggested blog angle: agent adoption stalls not on capability but on blame design. Trust is what is left after people see who takes the hit when it goes sideways.

> Everybody wants AI agents until one of them is wrong in public.
>
> Then the room changes. Who approved this. Who was watching it. Who is responsible.
>
> That is the part nobody wants to design for. Not the model, the blame.
>
> So the agent gets boxed into work nobody cares about, where being wrong costs nothing, and then we wonder why it never gets trusted with anything real.
>
> Trust is not a feature you ship. It is what is left after people see who takes the hit when it goes sideways.

### A4. Incident reviews lie
Theme: People at work. Suggested tags: Engineering Practice, Leadership.
Suggested blog angle: blameless is not a policy, it is whether the last person who told the truth in that room got punished for it. Expand the clean timeline / soft questions dynamic.

> Incident reviews lie when everybody in the room is protecting something.
>
> Their team. Their decision. Their reputation as the person who saw it coming.
>
> So the timeline gets clean, the hard questions get soft, and the real cause, the thing everybody knew and nobody said, walks out of the room with us.
>
> You cannot fix a system you are not willing to describe honestly.
>
> Blameless is not a policy. It is whether the last person who told the truth in that room got punished for it.

### A5. Warrior in the garden — ALREADY DONE, do not redo
Published Dec 3, 2026 as PR #16: `writing/the-warrior-in-the-garden.html`. Listed here only so the queue stays complete and Duet does not duplicate it. The LinkedIn version (Post 5 in the bank) is the short form of that published article.

---

## B. Prompts by theme — unwritten seeds

Draft on the day, first person, scenes from Jeremiah's actual week. Do not invent scenes; if a prompt needs a specific memory Duet does not have, leave a clearly marked placeholder for Jeremiah instead of inventing one (see PR #6 / #15 "Showing Up" for how placeholders were handled).

### Technical
- B1. Nothing ships on the agent's word. A change is a claim, not a result. Check it cheap to expensive, write down every verdict.
- B2. Hand reviewing false positives taught me more than any dashboard. If you do not look at what your system gets wrong, you do not understand it.
- B3. Most outages are not one failure. They are five reasonable decisions stacked on top of each other.

### People at work (scenes, not slogans)
- B4. The first time I let somebody else run an incident I knew how to fix. What it cost me, and what it gave them.
- B5. I keep a list of things only I know how to do. Not because I am proud of it. Writing it down is how it stops being true.
- B6. A junior engineer caught something in a review I almost waved past. What I nearly missed by being the senior in the room.
- B7. The meeting where I said "I don't know" and the room relaxed. People had been waiting for somebody to go first.
- B8. I used to rewrite people's code instead of reviewing it. Faster for me. Taught them nothing, and made me the bottleneck.
- B9. The outage where my first instinct was to find who broke it. How long it took me to ask what broke instead.
- B10. Somebody on my team covered for my mistake once. What kind of lead makes people want to do that, and what it asks of you day to day.
- B11. Bartending taught me to read a room faster than any leadership book. You learn who is about to become a problem before they do.

### Career
- B12. Bartender to Code Fellows to Microsoft. Non-traditional path, same lesson in every job: read the room, serve people well, keep learning.
- B13. Nobody is coming to explain your value for you. Keep receipts of your work while you do it, not when you suddenly need them.
- B14. Your network is not your follower count. It is the people who would answer the phone.

### Personable
- B15. Teaching beginners keeps you honest. You cannot hide behind jargon when someone is learning out loud.
- B16. Let's figure it out together. That is not a tagline for me, it is how I work. State what we know, test what we do not, decide together.
- B17. People first is not soft. The hardest part of leading engineers is disagreement, and staying curious long enough to actually hear it.

### Surface day (not blog material, LinkedIn only — listed for completeness)
- Reshare an older post with one new line on top about what changed since.
- Link failure-lab or a project page with a two line note, no big launch.
- Amplify a job seeker's post with a real offer to introduce, not just a like.

---

## C. Blog ideas discussed with Remy, Dec 3, 2026

### C1. Never Miss Two is a design problem (poka-yoke)
Status: full outline exists in Remy's files (shared with Jeremiah Dec 3, 2026); Duet to request the outline from Jeremiah/Remy if expanding, or build from these beats:
- Working titles: "Never Miss Two Is a Design Problem, Not a Discipline Problem" / "The Missed Day Isn't the Failure. The Setup Is." / "I Stopped Relying on Willpower"
- Hook: poka-yoke, mistake-proofing. USB-C either way, sink overflow hole, Gmail's "did you mean to attach files?" A dated journal turns one missed day into a blank page that shames you into quitting; an undated journal has no failure state. That is NM2 in object form.
- Sections: (1) The streak trap — the failure is the setup that turns a miss into a quit. (2) Design moves, not discipline moves — walk attached to the meal, pill organizer as the check, gym clothes out the night before; willpower spent once, up front, in the setup. (3) The day after a miss — miss once, never twice; the recovery day is the smallest possible version. (4) Find your break point — "I get home, sit on the couch, and that is it" is fixable, "I don't work out" is not.
- Close on a statement, not a moral: the work is building a life with fewer wrong moves available.
- Suggested tags: Life, Engineering Practice.

---

## Already in the draft queue before this file (do not duplicate)

- PR #15 — Draft: Showing Up (branch `showing-up-draft`)
- PR #14 — Draft: Let the Model Suggest, Let Code Decide (branch `let-the-model-suggest`)
- PR #8 — Put proof and resume links at the top of the homepage (site change, not an article)

## Published so far

`writing/when-ai-agents-cost-more.html`, `writing/validate-the-slice.html`, `writing/leading-without-managing.html`, `writing/senior-to-principal.html`, `writing/brag-doc-that-doesnt-lie.html`, `writing/the-warrior-in-the-garden.html`
