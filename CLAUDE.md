# Resume Project Documentation

## Project Overview

A version-controlled resume built with LaTeX that supports:
- Single source of truth (only edit latest version)
- GitHub-hosted PDF downloads for websites
- AI-powered resume customization for job applications via Claude Code
- Version history and archiving

## Architecture

```
resume/
├── resume.tex                    # Main LaTeX document (ONLY EDIT THIS)
├── custom-commands.tex           # LaTeX macros/commands
├── resume.pdf                    # Compiled latest resume (auto-generated)
├── src/                          # Resume content sections
│   ├── heading.tex               # Name, contact info
│   ├── experience.tex            # Work experience
│   ├── education.tex             # Education
│   ├── projects.tex              # Projects
│   ├── skills.tex                # Skills
│   ├── por.tex                   # Positions of responsibility
│   ├── certifications.tex        # Certifications
│   └── accomplishments.tex       # Achievements and hackathons
├── archive/                      # Manual version checkpoints
│   └── resume-YYYY-MM-DD.pdf
├── tailored/                     # AI-generated job-specific resumes
│   └── [company]-[jobid]/
│       ├── resume.tex
│       ├── src/
│       └── resume.pdf
├── README.md                     # User-facing documentation
└── CLAUDE.md                     # This file
```

## Workflow

### Editing Your Resume

1. **Only edit these files:**
   - `resume.tex` (main structure)
   - Files in `src/` (content sections)

2. **Compile to PDF:**
   ```bash
   pdflatex resume.tex
   rm -f *.aux *.log *.out *.synctex.gz
   ```

3. **Commit and push:**
   ```bash
   git add resume.pdf src/ resume.tex
   git commit -m "Update resume"
   git push
   ```

### Creating Version Checkpoints (Optional)

When you want to archive a version:
```bash
cp resume.pdf archive/resume-$(date +%Y-%m-%d).pdf
git add archive/
git commit -m "Archive checkpoint $(date +%Y-%m-%d)"
git push
```

**Important:** Old versions in `archive/` are never modified.

### Generating Job-Tailored Resumes (Claude Code)

Tailoring is done directly by Claude Code — no separate script needed. Open this repo in Claude Code and say:

> "Tailor my resume for this job: [paste job description]"

Claude will:
1. Read all files in `src/` (including commented-out sections in `resume.tex`)
2. Create `tailored/[company]-[jobid]/` with a full copy of the source
3. Edit only the copy — root files are never modified
4. Compile to PDF and show you a diff of what changed
5. Wait for your approval before pushing

## GitHub Integration

### Public Repository Setup

1. Repository must be **public** for raw content URLs to work
2. PDFs are served via `raw.githubusercontent.com`

### Website Download Buttons

Replace `jaswanth-surabattula` with your GitHub username if it changes.

**Latest resume:**
```
https://raw.githubusercontent.com/jaswanth-surabattula/resume/master/resume.pdf
```

**Tailored resume (after pushing):**
```
https://raw.githubusercontent.com/jaswanth-surabattula/resume/master/tailored/[company]-[jobid]/resume.pdf
```

**Archived version:**
```
https://raw.githubusercontent.com/jaswanth-surabattula/resume/master/archive/resume-YYYY-MM-DD.pdf
```

See `README.md` for HTML and React component examples.

## Key Principles

1. **Single Source of Truth:** Only edit `resume.tex` and `src/` files. Never manually edit `resume.pdf`.

2. **No Manual Updates:** Archived versions in `archive/` are never touched. Only the latest `resume.pdf` is updated.

3. **Git Workflow:**
   - Commit changes to `.tex` files + compiled `resume.pdf`
   - Archive old versions only when creating checkpoints
   - Website always downloads latest from `master` branch

## Dependencies

- **LaTeX:** BasicTeX (`brew install --cask basictex`)
- **Claude Code:** For AI-powered resume tailoring

## Future Enhancements

- [ ] GitHub Actions to auto-compile on `.tex` file changes
- [ ] PDF comparison tool to see what changed between versions

## Commands Reference

```bash
# Compile resume
pdflatex resume.tex
rm -f *.aux *.log *.out *.synctex.gz

# Archive current version
cp resume.pdf archive/resume-$(date +%Y-%m-%d).pdf

# Push updates
git add resume.pdf src/ resume.tex && git commit -m "Update" && git push
```
