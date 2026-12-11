# Student Request Portal

[![CI](https://github.com/maryam843/student-request-portal/actions/workflows/ci.yml/badge.svg)](https://github.com/maryam843/student-request-portal/actions/workflows/ci.yml)

A web portal where students send requests to their Head of Department, who reviews them in category queues and approves or rejects each one with a note, so every request has a clear status and a recorded decision. Built with Node.js, Express and MongoDB.

## Key results

- **75 automated tests,** all passing on GitHub Actions, which also runs a dependency audit and ESLint on every push.
- **Safe decisions:** if two decisions are sent on the same request at once, only one is saved.
- **Account security:** repeated wrong logins are blocked, and a password reset logs the user out everywhere.

**Tools:** Node.js, Express, MongoDB, Handlebars, bcrypt, helmet, csrf-sync, Multer, node:test, supertest, ESLint, GitHub Actions

## Data

- No external dataset. [scripts/seed.js](scripts/seed.js) creates made-up demo users and requests.
- `npm run demo` and the tests load it into an in-memory MongoDB, so nothing needs to be downloaded.

## Approach

1. Split the app into routes (`app.js`), rules (`business.js`) and database queries (`persistence.js`).
2. Two roles, student and Head of Department, checked on every page; a student only sees their own requests.
3. Each request joins its category queue with an estimated completion time based on working hours in Qatar.
4. Added protection against common attacks: hashed passwords, CSRF tokens, upload type checks and one-time reset links.
5. Tested every protection through the real HTTP stack in CI.

## Limitations

- Not deployed, and no real e-mail is sent; links are printed in the server console.
- One Head of Department sees all requests, and there is no audit trail of decisions.
- The login limit is kept in memory, so it resets when the server restarts.

## How to run

Node.js 22 or newer. The first run downloads a MongoDB binary, so it needs an internet connection.

```bash
npm ci
npm run demo      # serves the app on http://localhost:8000 with demo data
npm run lint && npm test
```

Demo logins (made-up accounts, password `Demo@1234`): `hod@example.com` (Head of Department), `sara@example.com`, `omar@example.com`, `lina@example.com` (students).

## Repo structure

```text
app.js                     Express app: security middleware, sessions, CSRF, uploads, routes, error handler
business.js                rules: registration, login, tokens, password reset, estimate, decisions
persistence.js             MongoDB access: indexes, queries, one-step decision, counts and queues
scripts/seed.js            demo data: 4 users, 15 requests
scripts/demo.js            one-command demo with an in-memory MongoDB
views/                     14 Handlebars pages and 2 layouts
public/                    own CSS and client script, CoreUI files under css/style.css and vendors/
test/                      12 test files and helpers.js
docs/screenshots/          screenshots of the two dashboards
eslint.config.js           ESLint configuration
.github/workflows/ci.yml   CI: install, audit, lint, test
.env.example               settings the app reads
LICENSE                    MIT licence for my own code
THIRD_PARTY_NOTICES.md     CoreUI credits and the files they cover
```

## Licence and credits

My own code is under the MIT licence ([LICENSE](LICENSE)). The page layout and styles are based on the CoreUI Free Bootstrap Admin Template 4 (MIT), and the icon sprite is from CoreUI Icons Free (CC BY 4.0); these files keep their own licences, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The demo data is made up and needs no citation.
