# Claude Code Skills

Custom skills for [Claude Code](https://claude.com/claude-code) — Anthropic's CLI for Claude.

## Skills

| Skill | Description |
|-------|-------------|
| `youtube-transcript` | Download YouTube transcripts with `.meta.json` metadata extraction |
| `video-analyzer` | Comprehensive transcript analysis with timestamps, prompts, tools, and strategies |
| `step-guide` | Extract step-by-step guides from video transcripts |
| `strategy-coder` | Extract trading strategies and generate Lumibot/Jeremiah 1.5-compatible JSON specs |
| `tapestry` | Unified content extraction and action planning (YouTube, articles, PDFs) |
| `article-extractor` | Clean article extraction from URLs |
| `ship-learn-next` | Transform learning content into actionable implementation plans |

## Setup

### 1. Clone this repo

```bash
git clone https://github.com/ijfields/claude-skills.git
```

### 2. Create directory junctions

Each skill subfolder needs a junction from `~/.claude/skills/<skill>` to the repo.

**PowerShell (Windows):**
```powershell
$repoPath = "C:\path\to\claude-skills"
$skillsPath = "$env:USERPROFILE\.claude\skills"

# Create skills directory if it doesn't exist
New-Item -ItemType Directory -Path $skillsPath -Force

# Create junctions for each skill
Get-ChildItem -Path $repoPath -Directory | Where-Object { $_.Name -ne '.git' } | ForEach-Object {
    $target = $_.FullName
    $link = Join-Path $skillsPath $_.Name
    if (Test-Path $link) { Remove-Item $link -Recurse -Force }
    New-Item -ItemType Junction -Path $link -Target $target
}
```

**Bash (macOS/Linux):**
```bash
REPO_PATH="/path/to/claude-skills"
SKILLS_PATH="$HOME/.claude/skills"

mkdir -p "$SKILLS_PATH"
for skill in "$REPO_PATH"/*/; do
    name=$(basename "$skill")
    [ "$name" = ".git" ] && continue
    ln -sfn "$skill" "$SKILLS_PATH/$name"
done
```

### 3. Verify

```bash
ls ~/.claude/skills/
# Should show: article-extractor  ship-learn-next  step-guide  strategy-coder  tapestry  video-analyzer  youtube-transcript
```

## Pipeline

The video processing pipeline chains 3 skills:

```
/youtube-transcript  →  /step-guide  →  /video-analyzer
     (.vtt .txt .meta.json)    (Step-by-Step Guide.md)    (Video Analysis.md + Session Index.md)
```

The `.meta.json` sidecar file provides channel/speaker metadata so downstream skills correctly attribute content to the right YouTube channel and speaker.

## Notes

- **Windows:** Use PowerShell `New-Item -ItemType Junction`, not `cmd.exe mklink /J` from git-bash (it silently fails)
- **Cannot replace `~/.claude/skills/` directory** while Claude Code is running — replace individual skill subdirectories instead
- Skills are invoked via `/skill-name` in Claude Code conversations
