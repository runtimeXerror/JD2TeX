# JD2TeX

JD2TeX turns a master resume and a job description into a one-page A4 resume for Overleaf. It puts the most relevant projects and skills first while keeping job titles, dates and results accurate.

## Quick start

```sh
git clone https://github.com/runtimeXerror/JD2TeX.git
cd JD2TeX
```

1. Open the project in an assistant that can read local files and follow skill instructions. Attach your resume or put your full profile in `private/master.md`. Create the private directory if needed. Keep a complete list of projects here so each new application has the same starting point.
2. Paste the following prompt and the actual job description.

```text
Read skills/jd2tex/SKILL.md and follow it using my attached resume
or private/master.md. Return only the complete one-page LaTeX for this opening.

Job description
[paste the posting here]
```

3. Copy the code inside the response into a blank Overleaf project's main.tex. Compile with pdfLaTeX unless the source specifies a different compiler. Review dates, contact links and page breaks. Copy the PDF text into a plain text editor to check reading order.

For repeated use in other projects, copy the entire `skills/jd2tex` folder into your user skills directory (`~/.agents/skills/`). Start a new session in a compatible assistant and invoke `$jd2tex` with your master and a fresh posting. The skill doesn't store your resume between chats.

## Starting without a resume

Use this optional outline in private/master.md. Skip fields that do not apply.

```text
Name and contact
City, email, phone, relevant portfolio links
Education and credentials
Degree, institution, dates, graduation status, grade with scale
Experience and volunteering
Employer, title, dates, responsibilities, contributions, verified results
Projects or work samples
Name, purpose, personal contribution, tools, outcomes, link
Skills
Tools, methods, languages, proficiency if known
Other evidence
Awards, publications, leadership, certifications
Preferences
Language, sections to preserve
```

## Try three roles with the fictional sample

Use [the sample resume](skills/jd2tex/assets/resume.tex) as the candidate input in three separate runs.

| Opening | Expected emphasis |
| --- | --- |
| Reporting intern working with SQL, Excel and Tableau | Inventory dashboard first, SQL and Excel prominent. Leave Tableau out. |
| Backend intern building Java booking services | Room booking API first, Java prominent. Keep the candidate's actual degree. |
| Event assistant coordinating volunteers | Highlight scheduling and donation records. Preserve the count of 12 volunteers. |

The single-column layout is designed for text extraction. ATS behavior varies by employer. No ranking or interview outcome is guaranteed.

## Sharing safely

Keep candidate files and postings in `private/`. Git ignores that directory, but ignored files remain readable locally. Review staged files before publishing. Use fictional data in contributions.

Released under the [MIT License](LICENSE).
