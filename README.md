# BVR_BudgetTracker

A web app that helps young professionals see where their money goes each month and whether they are staying within budget.

- **Student:** Bryslon Van Rooyen, 20231843
- **Project:** Project 1: Personal Budget Tracker
- **Repository:** https://github.com/bryslon-vr/BVR_BudgetTracker.git 
- **Live demo (optional):** [link, or "not deployed"]

![Dashboard](docs/dashboard.png)

## Features

- **Accounts:** register, log in and log out. Passwords are stored hashed, never in plain text.
- **Roles:** a normal **User** and an **Admin**, each with different permissions (see below).
- **Transactions:** record income and expenses with an amount, date, category and an optional note. Edit and delete them.
- **Categories:** create, rename and delete your own categories. A category that still has transactions cannot be deleted.
- **Budgets:** set a monthly budget per category and see spent vs remaining, with a progress bar.
- **Warnings:** a warning at 80% of a budget and another at 100%. They show on the budgets page, on the dashboard and straight after you save an expense that causes them.
- **Dashboard:** the current month's budget, income, expenses and balance, a spending-by-category chart, an income-vs-expenses chart for the last 6 months, and a category budgets list.
- **Filter and search:** filter transactions by date range, category, type and amount range, and search notes. Results are paged and show totals.
- **Admin statistics:** the admin sees usage statistics only (see below).
- **Stretch goal, CSV import:** import transactions from a CSV bank statement, with a preview and duplicate detection.
- **Responsive:** works on a laptop and a phone. On a phone the sidebar becomes a bottom tab bar.

## Tech stack

| Part | Tools |

| Server | Node.js 22 or newer, Express 5 |
| Pages | EJS templates, HTML, CSS, a little JavaScript |
| Styling | Bootstrap 5, Bootstrap Icons, own theme in `public/css/theme.css` |
| Charts | Chart.js |
| Database | SQLite through `better-sqlite3` |
| Security | `bcryptjs` (password hashing), `express-session`, `express-validator` |
| CSV import | `multer` (upload), `csv-parse` (reading) |
| Tests | Jest and Supertest |

Bootstrap, Bootstrap Icons, Chart.js and the Google font load from a CDN, so an internet connection is needed when you open the pages.

## Quick start (about 5 minutes)

You need **Node.js 22 or newer** (check with `node -v`). Download the LTS version from https://nodejs.org if you need it.

```bash
git clone [repository URL]
cd budget-tracker
npm install
npm run seed
npm start
```

Then open **http://localhost:3000**.

No `.env` file is needed to run it locally. The database file is created automatically, and `npm run seed` fills it with demo data.

### Demo logins

| Role | Email | Password |
|---|---|---|
| Admin | admin@budget.test | Admin1234! |
| User | jane@budget.test | Demo1234! |
| User | sam@budget.test | Demo1234! |

The demo users have 6 months of transactions, so the charts have data. Some budgets are close to or over their limit, so you can see the warnings straight away. You can also register your own account. New accounts start with a set of default categories.

> `npm run seed` **deletes everything** in the database and loads the demo data again. Use it to reset the app.

### Run the tests

```bash
npm test
```

There are more than 250 automated tests (unit tests and tests that use the real pages). They use an in-memory database, so they never touch your own data. For a coverage report use `npm run test:coverage`.

### Settings

All settings are optional when running locally. Copy `.env.example` to `.env` to change them.

| Setting | Default | What it does |
|---|---|---|
| `PORT` | 3000 | The port the app listens on |
| `SESSION_SECRET` | a development value | Signs the login cookie. **Required** when `NODE_ENV=production` |
| `DB_PATH` | `db/budget.sqlite` | Where the database file lives |
| `NODE_ENV` | not set | `production` turns on secure cookies |
| `AUTO_SEED` | not set | `true` loads the demo data at startup when the database is empty |

## Roles and permissions

| | User | Admin |
|---|---|---|
| Own transactions, categories, budgets, dashboard | Yes | **No** (403 page) |
| Import a CSV statement | Yes | No |
| Usage statistics page | No (403 page) | Yes |
| See any user's transactions | Only their own | **Never** |

The admin statistics page only shows totals and counts: number of users, new and active users this month, total transactions, transactions per month, and the most used category names. A category name is only shown when at least 2 different users have it, because custom names can be personal.

## Database

SQLite, four related tables (see `db/schema.sql`):

```
users 1 --- N categories
users 1 --- N transactions
users 1 --- N budgets
categories 1 --- N transactions
categories 1 --- N budgets
```

| Table | Main columns |
|---|---|
| `users` | id, name, email (unique), password_hash, role (`user` or `admin`), created_at |
| `categories` | id, user_id, name (unique per user, not case sensitive) |
| `transactions` | id, user_id, category_id, type (`income` or `expense`), amount (above 0), date (YYYY-MM-DD), note |
| `budgets` | id, user_id, category_id, month (YYYY-MM), amount_limit (above 0). One budget per user, category and month |

Rules enforced by the database itself:
- Deleting a user deletes their categories, transactions and budgets.
- A category that still has transactions cannot be deleted.
- Amounts must be above 0, and type and role only accept their allowed values.

## How the requirements are met

| Requirement | Where |
|---|---|
| Authentication with hashed passwords | `routes/auth.js` (bcryptjs, sessions) |
| At least two roles | `middleware/auth.js` (`requireRole`), User and Admin |
| Database with 4+ related tables and a seed script | `db/schema.sql`, `db/seed.js` |
| Server-side validation with clear messages | `express-validator` on every form, messages shown next to each field |
| At least 10 automated tests | `tests/` (Jest and Supertest) |
| Responsive interface | Bootstrap grid and `public/css/theme.css`; tested at laptop and phone widths |
| Runs from the README in under 10 minutes | Quick start above |

## Project structure

```
app.js                  The Express app: sessions, routes, error pages
db/                     schema.sql, index.js, seed.js, defaults.js
middleware/auth.js      Login and role checks
routes/                 auth, categories, transactions, import, budgets
utils/                  Budget warning rules, dashboard and admin queries,
                        transaction filters, CSV reader, month helpers
views/                  EJS pages and partials (layout, sidebar, top bar)
public/                 CSS, browser JavaScript for the charts, example CSV
tests/                  Jest tests
```

## CSV import

On **Transactions**, click **Import CSV**.

- The first row is a header with at least `date` and `amount`. Optional columns: `description` (or `note`), `category` and `type`.
- Dates can be `2026-11-05` or `05/11/2026` (day first).
- A negative amount is an expense and a positive one is income. Use a dot for cents and no thousands separators.
- You see a preview first. Rows with problems are listed with their line number. Rows you already have are skipped.
- Limits: 1 MB and 500 rows per file. An example file is on the import page (`public/example-statement.csv`).

## Security notes

- Passwords are hashed with bcryptjs. The login page gives the same message for an unknown email and a wrong password.
- The session cookie is `HttpOnly` and `SameSite=Lax`, and it is `Secure` in production. A new session is started at login.
- Every database query that uses user input uses parameters, never text joined into the SQL.
- Every route that reads or changes data checks that it belongs to the logged-in user. Another user's id gives a "not found" page.
- Forms refuse repeated or nested fields instead of crashing.
- Chart data is passed to the page as escaped JSON, so a category name cannot break the page.
- Uploaded CSV files are only read in memory, never saved or run.

## Known limitations

- Forms rely on the `SameSite` cookie setting and do not use separate anti-forgery tokens.
- Sessions are kept in memory, so everyone is logged out when the server restarts.
- The currency is fixed to rand (R).
- There is no password reset or email verification.
- After editing or deleting a transaction, the list returns to its unfiltered view.

## Deployment (optional)

The app can run on Render's free tier as a **Web Service**:

1. Push the project to GitHub and create a Web Service on Render from the repository.
2. Build command `npm install` and start command `npm start`.
3. Add these environment variables:

| Name | Value |
|---|---|
| `NODE_ENV` | `production` |
| `SESSION_SECRET` | a long random string (Render can generate one) |
| `DB_PATH` | `/tmp/budget.sqlite` |
| `AUTO_SEED` | `true` |

The repository's `.nvmrc` file asks Render for Node 22.

**Free tier limits:** a free Render service spins down after 15 minutes without visitors and takes about a minute to wake up. Its files are not kept when it restarts, redeploys or spins down. That means the SQLite database starts empty again each time. `AUTO_SEED=true` reloads the demo data when that happens, so the demo logins above always work, but **accounts or transactions you add on the live demo disappear**. For real use, the app would need a persistent database.

## Troubleshooting

| Problem | Fix |
|---|---|
| `npm install` says "Unsupported engine" | Install Node 22 or newer from https://nodejs.org |
| `better-sqlite3` fails to install on a Mac | Run `xcode-select --install`, then `npm install` again |
| "Address already in use" | Another program uses port 3000. Run `PORT=3001 npm start`. On a Mac, avoid port 5000 (AirPlay) |
| The pages have no styling or charts | The CDN could not be reached. Check your internet connection |
| You want a clean start | Delete `db/budget.sqlite`, then run `npm run seed` |
