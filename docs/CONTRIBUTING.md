# Contributing to Atlas Univerziteta

Contributions of any kind are welcome - bug fixes, new features, documentation, or tests. University data is contributed through the app itself, not through pull requests - see [In-App Data Contributions](#in-app-data-contributions). The JSON files in `server/JSON_files/` are the bootstrap dataset for development and e2e databases; the live dataset evolves only through approved in-app suggestions.

## Getting Started

1. Fork the repository and create your branch from `main`
2. Run `npm run install:all` to install dependencies
3. Set up your local environment:
   - Copy `server/.env.example` to `server/.env` and fill in a BetterAuth secret. The database URLs already point at the development database container, and the email and OAuth values can stay as placeholders: `RESEND_API_KEY` is only used in production, and real GitHub/Google credentials are only needed in production or to try OAuth login locally
   - Copy `webapp/.env.example` to `webapp/.env` and update `VITE_API_URL` if needed
4. Set up the databases:
   - Run `npm run db:up` to start the development database in Docker (or use a native PostgreSQL, see [SETUP.md](./SETUP.md#native-postgresql)), then `npm run db:setup` to initialize it
   - Server tests need no database setup - the suite creates its own temporary databases from `TEST_DATABASE_URL` (the user just needs `CREATEDB` rights)
   - E2E tests need no database setup either - the suite creates, resets, and seeds its own `uniatlas_e2e` database; just install the browser once with `npm run install:browsers`
5. Make your changes, write tests where appropriate, and ensure the full test suite passes (`npm run test:all`)
6. Open a pull request referencing any related issues

## Email Confirmation in Development

In development and test modes, the server skips sending real emails and logs the confirmation link to the console instead. You can click it directly to confirm the account - no `RESEND_API_KEY` needed.

In production, emails are sent via [Resend](https://resend.com). The default sender (`onboarding@resend.dev`) is Resend's shared test domain and can only deliver to the Resend account owner's email. To send to any user, verify a custom domain in the Resend dashboard and set `RESEND_FROM_EMAIL` in the server environment.

## Guidelines

- Never commit secrets, API keys, or `.env` files
- All data must come from verifiable and/or official sources
- Keep commits focused; use conventional prefixes: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`, etc.
- Write tests for new features or bug fixes
- Run `npm run test:all` locally before pushing to ensure all tests pass
- Follow existing code style and patterns in the codebase

## Dependencies

The root, `server/`, `webapp/` and `e2e/` each have their own `package.json`, lockfile and `.npmrc`. The `.npmrc` sets `strict-allow-scripts=true`, so an install fails with `ESTRICTALLOWSCRIPTS` when a package has an install script that `allowScripts` in that directory's `package.json` does not cover, instead of skipping the script silently. Approvals are pinned to a version, so each new version of such a package needs a fresh review.

To review and approve a script, in the directory whose install failed:

```bash
npm ci --ignore-scripts               # install without running any script
npm install-scripts ls                # list the scripts nobody has reviewed yet
npm install-scripts approve <package> # approve the installed version
npm ci                                # install again, running the approved scripts
```

Then commit the changed `package.json`. A package that works without its script can be denied instead with `npm deny-scripts <package>`; `fsevents`, which is installed only on macOS and ships prebuilt, is denied in `server` and `webapp`.

### Dependabot

Dependabot opens update pull requests, configured in `.github/dependabot.yml`:

- npm packages monthly: Prisma in one group, without majors (upgraded by hand), the other minor and patch updates in another, and one pull request for each other major, except TypeScript majors, which wait until typescript-eslint supports them
- GitHub Actions monthly
- the server's Node image and the Postgres image weekly, without majors

npm and Actions updates wait 7 days after a release.

A Prisma update fails CI, because its install scripts are approved per version. Review and approve them on the pull request's branch:

```bash
gh pr checkout <number>
cd server
npm ci --ignore-scripts
npm install-scripts ls
npm install-scripts approve prisma @prisma/engines
npm ci
git commit -am "build(deps): approve prisma install scripts"
git push
```

After someone else pushes to a Dependabot pull request, Dependabot no longer rebases it by itself, so merge it soon after.

## In-App Data Contributions

Data contributions happen in the Atlas Univerziteta app - suggestions are reviewed by admins and applied to the live dataset there. Use the workflow below:

1. Create an account and confirm your email.
2. Log in and open `/improve-data`, or use "Suggest a correction" on a university or faculty page.
3. Submit a suggestion to create, edit, or delete a university entity (University, Faculty, Study Program, or Track).
4. Your suggestion is stored as a pending change.
5. Admin users review pending changes and either approve or reject them.

Notes:

- Approved suggestions are applied to the live university dataset by admins.
- Approving a deletion also removes everything nested under the entity (a
  university's faculties, their study programs, and their tracks).
- You can remove your own pending suggestion before review from the pending changes list in the dashboard.
- To report a bug or a data problem on GitHub instead, use "Report an issue" in the site's footer; it opens this repository's issue templates.

## Contributing a Whole University (JSON)

Besides single-item suggestions, the app accepts a whole university in one submission: the university together with its faculties, their study programs, and their tracks. There are two ways to build one, and both are stored as one pending change and reviewed as one unit: an admin approves everything or declines everything.

- In the "Propose changes" tab, a create suggestion can nest children directly: add faculties to a university, study programs to a faculty, and tracks to a study program with the add buttons under the form.
- In the "Add university or faculty (JSON)" tab, paste or load the same structure as JSON, validate, check the preview, and submit.

You can also start one level lower: pick Faculty as the item type, choose the university it belongs under, and submit a faculty with its study programs and tracks.

The JSON mirrors the structure of the seed files. Children live in `faculties`, `studyPrograms`, and `tracks` arrays, and each level takes the same fields as the single-item form:

- University: `name`, `city`, `country` (a country code the platform supports, such as `BIH` or `SRB`), and `ownership` (`PUBLIC`, `PRIVATE`) are required; `entity` is required for countries divided into subdivisions and rejected for the rest - currently only BIH (`FBIH`, `RS`, `BD`); `acronym`, `foundedYear`, `website`, `address`, `phone`, and `email` are optional.
- Faculty: `name` is required; `city`, `website`, `address`, `phone`, and `email` are optional.
- Study program: `name` and `cycle` (`FIRST`, `SECOND`, `THIRD`, `INTEGRATED`, `VOCATIONAL`, `SPECIALIST`) are required; `durationYears`, `ects`, and `languages` are optional. `languages` lists the languages the program is taught in as ISO 639 codes, each at most once: `bs`, `hr`, `sr`, `cnr` (Montenegrin), `sq`, `mk`, `sl`, `en`, `de`, `fr`, `it`, `ru`, `tr`, `ar`, `hu`, `el`, `es`. List the languages of instruction only, not a language the program teaches as its subject.
- Track: `name` is required; `ects` and `durationYears` are optional.

Example:

```json
{
  "name": "Example University",
  "city": "Sarajevo",
  "country": "BIH",
  "entity": "FBIH",
  "ownership": "PRIVATE",
  "faculties": [
    {
      "name": "Faculty of Example Studies",
      "studyPrograms": [
        {
          "name": "Example Program",
          "cycle": "FIRST",
          "durationYears": 3,
          "ects": 180,
          "languages": ["bs", "en"],
          "tracks": [{ "name": "Example Track" }]
        }
      ]
    }
  ]
}
```

Rules the validator enforces:

- Sibling names must be unique: faculty names within a university, study program name and cycle pairs within a faculty, and track names within a study program. These mirror the database constraints, so an approved submission cannot half-fail.
- A submission can hold at most 800 items in total, and the request body at most 512kb.
- Unknown fields are rejected. Seed-only fields (`dataSourceUrl`, `lastModified`, `accreditationFrom`, `accreditationTo`, `authority`, `isUniversityLevel`) are not accepted in contributions.

If an approved submission collides with existing data, for example a university with the same name already exists, nothing is applied, the suggestion stays in the queue, and the admin sees which name collided.

## Reporting Issues

For bugs or feature requests, open a GitHub issue. For security vulnerabilities, email <goran1010jovic@gmail.com> instead of opening a public issue.
