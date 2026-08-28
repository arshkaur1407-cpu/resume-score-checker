# Resume Score Checker

A browser-based tool that scores a pasted resume out of 100 and gives line-by-line, margin-note style feedback — like a red pen review, but instant.

**Live idea:** paste your resume text in, click "Check my resume," and get a score plus a checklist of what's working and what's missing.

## Why this project

Most resumes get rejected for fixable, mechanical reasons: no contact info near the top, no metrics in the bullet points, generic filler phrases like "hard-working team player." This tool automates that first pass so you can catch the obvious issues before a human (or an ATS) ever sees the resume.

## What it checks

| Check | What it looks for |
|---|---|
| Contact info | A valid-looking email and phone number |
| Professional links | A LinkedIn or GitHub URL |
| Key sections | Presence of Education, Skills, and Projects sections |
| Length | Word count in a healthy range (not too thin, not overloaded) |
| Action verbs | Bullet points starting with strong verbs (built, developed, led...) |
| Quantified impact | At least one number tied to a result (%, count, metric) |
| Filler language | Flags generic phrases like "hard-working" or "team player" |

Each check is either a pass (✓) or a note on how to fix it (×). The final score is the percentage of checks passed.

## Tech stack

- **HTML, CSS, and vanilla JavaScript** — no frameworks, no build step, no backend
- All scoring logic runs client-side using regex-based pattern matching
- Fully static — works by just opening `index.html` in a browser

## How to run it

No installation needed.

1. Clone the repo:
   ```
   git clone https://github.com/<your-username>/resume-score-checker.git
   ```
2. Open `index.html` in any browser.
3. Paste resume text (or click **Load sample** to try it with example data) and click **Check my resume**.

## Possible improvements

- Export the score report as a PDF
- Add ATS keyword matching against a specific job description
- Support `.docx`/`.pdf` upload instead of paste-only text
- Weight checks differently based on resume type (technical vs. non-technical)

## Author

Built as a personal project to practice DOM manipulation, regex-based text analysis, and clean UI design without external libraries.
