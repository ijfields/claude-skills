---
name: step-guide
description: Extract procedural/instructional content from any transcript into a clear, numbered step-by-step guide. Use when user says "create a step-by-step guide", "make a guide from this", "steps from this video", or wants actionable instructions extracted from a transcript.
allowed-tools: Read,Write
---

# Step-by-Step Guide Extractor

Extracts procedural and instructional content from any transcript into a clear, numbered step-by-step guide with prerequisites, tips, and pitfalls.

## When to Use This Skill

Activate when the user:
- Says `/step-guide`
- Says "create a step-by-step guide"
- Says "make a guide from this" or "steps from this video"
- Says "how-to from this transcript"
- Wants actionable instructions extracted from a transcript file

## Input

- A `.txt` or `.vtt` transcript file path
- If the user provides a YouTube URL instead of a file, suggest: "Run `/youtube-transcript` first to download the transcript, then come back with the file."

## Workflow

1. **Read the transcript file** (TXT or VTT) AND check for a matching `.meta.json` sidecar file (same base name). If it exists, read it for channel/speaker/video ID metadata to use in the guide header.
2. **Identify all procedural/instructional content** — skip chat banter, tangents, sales pitches
3. **Organize into logical steps** with prerequisites
4. **Save the guide** as `Step-by-Step Guide - {Title}.md`
5. **Report completion** to the user

## Output Format

Save as: `Step-by-Step Guide - {Title}.md`

```markdown
# Step-by-Step Guide: {Title}

**Source:** {channel name from meta.json or discerned from content} (YouTube)
**Video ID:** {from meta.json if available}
**Upload Date:** {from meta.json if available}

## Prerequisites
- **Software:** {list of tools/software needed}
- **Accounts/API Keys:** {list of accounts or credentials needed}
- **Knowledge:** {assumed prior knowledge}
- **Files/Data:** {any data or files referenced}

---

## Steps

### Step 1: {Action verb} {what}

{Detailed explanation of what to do and why}

- Key detail or sub-step
- Key detail or sub-step
- Expected result: {what you should see after this step}

> Speaker's tip: "{direct quote from transcript}"

### Step 2: {Action verb} {what}

{Detailed explanation}

- Sub-step detail
- Sub-step detail

```{language}
{Code snippet if the speaker provided one}
```

### Step 3: {Action verb} {what}

...

{Continue for all steps identified}

---

## Common Pitfalls

- **{Pitfall 1}:** {How to avoid or fix it}
- **{Pitfall 2}:** {How to avoid or fix it}
- **{Pitfall 3}:** {How to avoid or fix it}

---

## Resources Mentioned

- [{Resource name}]({URL if mentioned in transcript})
- {Resource name} — {brief description if no URL}

---

## Summary

{1-2 sentence overview of what this guide accomplishes}

*Extracted from: {source transcript filename}*
```

## Quality Standards

### Step Construction
- Every step MUST start with an **action verb** (Install, Configure, Create, Open, Run, Navigate, Click, Set, Add, Connect, Deploy, Test...)
- Steps should be in **chronological execution order**
- Each step should be independently actionable — don't combine multiple actions into one step
- Include expected results where helpful ("You should see a green checkmark...")

### Content Filtering
- Extract **only actionable steps** — skip chat banter, tangents, off-topic discussion
- Skip sales pitches, personal anecdotes, and community shout-outs unless they contain setup instructions
- If the speaker backtracks or corrects themselves, use the corrected version

### Speaker Tips
- Include the speaker's tips, warnings, and gotchas as blockquotes with direct quotes
- These add practical value that pure instructions miss
- Format: `> Speaker's tip: "{exact quote}"`
- Use the speaker name from `.meta.json` if available; otherwise discern from content. Do NOT default to any specific person.

### Prerequisites
- Capture EVERYTHING needed before step 1 — software, accounts, API keys, data files
- Be specific: "Python 3.10+" not just "Python"
- Include cost info if mentioned ("Free tier available" or "$20/month plan")

### Multiple Procedures
- If the video covers **multiple distinct procedures**, create separate sections:
  ```markdown
  ## Part 1: Setting Up the Development Environment
  ### Step 1: ...

  ## Part 2: Building the Backtest
  ### Step 1: ...
  ```
- Each part gets its own step numbering starting from 1

### Code Snippets
- If the speaker shows or dictates code, include it in fenced code blocks with the correct language tag
- If the code is partial or unclear, note it: `# Note: Speaker showed partial snippet — verify exact syntax`
