# Folio

**The resume builder that's actually free.**

No sign-up. No watermark. No "upgrade to download" after you've typed everything in.

**[Try it live →](https://folio-resumes.vercel.app)** · [See an example](https://folio-resumes.vercel.app/builder?example) · [Job match demo](https://folio-resumes.vercel.app/builder?example&view=job)

![Switching the example resume between templates and heading colours in the Folio editor](docs/demo.gif)

## You know how this goes

You find a "free" resume builder. You spend 40 minutes getting every bullet right. You hit **Download**.

*That'll be $24.99 a month.*

Folio just gives you the file.

| | Folio | Most resume builders |
| --- | --- | --- |
| Downloading your resume | Free PDF and Word, no watermark | Usually paid, or watermarked |
| Getting started | No account. Just start typing | Sign-up required |
| Job match and keywords | Free | Paid plans |
| AI writing help | Free daily, never invents facts | Paid, and known to inflate claims |
| Where your resume lives | In your own browser | On their servers |

## Nine templates. All of them get read.

![The example resume in each of the nine templates in turn: Classic, Modern, Executive, Compact, Serif, Academic, Minimal, Bold and Elegant](docs/templates.gif)

Classic, Modern, Executive, Compact, Serif, Academic, Minimal, Bold and Elegant. Pick one from a gallery that previews **your** resume, not a stock one, then make the headings your colour.

Every template is ATS-safe: one column, real text and standard headings. An ATS (applicant tracking system) is the software most companies run your resume through before a human ever sees it. If it can't read your resume, nobody reads it.

## Write it like a doc

- **Edit right on the page.** Click any line and type. Bold, italic and underline work too. Enter splits a bullet, Backspace joins it back, and Alt+Up or Alt+Down moves it
- **Move whole sections** with the arrows next to each heading, or rename them ("Profile" instead of "Summary")
- **Know when it fits.** The preview shows a real Letter or A4 page and says "Fits on 1 page". The PDF comes out the same
- **Fit it on one page** with text size and spacing controls
- **Add any section:** certifications, awards, volunteering, languages, or your own
- **Clean links.** LinkedIn and GitHub show as short labels that still open the full address. Switch to full addresses for job portals that need them
- **Catches typos in your details:** warnings for phone numbers, emails, links and dates that look wrong
- **One resume per job type.** Duplicate, rename, undo, autosave
- **Backup file.** One file holds every resume, so you can keep them safe or open them on another device

## Get past the bots

![Job match: the score counts up to 75%, then climbs to 88% and 100% as GraphQL and Jest are typed into skills](docs/job-match.gif)

- **Resume score:** out of 100, and every point is explained. No mystery number. Upload an old resume to score it in seconds
- **Job match:** paste a job posting and see your match score, the keywords you have, and the ones you're missing, live as you type. It understands short forms ("JS", "ML", "K8s")
- **ATS check:** 15 weighted checks covering contact details, education, dates, bullet formatting, skills, summary, action verbs, numbers and bullet length. Each one passes, warns or needs fixing, and tells you how to fix it. You can also see the exact plain text a tracking system pulls from your PDF

## Download it. Actually.

- PDF with real, selectable text (tested: every template reads back cleanly)
- Word (.docx) for portals that ask for it
- Cover letter as PDF or Word

## Tech stack

| Area | Tools |
| --- | --- |
| App and UI | [Next.js](https://nextjs.org) 16, [React](https://react.dev) 19, [TypeScript](https://www.typescriptlang.org), [Tailwind CSS](https://tailwindcss.com) 4 |
| PDF and Word | [@react-pdf/renderer](https://react-pdf.org) for PDF, [docx](https://docx.js.org) for Word, [JSZip](https://stuk.github.io/jszip) for backup files |
| Reading uploads | [unpdf](https://github.com/unjs/unpdf) for PDF text, with Word files read as zipped XML |
| AI | [Groq](https://groq.com) open models; [Vercel AI Gateway](https://vercel.com/ai-gateway) when no Groq key is set |
| Rate limiting | [Vercel Firewall](https://vercel.com/docs/vercel-firewall) for bursts, plus a daily count per address in [Upstash Redis](https://upstash.com) shared by every server instance |
| Error monitoring | [Sentry](https://sentry.io) for crashes in the browser and server, and for AI failures people would notice. Errors only: no tracing, no session replays, no resume text |
| Testing | [Vitest](https://vitest.dev) for unit tests, [Playwright](https://playwright.dev) for browser tests, [axe](https://github.com/dequelabs/axe-core) for WCAG 2.2 AA accessibility checks on every page, menu and dialog, in both themes |
| Quality and hosting | ESLint, GitHub Actions for checks, [Vercel](https://vercel.com) for hosting |

## How it works

![An animated diagram of how Folio works, in five scenes: typing saves in your browser; an AI button sends only that text to an API route on Vercel, which checks the daily limit in Upstash Redis and asks Groq; PDF and Word files are made in the browser; errors go through Folio's own tunnel to Sentry without resume text; and a push to main starts CI and a Vercel build independently](docs/architecture.svg)

Folio is a [Next.js](https://nextjs.org) app. The editor runs entirely in the browser: resumes are saved in browser storage, and PDF and Word files are made on your device. The only server code is a few small API routes. Each sends the text for one AI action to [Groq](https://groq.com) (or Vercel AI Gateway) and returns the result, after checking the daily limit in [Upstash Redis](https://upstash.com). Errors are reported to [Sentry](https://sentry.io) through Folio's own `/sentry-tunnel` route, without resume text. A push to `main` starts GitHub Actions checks and an independent [Vercel](https://vercel.com) build. Vercel deploys when its own build succeeds, even if CI checks fail.

Big pieces are folders of small files, each with an `index.ts` that's the only thing the rest of the app imports.

```
app/                         Pages: home, editor (/builder), examples, privacy, terms, and the /api AI routes
app/styles/                  Colours and light mode, every transition, and the Optimize effect
components/builder/          The editor page: layout, top bar, preview pane, cover letter editor, dialogs
components/builder/editor/   The form, one file per kind of section (jobs, projects, education, added ones)
components/builder/header/   The top bar and its menus: your resumes, More, and Download
components/builder/use*.ts   Hooks for the resumes, undo and autosave (useResumeLibrary) and Optimize (useOptimize)
components/resume/           Resume page (editable like Word), page-break preview, ATS check, job match, Optimize
components/resume/page/      The parts of the resume page: sections, bullets, contact line, each kind of entry
lib/resume/                  The resume: its shape, new and sample resumes, safe loading, sections, skills
lib/ats/                     The plain text screening software reads, the ATS checks and score, and "Fix automatically"
lib/examples/                The example resumes, one file per job
lib/importer/                Resume import: the prompt, reading the AI's answer, and sorting links
lib/export/                  PDF (react-pdf, in export/pdf/) and Word (docx) generation
lib/rich.ts                  Bold, italic and underline in resume text, and the plain words for everything else
lib/templates.ts             How each template looks and its heading colour, shared by preview, PDF and Word
lib/optimize.ts              Optimize: the AI prompt, the fact check on its answer, layout fitting and the change list
lib/jobmatch.ts              Job keyword extraction prompt and live matching
lib/enhance.ts               AI enhance rules, response cleanup, daily limit
lib/coverletter.ts           Cover letter and fact-check prompts
lib/library.ts, backup.ts    Multiple resumes, and backup files with every resume
lib/storage.ts               Browser storage
lib/server/ai.ts             The AI provider call shared by every route: retries when it's busy, the daily limit per address, and reporting failures
lib/sentry.ts                Error reporting settings: what Sentry may and may not collect
e2e/                         Browser tests (Playwright) that click through the built app, including accessibility checks
```

## Feedback

Found a bug or have an idea? Use **Send feedback** in the app, or [open an issue](https://github.com/AryanLanke/folio/issues/new).

## License

[MIT](LICENSE)
