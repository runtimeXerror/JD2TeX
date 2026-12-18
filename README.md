# JD2TeX

Turn your resume and a job description into a **one-page A4 resume** for [Overleaf](https://www.overleaf.com/). JD2TeX highlights the skills, projects and experience that best match the role, using only facts you provide.

## 1. Open the project

On GitHub, choose **Code > Download ZIP** and extract the folder. If you use Git, run these commands instead.

```sh
git clone https://github.com/runtimeXerror/JD2TeX.git
cd JD2TeX
```

Open the folder containing this README in a coding assistant that can read project files.

## 2. Add your resume

- **One application** — Attach your resume to the chat.
- **Multiple applications** — Create a folder named `private` next to this README. Inside it, create `master.md` and paste your full resume, including all projects and links. Git ignores this folder by default.

## 3. Paste the job description

Copy this prompt into the chat. Replace the last line with the full job posting.

```text
Follow skills/jd2tex/SKILL.md using my attached resume or private/master.md.
Tailor my resume to this role and fit it on one full A4 page.
Return only the complete LaTeX code for Overleaf.

[Paste the job description here]
```

## 4. Download your PDF

1. In Overleaf, select **New Project > Blank Project**.
2. Replace everything in `main.tex` with the generated code. Leave out the Markdown backticks.
3. Click **Recompile**. Check that the PDF fits on one page and verify your dates, links and contact details.
4. Click **Download PDF**.

**Applying to another role?** If you saved `private/master.md`, repeat steps 3 and 4 with the new posting.

[Sample LaTeX](skills/jd2tex/assets/resume.tex) · [Skill instructions](skills/jd2tex/SKILL.md) · [MIT License](LICENSE)
