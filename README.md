# Resume

LaTeX-based resume with version control, modular content sections, and an AI-agent-friendly workflow for generating tailored resumes per job application.

---

## Repository Structure

```
resume/
├── resume.tex                        # Master document — controls which sections are included
├── custom-commands.tex               # Shared LaTeX macros (never edit per-job)
├── resume.pdf                        # Latest compiled resume (auto-generated, committed)
├── src/                              # All resume content components (single source of truth)
│   ├── heading.tex                   # Name and contact info
│   ├── experience.tex                # Work experience
│   ├── education.tex                 # Education
│   ├── projects.tex                  # Projects
│   ├── skills.tex                    # Technical skills
│   ├── por.tex                       # Positions of responsibility
│   ├── certifications.tex            # Certifications
│   └── accomplishments.tex           # Academic achievements and hackathons
├── archive/                          # PDF snapshots of past resume versions
│   └── resume-YYYY-MM-DD.pdf
└── tailored/                         # Job-specific resumes (PDF + source)
    └── [company]-[jobid]/
        ├── resume.tex                # Tailored master document
        ├── src/                      # Tailored content (copied from root src/, then modified)
        └── resume.pdf                # Compiled tailored PDF
```

---

## Key Principles

1. **`src/` is the source of truth for all content.** Every section lives here — including sections not currently active in `resume.tex`. Do not delete a section just because it is commented out.

2. **Only `resume.tex` controls what appears in the resume.** Toggle sections by commenting/uncommenting `\input{src/...}` lines. Never delete content from `src/`.

3. **Never manually edit `resume.pdf`.** It is a build artifact. Always recompile from `.tex` source.

4. **Tailored resumes live in `tailored/[company]-[jobid]/`** as a self-contained copy — their own `resume.tex` and `src/` subfolder plus the compiled PDF. The root source files are never modified for tailoring.

5. **`archive/` holds PDF-only snapshots.** These are checkpoints, not editable sources.

---

## Editing the Resume

Edit content in `src/`:

| File | Content |
|------|---------|
| `src/heading.tex` | Name, phone, email, LinkedIn, location |
| `src/experience.tex` | Work experience entries |
| `src/education.tex` | Degrees and institutions |
| `src/projects.tex` | Project entries |
| `src/skills.tex` | Technical skills |
| `src/por.tex` | Positions of responsibility |
| `src/certifications.tex` | Professional certifications |
| `src/accomplishments.tex` | Academic achievements and hackathons |

Toggle which sections appear in the final PDF by editing `resume.tex`:

```latex
\input{src/experience}
% \input{src/accomplishments}   ← commented out = excluded from PDF
```

### Compile

```bash
pdflatex resume.tex
rm -f *.aux *.log *.out *.synctex.gz
```

### VS Code Preview

**LaTeX Workshop** extension is required. Install it from the Extensions panel (`Cmd+Shift+X`, search "LaTeX Workshop").

**First-time build (no PDF yet):**
1. Open `resume.tex` in VS Code
2. Press `Cmd+Shift+P` → type **LaTeX Workshop: Build with recipe** → select `pdflatex`
3. Once built, open the preview: `Cmd+Option+V`

**On subsequent saves**, the PDF rebuilds automatically and the preview updates live.

**Shortcut reference:**

| Action | Shortcut |
|--------|----------|
| Build | `Cmd+Shift+P` → Build with recipe |
| Open preview | `Cmd+Option+V` |
| SyncTeX (jump to source) | `Cmd+Click` in preview |

### Commit

```bash
git add resume.pdf resume.tex src/
git commit -m "Update resume"
git push
```

---

## Archiving a Version

Before making significant changes, snapshot the current PDF:

```bash
cp resume.pdf archive/resume-$(date +%Y-%m-%d).pdf
git add archive/
git commit -m "Archive resume checkpoint $(date +%Y-%m-%d)"
git push
```

---

## Generating a Tailored Resume (AI Agent Workflow)

This section is the authoritative guide for AI agents (Claude, or any other) tasked with tailoring this resume for a job application.

### Step 1 — Read and understand the source

Before making any changes:
- Read `resume.tex` to understand section structure and ordering
- Read every file in `src/` — including sections currently commented out in `resume.tex`
- Read `custom-commands.tex` to understand available LaTeX macros

### Step 2 — Create a working copy

Create a dedicated directory under `tailored/`:

```
tailored/[company]-[jobid]/
├── resume.tex       ← copy of root resume.tex
└── src/             ← copy of root src/ directory (all files)
    ├── heading.tex
    ├── experience.tex
    ├── education.tex
    ├── projects.tex
    ├── skills.tex
    ├── por.tex
    ├── certifications.tex
    └── accomplishments.tex
```

Shell commands to set up the copy:

```bash
mkdir -p tailored/[company]-[jobid]/src
cp resume.tex tailored/[company]-[jobid]/resume.tex
cp src/*.tex tailored/[company]-[jobid]/src/
```

Update the `\input` paths inside the copied `resume.tex` to point to the local `src/`:

```latex
\input{src/heading}   →   \input{src/heading}   (paths stay the same since resume.tex is now inside tailored/[company]-[jobid]/)
```

Also copy `custom-commands.tex` since it is referenced by `resume.tex`:

```bash
cp custom-commands.tex tailored/[company]-[jobid]/custom-commands.tex
```

### Step 3 — Tailor the content

Modify only the files inside `tailored/[company]-[jobid]/src/`. Rules:

- Reorder, reword, or trim bullet points to match the job description
- Reorder sections in `resume.tex` to lead with the most relevant content
- Comment out sections that add no value for this specific role
- Do NOT invent experience, metrics, or skills that are not already present in `src/`
- Do NOT modify root `src/` files or root `resume.tex`

### Step 4 — Compile

```bash
cd tailored/[company]-[jobid]
pdflatex resume.tex
rm -f *.aux *.log *.out *.synctex.gz
cd ../..
```

### Step 5 — Get approval

Present a diff of changes to the user (what was reworded, reordered, or removed) and show or open the compiled PDF. **Do not commit or apply to any job portal until the user explicitly approves.**

### Step 6 — Commit and push

Once the user approves:

```bash
git add tailored/[company]-[jobid]/
git commit -m "Add tailored resume for [Company] ([jobid])"
git push
```

### Step 7 — Apply to job portal

After the push is confirmed:
- Navigate to the job portal and submit `tailored/[company]-[jobid]/resume.pdf`
- The PDF path is always: `tailored/[company]-[jobid]/resume.pdf`

---

## Prerequisites

- **LaTeX:** BasicTeX (macOS: `brew install --cask basictex`)
- **pdflatex** must be on your PATH

Verify:
```bash
which pdflatex
pdflatex --version
```

---

## Website Integration

The GitHub repo must be **public** for these URLs to work. PDFs are served directly via `raw.githubusercontent.com` — no backend needed.

### URL Reference

| Resume | URL |
|--------|-----|
| Latest | `https://raw.githubusercontent.com/jaswanth-surabattula/resume/master/resume.pdf` |
| Tailored | `https://raw.githubusercontent.com/jaswanth-surabattula/resume/master/tailored/[company]-[jobid]/resume.pdf` |
| Archived | `https://raw.githubusercontent.com/jaswanth-surabattula/resume/master/archive/resume-YYYY-MM-DD.pdf` |

### Plain HTML

```html
<a href="https://raw.githubusercontent.com/jaswanth-surabattula/resume/master/resume.pdf" download>
  Download Resume
</a>
```

### React Component

```jsx
const BASE = 'https://raw.githubusercontent.com/jaswanth-surabattula/resume/master';

export function ResumeDownload() {
  const download = (url, filename) => {
    const link = document.createElement('a');
    link.href = url;
    link.download = filename;
    link.click();
  };

  return (
    <button onClick={() => download(`${BASE}/resume.pdf`, 'resume.pdf')}>
      Download Resume
    </button>
  );
}
```

To add a button for a specific tailored resume after it's been pushed:

```jsx
<button onClick={() => download(`${BASE}/tailored/acme-12345/resume.pdf`, 'resume-acme.pdf')}>
  Download (Acme)
</button>
```
