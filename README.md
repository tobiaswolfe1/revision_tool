# Revision Tool

A revision app built with Next.js App Router, TypeScript, Tailwind CSS and Zod. Turn a topic or pasted notes into editable flashcards or quizzes, and keep a personal notebook with saved pages, folders and uploaded files. Revision sets and practice progress use browser storage; notebooks use account-based server storage.

## Run locally

Use Node.js 22.18+ (or a newer supported LTS) and npm.

```sh
npm ci
npm run dev
```

Open http://localhost:3000. On Windows PowerShell, use `npm.cmd` if your execution policy blocks `npm.ps1`.

**No API key is needed for demo mode.** The app defaults to a clearly labelled, fixed GCSE Biology photosynthesis lesson when no key is configured. Choose flashcards or a quiz, create the demo draft, edit it, save it and complete a session. Demo content is not generated from your notes. Its subject, notes and Quick recall difficulty are fixed; format and item count can be changed.

## Enable Gemini

1. Copy [.env.example](./.env.example) to `.env.local`.
2. Set `GEMINI_API_KEY` to your Gemini API key. Never use a `NEXT_PUBLIC_` prefix or commit the key.
3. Restart the development server and switch off Demo mode.
4. Enter the subject, topic, level and optional notes; choose a format, difficulty and count, then generate.

The server uses Gemini `gemini-3.5-flash-lite` through its REST API with structured output, following the [Gemini model documentation](https://aistudio.google.com/docs/models/gemini-3.5-flash-lite) and [response-format reference](https://aistudio.google.com/api-reference/generate-content). You need an API key with model access and available quota. The browser calls only our [server route](./src/app/api/generate/route.ts); credentials never go to the browser. Notes are sent to Google's Gemini service only when you submit in Gemini mode. The app does not log notes, raw model responses or API keys. Notes are not saved in local storage.

With notes supplied, the prompt instructs Gemini to use only those notes and report insufficient information rather than invent answers. With only a topic, it requests established knowledge at the chosen level. AI output remains a draft: validation checks structure, not factual truth, so check it against a trusted source. Exam-style means generated reasoning questions, not official exam-board past papers.

## Use the app

- **Create:** enter a subject/topic/level and optional notes; select flashcards or quiz, Quick recall/Application/Exam-style, and 3–10 items.
- **Review:** edit every question, answer, option, correct answer and explanation; remove unwanted items before saving. Save validates the edited draft again.
- **Practise:** reveal flashcards and choose Know it, Nearly or Review again. For quizzes, choose an option and read the correct answer and explanation. Complete a session to save a score and a list to revisit.
- **My Topics:** search saved sets, reopen for practice, see session counts and latest results, or delete a set after confirmation.
- **Notes:** create an account or log in, confirm the code sent to your email, then write and save pages, organise folders, search your notebook, and upload/download files. Move pages and files between folders. Deleting a folder moves its contents to Unfiled. Pages use explicit Save, show unsaved changes and warn before discarding edits. Conflicting edits from another tab are rejected rather than overwritten.

## Set up student accounts and email verification

1. Copy [.env.example](./.env.example) to `.env.local` if needed.
2. Create a Resend API key and set `RESEND_API_KEY`. Verify your sending domain in Resend and set `EMAIL_FROM` to an address on that domain. Resend sandbox senders can have recipient restrictions.
3. Set `APP_URL` to the exact origin students open, such as `http://localhost:3000` locally or `https://revision.example.com` when deployed. Restart after changing configuration.
4. Open `/notes` (or **Notes** in the sidebar). Register with an email, a username of 3–30 letters/numbers/underscores and a password of at least 12 characters. Enter the emailed six-digit code. Subsequent sign-ins accept either email or username and require a fresh email code.

Codes expire after 10 minutes and allow five attempts. Resending invalidates the previous challenge. Email requests and credential attempts are rate limited. No session or notebook access is granted until verification succeeds. Missing email configuration or delivery failure shows an error; there is no development code exposed on screen or in logs. Passwords use salted scrypt; session tokens and browser-bound email challenges are stored as hashes. Session cookies are HttpOnly, SameSite=Lax and Secure on an HTTPS `APP_URL`, and expire after seven days. Log out revokes the server session. Use HTTPS for a deployed app.

Accounts, notes, folders, file metadata and uploaded bytes are stored in a private SQLite database under `DATA_DIRECTORY` (default `.data`, excluded from Git). Every notebook operation and file download checks the current account on the server; files download as attachments. Each account can keep 100 folders, 500 pages (up to 100,000 characters per page) and 500 files, with a 10 MB limit per file and 100 MB total file storage. Notes are plain text. Uploads are stored for later download, not imported into the editor or sent to Gemini. Resend receives the recipient email and verification code, not notebook content.

This storage needs a Node.js host with a persistent private disk and one shared database location. Ephemeral/serverless disks and independent replicas do not provide durable shared storage; use a managed database/object store before targeting those environments. Back up the entire data directory with the app stopped, and protect it using host permissions. Deleting the directory deletes all accounts and notebooks. There is no password reset, account recovery or email change flow yet; retain access to the registered email and password.

## Browser storage and privacy

Saved revision sets and practice progress live only in `localStorage` under `revision-tool:v1` on the current browser, device and origin. **Those sets do not sync between devices and are not linked to student accounts.** Clearing browser data, using private browsing, or changing the local hostname/port can make saved sets unavailable. The separate Notes notebook is linked to the verified student account and persists on the server. No analytics or automatic backup service is included.

Missing storage starts with an empty state. Stored data is validated with a versioned Zod schema. Malformed/unsupported data is left untouched and saving is blocked until the user explicitly confirms a reset. Blocked storage and quota errors show a useful message without claiming the save succeeded. Storage changes in another tab trigger a reload of the saved data; simultaneous writes in multiple tabs are last-write-wins. At most 200 sets can be saved. Session progress is saved when a session is finished; an interrupted session must be restarted.

## Quality checks

```sh
npm run lint
npm run typecheck
npm test
npm run build
npm start
```

Run `npm run build` before `npm test`. Integration tests use isolated production servers and Playwright to cover existing demo flows plus account creation, email/username login, mandatory verification, expired/replayed/exhausted challenges, notebook editing, folder management, upload/download, persistence, conflict handling and cross-account access rejection. The notes test server preloads a test-only mock of the Resend fetch call and stores test data in a temporary directory; production includes no mail bypass. Desktop and mobile notebook screenshots are written to `test-results`. Install the test browser once with `npx playwright install chromium` if needed. Tests never call Gemini or send real email.

## Folder structure

```text
src/app/                 Pages, layout, styling and server API route
src/components/          Creation form, editor, shared shell, topics and practice
src/lib/schemas.ts       Shared request, material and saved-data validation
src/lib/demo.ts          Fixed sample notes and revision content
src/lib/storage.ts       Versioned browser-storage reads and writes
src/lib/server/          SQLite, password/session/email auth and HTTP helpers
src/app/notes/           Account-protected notebook
src/app/login/           Registration, login and email verification
tests/                  End-to-end demo and API checks
```

## MVP limits and future work

Subscriptions and deployment setup are not included. Revision sets can be edited before their first save; editing existing saved revision sets is not included. Progress records completed session count, latest score and items to revisit, rather than a full history or spaced-repetition schedule. Notebook authentication has database-backed rate limits (including a server-wide cap that does not trust forwarding headers); a large deployment needs a shared rate limiter. The separate Gemini generation route has input limits and a timeout but remains unauthenticated, so add access control and abuse protection before making an API-key-backed server publicly accessible. Provider quota, network availability and model access can affect Gemini generation. Live Gemini generation and real email delivery need configured provider keys and should be checked separately.

This project has not been deployed. Notebook data remains available across app restarts while its configured data directory is retained.
