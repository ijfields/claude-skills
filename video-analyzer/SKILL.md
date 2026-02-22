---
name: video-analyzer
description: Analyze a VTT or TXT transcript to produce a comprehensive video analysis with timestamped segments, tools used, prompts extracted, and detailed summary. Use when user says "analyze this video", "analyze this transcript", "video breakdown", or provides a VTT/TXT file for analysis.
allowed-tools: Read,Write
---

# Video Analyzer

Produces comprehensive video analysis from a transcript file — matching or exceeding the depth of a detailed Perplexity analysis.

## When to Use This Skill

Activate when the user:
- Says `/video-analyzer`
- Says "analyze this video" or "analyze this transcript"
- Says "video breakdown" or "break down this video"
- Provides a `.vtt` or `.txt` file and asks for analysis
- Wants timestamps, prompts, tools, or a detailed summary from a transcript

## Input

- **Preferred**: A `.vtt` file (with timestamps) for time-based sectioning
- **Also accepted**: A `.txt` file (plain text — sections will be estimated or omitted)
- If the user provides a YouTube URL instead of a file, suggest: "Run `/youtube-transcript` first to download the transcript, then come back with the `.vtt` file."

## Context for Understanding the Transcript

> Check for a `.meta.json` sidecar file matching the transcript filename (same base name, `.meta.json` extension). If it exists, use its `channel` and `uploader` fields as the Speaker and Channel in the output. If no metadata file exists, discern the speaker from transcript content — do NOT default to any specific person.

### Speaker Attribution Rules
1. **If `.meta.json` exists**: Read it first. Use `channel` for the Channel field, `uploader` for the Speaker field, `id` for Video ID, and `upload_date` for Upload Date.
2. **If no `.meta.json`**: Attempt to identify the speaker from transcript content (intro, sign-offs, self-references). If unclear, use "Unknown" rather than guessing.
3. **NEVER hardcode a default speaker.** Videos come from many different channels (Moon Dev, Across The Rubicon, SMB Capital, etc.).

### Content Discrimination
Use these cues to distinguish between:
- **Speaker's own thoughts** (main content to analyze)
- **Chat responses being read aloud** (attribute to chat, not speaker)
- **Direct prompts to AI tools** (extract these for the Prompts section)
- **Sales/marketing content** (summarize factually but separate from technical content)

## Workflow

1. **Read the transcript file** (VTT or TXT) AND check for a matching `.meta.json` sidecar file (same base name). If it exists, read it for channel/speaker/video ID metadata.
2. **Check for `Session Index.md`** in the current directory — read it for cross-session context
3. **Analyze the full transcript** following the output format below, using metadata for speaker/channel attribution
4. **Save the analysis** as `Video Analysis - {Title}.md`
5. **Update `Session Index.md`** — append a new row (create the file if it doesn't exist)
6. **Report completion** to the user with a brief summary

## Output Format

Save as: `Video Analysis - {Title}.md`

```markdown
# {Title} - Complete Transcript Analysis

**Stream Title:** {title}
**Date:** {date if discernible, or from meta.json upload_date}
**Duration:** {duration from VTT timestamps or meta.json}
**Speaker:** {from meta.json uploader, or discerned from content}
**Channel:** {from meta.json channel, or discerned from content}
**Video ID:** {from meta.json video_id, if available}
**Upload Date:** {from meta.json upload_date, if available}
**Platform:** {platform if discernible}

---

## EXECUTIVE SUMMARY

{1-2 paragraph overview of the entire video — what was accomplished,
key discoveries, philosophical shifts, and significance relative to
the speaker's broader work. If Session Index.md provides context from
prior sessions, note how this session connects to the ongoing narrative.}

---

## TIMESTAMPED SEGMENTS WITH DESCRIPTIONS

### {HH:MM} - {HH:MM} | {Section Title}

**Focus:** {One-line description of section's theme}

- {Deep bullet points covering what was discussed}
- {Include sub-bullets for nested details}
- **Key quote:** "{Direct quote from speaker}"
- {Specific numbers, parameters, results mentioned}
- {Technical details: indicator settings, API endpoints, etc.}

### {HH:MM} - {HH:MM} | {Next Section Title}

**Focus:** ...

- ...

{Continue for all sections — typically 10-30 for a 2-4 hour video}

---

## COMPREHENSIVE SUMMARY - {N} KEY BULLET POINTS

1. **{Bold topic}:** {2-3 line detailed summary of this point with
   specific numbers, results, or direct quotes}
2. **{Bold topic}:** ...
{Target 10-20 bullets, each substantive — not terse one-liners}

---

## TOOLS & TECHNOLOGIES USED

### AI & Code Assistance
- **{Tool name}** - {How it was used in this video}

### Infrastructure & Hosting
- ...

### Data & APIs
- ...

### Development & Testing
- ...

### Trading & Execution
- ...

### Communication & Community
- ...

{Only include categories that have entries — skip empty ones}

---

## KEY PROMPTS USED WITH CLAUDE/WHISPER FLOW

### Prompt #1: {Descriptive Title}

**Context:** {timestamp}
**Exact Prompt (Via Voice/Text):**
> "{Direct quote of the prompt as spoken/typed}"

**Result:** {What Claude/AI produced in response}

---

### Prompt #2: {Descriptive Title}

**Context:** {timestamp}
**Exact Prompt (Via Voice/Text):**
> "{Direct quote}"

**Result:** {What happened}

---

{Repeat for each prompt identified in the transcript}

---

## CRITICAL INSIGHTS

{Include these optional sub-sections ONLY when the content warrants them:}

### Evolution from Previous Sessions
{Comparison table or narrative showing how this session builds on prior work.
Only include if Session Index.md provides relevant prior context.}

### Risk Assessments
{For strategies discussed — what risks were identified or overlooked}

### Core Philosophy / Thesis
{Speaker's expressed beliefs, ideology, or framework — with direct quotes}

### Next Steps Outlined by Speaker
- **Immediate:** {what they plan to do next}
- **Medium-term:** {week/month goals mentioned}
- **Long-term:** {vision/direction discussed}

---

*Analysis compiled from ~{duration} transcript focusing on {2-3 key themes}.*
```

## Session Index (Cross-Session Continuity)

After saving the analysis, maintain a running `Session Index.md` file in the current directory:

### On each run:
1. Check if `Session Index.md` exists in the current directory
2. If yes, read it to understand recent session context — use this in the Executive Summary and Critical Insights sections to note continuity
3. After saving the analysis, append a new row to the index
4. If `Session Index.md` doesn't exist, create it with the header and first entry

### Session Index Format

```markdown
# Video Analysis Session Index

| Date | Channel | Video ID | Title | Duration | Key Topics | Strategies Found | File |
|------|---------|----------|-------|----------|------------|-----------------|------|
| 2026-01-23 | Moon Dev | abc123 | Claude Code for Trading | ~3.5h | RBI system, Whisper Flow, 5 agents | QQE Pullback (3418%), Lick Ratio, 500K Mom | Video Analysis - Jan 23.md |
```

> **Channel** and **Video ID** come from the `.meta.json` sidecar file if available. If no metadata exists, use the channel name discerned from transcript content, or leave blank.

## Quality Standards

### Depth Over Brevity
- Each timestamped section should have **5-15 detailed bullets**, not just a one-liner
- Summary bullets should be **2-3 lines each** with specific numbers, results, or direct quotes
- The analysis should match or exceed the depth of a detailed Perplexity analysis

### Timestamp Sectioning
- Group VTT timestamps into **logical sections** based on topic shifts
- Typical output: 10-30 sections for a 2-4 hour video
- Each section needs: time range, descriptive title, focus statement, and detailed bullet breakdown
- If input is `.txt` (no timestamps), estimate sections by topic flow and note "timestamps estimated from content flow"

### Prompt Extraction
- Extract the **exact quoted text** of prompts spoken or typed to AI tools
- Include timestamp context for each prompt
- Describe the AI's response/result
- Distinguish between prompts to Claude Code, Whisper Flow, Cursor, or other tools

### Tool Categorization
- Categorize every tool/technology mentioned by function area
- Include HOW it was used in THIS specific video, not just that it was mentioned

### Content Discrimination
- Distinguish between: speaker's own thoughts, chat responses being read, direct prompts to AI, sales/marketing content
- Include direct quotes where they add value (memorable statements, key philosophy)
- If the video has a sales/course section, summarize it factually but separately from technical content

### Dynamic Sections
- Extra sections (risk assessment, framework comparisons, evolution tables, next steps): include ONLY when the content warrants them
- Don't force every section on every video — let the content dictate structure
