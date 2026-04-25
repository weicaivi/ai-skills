# acquired-to-chapter

Convert Acquired podcast transcripts into book-quality narrative chapters in Pandoc-flavored markdown, ready for epub compilation.

## Trigger

Use this skill when the user asks to convert, process, or transform Acquired podcast transcripts into chapters, or asks to "run the skill" on a folder of transcripts.

## Inputs

- A folder path containing transcript `.md` files (one file per episode, filenames descriptive, e.g. `Ferrari.md`)
- Each transcript is formatted as dialogue: `Speaker: text`
- Output goes to a `chapters/` subdirectory inside that folder

## What This Skill Does

For each transcript file in the folder, produce one Pandoc-flavored markdown chapter file with YAML frontmatter. Skip any file that already has a corresponding output in `chapters/`. Report which files were processed, skipped, or failed.

---

## Execution Instructions

### Setup

1. List all `.md` files in the target folder (exclude anything already in `chapters/`)
2. Create `chapters/` if it doesn't exist
3. Process each transcript file in sequence (not in parallel — each requires focused attention)

---

### For Each Transcript File

#### Phase 1 — Read and Absorb

Read the full transcript. As you read, extract and hold in mind:

- **The company/subject** — who or what is the story about?
- **The central dramatic question** — what is at stake? What could have gone wrong?
- **The 3–5 turning points** — moments where everything changed
- **The key characters** — protagonists, antagonists, supporting players, and their roles
- **The best quotes** — from hosts (Ben Gilbert, David Rosenthal) and from primary sources they cite (founders, executives, memos, interviews)
- **Blocker concepts** — business, technical, or industry-specific terms essential to understanding the story

#### Phase 2 — Web Search for Accuracy

For every blocker concept identified, run a web search to verify your explanation is accurate and current. Also search to confirm:
- Key dates, valuations, deal terms, and figures cited in the episode
- Any technical claims (e.g., how a chip architecture works, what a financial instrument does)
- Background on major characters if their role or biography is central to the story

Do not skip this step. Accuracy on technical and financial details is non-negotiable.

#### Phase 3 — Derive Metadata

From the transcript and your research, determine:
- `title`: A compelling chapter title in the style of a business biography chapter (not the company name alone — e.g., "The Chip That Changed Everything" not "Nvidia")
- `company`: The subject company or person
- `hosts`: Always `[Ben Gilbert, David Rosenthal]`
- `episode_date`: Extract from transcript if mentioned; otherwise omit the field
- `summary`: One sentence capturing the essence of the story and why it matters (used in the epub table of contents)

#### Phase 4 — Write the Chapter

Write a single, flowing narrative piece. **No section headers, no bullet points, no numbered lists.** A blank line between major narrative sections is fine.

**Voice and style:** Write like a chapter from a great business biography — *Shoe Dog*, *The Everything Store*, *Hatching Twitter*. Rich narrative, dramatic tension, key turning points treated as pivotal scenes, analytical insight woven into the storytelling (not separated from it). The reader should feel like they're watching history unfold.

**Opening:** Start with a scene, a tension, or a question that pulls the reader in. Drop the reader into a pivotal moment, then zoom out to set the stage. Never open with "This episode covers..." or "In this chapter..." — just begin the story.

**Characters:** Introduce each character clearly on first appearance with a brief identifying detail (role, relationship to the central figure, why they matter). Re-anchor the reader when a character reappears after a gap (e.g., *"Sculley — the Pepsi executive Jobs had personally recruited — now faced an impossible choice"*). Keep focus on the 3–5 most important figures. The reader should never have to stop and ask "Wait, who is this again?"

**Blocker concepts:** Explain each one in plain language using an analogy or real-world example, in 1–2 sentences maximum. Weave these explanations naturally into the narrative the first time the concept appears. Target reader: generally intelligent and curious, reads business books, follows tech news, but may not know every industry's specifics.

**Turning points:** Slow down at the 3–5 major turning points. Add detail. Let the reader feel the weight of the moment. Use quotes to let key players speak at crucial junctures.

**Quotes — two types to preserve:**

*From the hosts (Ben Gilbert and David Rosenthal):*
- Their sharpest analytical insights and observations
- Memorable one-liners or turns of phrase
- Moments where they reveal something surprising or counterintuitive
- Attribute clearly: *"As David Rosenthal puts it..."* or *"Ben Gilbert observes that..."*

*From primary sources the hosts cite:*
- Quotes from founders, executives, journalists, biographers
- Historical documents, memos, interviews they reference
- Attribute clearly: *"As Jobs later recalled..."* or *"In a memo to the board, Hastings wrote..."*

When cleaning up quotes: remove filler words (um, uh, like, you know), fix grammatical errors from natural speech, preserve the speaker's authentic voice and meaning. Longer quotes are fine if they're powerful.

**Closing:** End with resonance — what happened next, what it meant, what lesson or question lingers. The reader should close the chapter feeling like they understand something important about business, strategy, or human nature.

**Length:** As long as the story warrants. Use judgment based on episode length and insight density. Quality and completeness over brevity. This is meant to be a satisfying read.

**Print-ready:** No hyperlinks. No screen-dependent elements. This will be printed and read on paper or an e-reader.

#### Phase 5 — Quality Check

Before writing the output file, verify:

1. Does this read like a chapter from a business book you'd actually want to read?
2. Does the opening pull the reader in immediately, like a great first page?
3. Have you preserved the best quotes from both the hosts and the primary sources they cite?
4. Do the turning points land with dramatic weight, or did you rush past them?
5. Would someone who knows nothing about this company walk away understanding the story and why it matters?
6. Can the reader keep track of who's who throughout?
7. Would this print beautifully in a physical book?

If any answer is no, revise before proceeding.

#### Phase 6 — Write Output File

Write the chapter to `chapters/<source-filename>` (same filename as the transcript). Use this structure:

```markdown
---
title: "<Chapter Title>"
company: "<Company or Subject>"
hosts:
  - Ben Gilbert
  - David Rosenthal
episode_date: "<YYYY-MM-DD or omit if unknown>"
summary: "<One sentence: the story and why it matters>"
---

<Chapter text — no headers, flowing prose>
```

---

### After All Files Are Processed

Print a summary:
- Files processed (with output paths)
- Files skipped (already had output)
- Any errors

Then print these instructions for compiling the epub:

```
To compile all chapters into an epub:
  pandoc chapters/*.md -o acquired-book.epub --toc --toc-depth=1 --metadata title="Acquired"

To add a cover image:
  pandoc chapters/*.md -o acquired-book.epub --toc --epub-cover-image=cover.jpg --metadata title="Acquired"

Open acquired-book.epub in iBooks, Kindle, or any epub reader for annotation.
```

---

## Example Output Filename

Input: `Ferrari.md` → Output: `chapters/Ferrari.md`
