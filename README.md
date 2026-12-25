# SaaS Project Management Tool: API

**The backend for a project management app where each company gets its own private workspace.**

A company signs up, creates a workspace and invites its team. Inside it, people run projects, assign and submit tasks, comment, and hold video meetings. Paid features are unlocked with a monthly subscription.

This repository is the Laravel API. The website is in [SAAS-project-management-tool-frontend](https://github.com/Emediong-Etuk/SAAS-project-management-tool-frontend).

## What it does

| Area | Features |
| --- | --- |
| Accounts | Email sign-up with a one-time code, Google and GitHub sign-in, password reset, profiles |
| Workspaces | Create a company workspace, upload a logo, invite members by email, remove members, view a dashboard |
| Projects | Create, update and delete projects, add members, assign a project manager, track status |
| Tasks | Create, assign, search and complete tasks, and submit files against them |
| Teamwork | Comments, mentions and in-app notifications |
| Meetings | Start, join and end a video meeting for a project |
| Billing | Free and Pro plans, card payments, cancellation and a daily expiry check |
| Admin | Total revenue, workspace count and user count |

## How it works

```mermaid
flowchart LR
  A[Request] --> B[Middleware: which workspace, which user]
  B --> C[Policy: is this allowed?]
  C --> D[Controller]
  D --> E[Service: business rules]
  E --> F[Repository: database queries]
  E --> G[Flutterwave, Amazon Chime, Amazon S3, email]
```

| Part | Built with |
| --- | --- |
| Framework | Laravel 12 on PHP 8.4 |
| Sign-in | Laravel Sanctum tokens, Laravel Socialite for Google and GitHub |
| Database | PostgreSQL |
| Payments | Flutterwave |
| Video meetings | Amazon Chime SDK |
| File storage | Amazon S3 |
| Tests and code style | Pest and Laravel Pint |
| Hosting setup | Docker, with a Render config |

## How it was built

The commit history runs from September 2025 to July 2026. Each large feature was built on its own branch, then merged by pull request.

**1. Foundations (September 2025).** Users, workspaces, projects and tasks came first. A workspace is called a *tenant* in the code. All companies share one database, and records carry a `tenant_id`. The user, project, task and comment models add a filter for the signed-in person's workspace to their queries, so each feature doesn't have to remember to.

**2. A layered structure.** Controllers stay thin and hand work to a service, which holds the rules. Services use repositories for database queries. Outside providers sit behind interfaces (`SubscriptionPaymentInterface` and `AWSChimeInterface`), so one can be swapped without rewriting the features that use it.

**3. Subscriptions (October to November 2025).** Card details are encrypted before they go to Flutterwave, and the customer confirms with a one-time code. Flutterwave then notifies the API by webhook. A background job looks the payment up with Flutterwave before marking it successful. A daily task checks plans that expire that day.

**4. Permissions (December 2025).** Laravel policies check two things for most changes: whether the user is on the Pro plan, and whether they are a workspace admin or project manager.

**5. Meetings and notifications (December 2025).** Project managers and admins can open an Amazon Chime meeting for a project, and only that project's members can join. In-app notifications followed.

**6. Everyday teamwork (January 2026).** Task submissions, search and task assignment were added, followed by feature tests across the API.

**7. Dashboards and social sign-in (January to February 2026).** This stage added the workspace and admin dashboards, comment mentions, and Google and GitHub sign-in.

**8. Deployment (March 2026).** The feature branches were merged, and the app was packaged with Docker and set up for Render. The container runs any new database migrations each time it starts.

**9. Connecting the website (June to July 2026).** Most of this work was making the API and website work together from different addresses: cross-origin rules, sign-in redirects and session handling. Company logos also moved to Amazon S3.

## Run it yourself

You need PHP 8.4.1 or later, Composer and PostgreSQL.

**1. Get the code**

```bash
git clone https://github.com/Emediong-Etuk/SAAS-Project-Management-Tool.git
cd SAAS-Project-Management-Tool
composer install
cp .env.example .env
php artisan key:generate
```

**2. Point `.env` at PostgreSQL.** The example file is set to MySQL, but one migration doesn't run there. Create an empty database, then change these lines:

```bash
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=saas_project_management_tool
DB_USERNAME=your-username
DB_PASSWORD=your-password
```

**3. Create the tables and starter data.** This adds the Free and Pro plans, plus lists of occupations and skills:

```bash
php artisan migrate --seed
```

**4. Start the API**

```bash
php artisan serve
```

It runs at http://localhost:8000, and every route starts with `/api`. In a second terminal, run `php artisan queue:work` to process background jobs.

By default, emails are written to `storage/logs/laravel.log`, so you can read sign-up codes there.

### Settings for outside services

These aren't in `.env.example`, except the `AWS_` keys. Add only the ones you need:

| Feature | Settings |
| --- | --- |
| Payments | `FLW_BASE_API_URL`, `FLW_SECRET_KEY`, `FLW_ENCRYPTION_KEY`, `FLW_WEBHOOK_SECRET` |
| Meetings and file uploads | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, `AWS_BUCKET`, `AWS_URL` |
| Google sign-in | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT` |
| GitHub sign-in | `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GITHUB_REDIRECT` |
| Return to the website after sign-in | `FRONTEND_URL` |
| Admin login | `ADMIN_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` |

## Main routes

Routes inside a workspace start with its ID, shown here as `{tenant}`. Run `php artisan route:list` for the full list.

| Route | What it covers |
| --- | --- |
| `/api/auth/...` | Sign-up, login, password reset, Google and GitHub |
| `/api/tenants/...` | Workspaces, invitations and the dashboard |
| `/api/{tenant}/projects/...` | Projects, tasks, comments and meetings |
| `/api/{tenant}/notifications/...` | In-app notifications |
| `/api/{tenant}/team/members/all` | The member list |
| `/api/{tenant}/subscription/...` | Plans and payments |
| `/api/{tenant}/account/...` | Profiles |
| `/api/admin/...` | Admin figures |

## Project layout

```
app/Http/Controllers/        Receives requests
app/Http/Requests/           Checks incoming data
app/Support/Services/        Business rules
app/Support/Repositories/    Database queries
app/Policies/                Who can do what
app/ThirdParty/              Flutterwave and Amazon Chime
app/Jobs/                    Payment webhook job
routes/api.php               Every route
tests/Feature/               Feature tests
```

## Tests

The feature tests in `tests/Feature` cover accounts, sign-in, workspaces, projects, tasks, comments, notifications and subscriptions. They were written in January and February 2026 and need updating for later database changes before the whole suite passes. Use a separate, empty database, because the tests reset it:

```bash
php artisan test --testsuite=Feature
```
