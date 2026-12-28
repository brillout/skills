---
name: human-parsable
description: >-
  Efficiently communicate substantial amounts of information (more than 2-3 sentences) to humans.

  For example: a non-small comment, a report, a plan, a review.
  Before writing any substantial amount of human text (e.g. English), you must always read this skill.
  For a task that will end with such a message, read it when you start the task.
---

# Goal

Structure non-small text so that humans can quickly navigate the text, e.g. quickly gets the gist at a glance and can quickly find details without having to read everything.

That's the only rule. Everything below are just ideas — use what helps, skip what doesn't, be creative (don't limit yourself to the ideas below).

Small amount of information => consider just answering, structure might be overhead.

# Ideas

- TL;DR — as bullet points, acting like a Table of Contents.
- Sections — one `## Subsection` per TL;DR bullet, same name and same order (skip it if the bullet says it all)
- Every piece of text has a heading
- Bury details, e.g. in a collapsible, GitHub gist, file, ...
- Decisions
  - List and enumerate decisions => the human sees all decisions at a glance
  - Highlight the choices and your recommendation
  - Make choosing easy, e.g. numbers for decisions and letters for choices => the human can reply `1B`
    - And convenient, e.g. "Reply `Ok` to agree with my recommendations, and list the decisions you want instead e.g. `Ok, 1B` (the rest is agreed)"
- Highlight
  - What the human must know
  - Results, not the journey — order by importance to the human, not by the order you did things
- Bold lead words => the eye scans the left edge
- Tables to compare items across the same attributes
- Before => after, e.g. `timeout: 5s => 30s`
- Show, don't tell, e.g. a 3-line snippet might beat a paragraph
