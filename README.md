# Apply Desk

A local web app for a job search across countries: Germany, other EU countries, the UK, French-speaking regions, and remote roles. Paste a job link and it:

1. **reads the posting** (LinkedIn, StepStone, Personio, Greenhouse and most career pages),
2. **labels the language requirement** against the languages you set (for example "English (fluent), German (basic)"): *Language OK* (workable in your languages), *Language a plus* or *Language required* (another language such as German, Dutch or Spanish is a plus or required), with the CEFR level for German postings (A1–C2),
3. **reads the location:** city, country, work mode (*remote*, *hybrid*, *on-site*, or not stated) any explicit visa-sponsorship or right-to-work line, and the salary when the posting states one (highlighted in gold in the list), and sorts the job into a track: *AI, Data & BI* or *Java, Angular & Software*,
4. **scores the match** against your base resume and lists the key requirements and keywords,
5. **writes a tailored, ATS-friendly resume** from your base resume, without inventing experience, and notes the gaps to cover in a cover letter,
6. **makes an A4 PDF** of every tailored resume automatically,
7. **checks whether postings are still open:** once a day automatically, or with **Check postings**. Jobs you haven't applied to move to *Posting closed* when the employer closes them,
8. **prepares the application folder:** **Application folder** on the tailored resume copies its PDF to `applied/<Company>/` and writes a one-page cover letter (HTML and PDF) from your resume, without inventing anything. A folder you made earlier for the same company is reused, and a cover letter already in the folder is kept unless you click **Rewrite cover letter**,
9. **tracks the application:** applied date, replies (interview, rejection, offer), response rate, and a follow-up reminder after 14 days without an answer.

Everything runs on your own machine. Your resume and application data never leave it, except for the text sent to Claude for analysis.

## Who it's for

Anyone running a serious job search who wants one place for it, especially across countries and languages. Set your city and languages once, and every posting is labeled for *you*. You need a Claude subscription with Claude Code: the app uses it for the analysis and the writing, so there's no API key and no extra cost per job.

## Filtering the list

The stage strip (All jobs, To apply, Waiting, ...) picks the stage. Above the list, next to **Sort**, the track, location and company filters narrow it further:

- **Country** (shown once jobs from more than one country are on the desk) and **City**, each listing the values with their job counts, most common first. Picking a country narrows the city list.
- **Company:** one company's jobs, listed with job counts like the location filters. Spellings that differ only in case or a legal form ("Sport Alliance" and "Sport Alliance GmbH") count as one company; jobs with no company name only show under *All companies*.
- **Work mode:** *Any*, *Remote only*, or *Remote or hybrid*.
- **Track:** *All tracks*, *AI, Data & BI* (data engineering, analytics engineering, BI, data analysis, ML/AI) or *Java, Angular & Software* (backend, full stack, frontend, Java/Spring, Angular). The analysis sets each job's track; a role that mixes both gets the one that matches most of its day-to-day work. Each job shows its track as a chip in the list and on the job page.

The filters combine with the stage and the sort, the stage counts follow them, and the choice is remembered in the browser. Jobs analyzed before these features can be filled in from the job page (**Check** next to "Location and work mode not checked yet", or **Set track**), which asks Claude only for the missing fields.

## How it works

```
Browser (localhost:4317)            Node.js server (server.js)
public/app.js  ── HTTP/JSON ──►     ├─ fetches postings (LinkedIn guest pages, JSON-LD JobPosting, HTML fallback)
public/cv.js   (shared renderer)    ├─ claude -p  → labels jobs and writes resumes (Claude Code, your subscription)
                                    ├─ Gotenberg (Docker) → HTML-to-PDF
                                    └─ data/db.json (local storage, written atomically)
```

- **No dependencies:** plain Node.js (`http`, `fs`, `child_process`) and plain HTML/CSS/JS. Nothing to `npm install`.
- **Claude through Claude Code:** analysis and resume writing run through `claude -p` with structured prompts and no tools enabled. They use your Claude subscription, so no API key is needed.
- **Shared resume renderer:** `public/cv.js` is used by the browser preview and by the server's PDF generation, so the preview always matches the PDF.

## Install

It runs on **macOS** and **Linux**. On **Windows**, use it inside [WSL](https://learn.microsoft.com/windows/wsl/install) (Ubuntu): it hasn't been tested on plain Windows. It takes about 15 minutes the first time.

### What you need

| Tool | Why | Required? |
|---|---|---|
| **Node.js 18 or newer** | Runs the app | Yes |
| **Claude Code**, with a Claude subscription | Reads the postings and writes the resumes | Yes |
| **Docker Desktop** | Turns resumes and letters into PDFs (Gotenberg) | Only for PDFs: everything else works without it |

### Step 1: Install Node.js

Download the **LTS** version from [nodejs.org](https://nodejs.org) and install it. Then open a terminal (on macOS: the **Terminal** app) and check:

```sh
node -v
```

It should print a version like `v22.x`. Anything from `v18` up is fine.

### Step 2: Install Claude Code and log in

```sh
npm install -g @anthropic-ai/claude-code
claude
```

The first time, `claude` asks you to log in with your Claude account. Once you see its prompt, type `/exit`. The app uses this login, so you don't need an API key. See the [Claude Code docs](https://docs.claude.com/en/docs/claude-code/setup) for other ways to install it.

### Step 3 (for PDFs): Install Docker Desktop and start Gotenberg

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and open it. Then run this **once**:

```sh
docker run -d --name gotenberg --restart unless-stopped -p 127.0.0.1:3000:3000 gotenberg/gotenberg:8
```

It downloads Gotenberg (a few hundred MB) and starts it. From then on, it starts by itself whenever Docker Desktop is open.

### Step 4: Download the app

With git:

```sh
git clone https://github.com/syrinenasr/apply-desk.git
cd apply-desk
```

Without git: on the [GitHub page](https://github.com/syrinenasr/apply-desk), click **Code → Download ZIP**, unzip it, and in the terminal go into the folder (`cd ` followed by the folder's path; you can drag the folder into the terminal window to paste its path).

There's nothing to `npm install`: the app has no dependencies.

### Step 5: Start it

```sh
npm start
```

You should see `Apply Desk → http://localhost:4317`. Open that address in your browser. Keep the terminal open while you use the app; press `Ctrl + C` to stop it. Next time, just `cd` into the folder and run `npm start` again.

### Step 6: Set up your profile

Click **Base resume**:

1. Paste your resume as plain text.
2. Fill in your years of experience, **where you live** (e.g. "Munich, Germany") and **your languages with their levels** (e.g. "English (fluent), French (fluent), German (basic)"). The language labels and the location reading use them.
3. Save, then paste your first job link in **Job link**.

### If something goes wrong

| Problem | Fix |
|---|---|
| `node: command not found` | Node.js isn't installed, or the terminal was open before you installed it. Close the terminal, open a new one, try again. |
| "The `claude` command wasn't found" | Do step 2 again, then restart the app. If Claude Code is installed somewhere else, start the app with `CLAUDE_BIN=/path/to/claude npm start`. |
| Analysis fails right away | Run `claude` in a terminal: you may need to log in again. |
| "Gotenberg isn't running" when making a PDF | Open Docker Desktop. If it's open, run `docker start gotenberg`. |
| `EADDRINUSE` on start | The app (or something else) already uses port 4317. Close the other terminal running it, or start on another port: `PORT=4318 npm start`. |
| A job page can't be read | Some sites block automatic reading. Paste the posting's text into the **Job description** box, with the link. |

## Options

| Variable        | Default                 | What it does                                   |
| --------------- | ----------------------- | ---------------------------------------------- |
| `PORT`          | `4317`                  | Port to serve on                               |
| `CLAUDE_MODEL`  | (Claude Code default)   | Model for Claude Code, e.g. `sonnet` for speed |
| `CLAUDE_BIN`    | `claude`                | Path to the Claude Code CLI                    |
| `GOTENBERG_URL` | `http://localhost:3000` | Where Gotenberg is listening                   |
| `POSTING_CHECK` | `on`                    | Set to `off` to turn off the daily automatic posting check |

Example: `CLAUDE_MODEL=sonnet npm start`

## Your data

| Path | Contents | In git? |
| --- | --- | --- |
| `data/db.json` | Base resume, jobs, analyses, tailored resumes, replies | No (`.gitignore`) |
| `resumes/` | Generated PDFs, e.g. `Firstname-Lastname_Resume_Company.pdf` | No (`.gitignore`) |
| `applied/` | One folder per company: the resume you sent and the cover letter | No (`.gitignore`) |

Back up `data/db.json` by copying it somewhere safe.

## Project structure

```
server.js          API routes, storage, Claude calls, posting fetchers, PDF generation
public/index.html  Page layout and styles
public/app.js      Browser app: state, rendering, tracking actions
public/cv.js       Resume renderer shared by the browser and the server (Markdown → ATS-friendly HTML)
```

## Notes

- **Posting checks** look at jobs you might still apply to and applications waiting for an answer, one request every few seconds. A posting counts as closed only on clear evidence: "no longer accepting applications" (or similar wording, in English or German), a 404/410, or an expired `validThrough` date. A rate limit or bot check counts as "couldn't check", never as closed, and stops the run until later.

- The server listens on `127.0.0.1` only, so it isn't reachable from other devices on your network.
- LinkedIn postings are read from LinkedIn's public guest job pages, one link at a time, when you add a job. Check that this fits the terms of the sites you use.
- The language labels and match scores are Claude's judgment of the posting text. Check the posting before you apply.

## License

[MIT](LICENSE). Free to use, change and share.
