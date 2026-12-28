# BOOKHUB

BOOKHUB is a React + Vite library management system backed by Supabase. It covers the book catalog, borrowers, circulation (requests, checkouts, returns, overdue items), reports, staff accounts, library settings, and a member view.

## Requirements

- Node.js 18+ and npm
- A Supabase project (the free tier is enough)

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a Supabase project, open **SQL Editor -> New query**, and run the contents of [`supabase/schema.sql`](supabase/schema.sql). It creates the `public.books`, `public.borrowers`, `public.staff`, `public.transactions`, `public.notifications`, and `public.library_settings` tables, helper RPC functions, and Row Level Security policies.

3. In Supabase, open **Authentication -> Providers** and confirm **Email** is enabled. For local or demo use, turn off **Confirm email** so accounts created from the app can sign in immediately.

4. Create a `.env` file in the project root (it is not committed to git) with your own project values:

   ```env
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-key
   ```

   Use the Project URL and anon/publishable key from Supabase **Project Settings**. Never put a service-role key in this file.

5. Start the app:

   ```bash
   npm run dev
   ```

   Open the Vite URL printed in the terminal (usually `http://localhost:5173`).

If `VITE_SUPABASE_URL` or `VITE_SUPABASE_ANON_KEY` is missing, `src/lib/supabase.js` falls back to an empty mock client. Pages still render, but sign-in, account creation, and saving data do not work until Supabase is configured.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite on `0.0.0.0` |
| `npm run build` | Build the production bundle into `dist/` |
| `npm run preview` | Preview the production build |

## Accounts and demo sign-in

`supabase/schema.sql` creates tables only. It does **not** seed Supabase Auth users, staff, books, borrowers, or transactions; only a default `library_settings` row is inserted.

Sign-in uses Supabase Auth (`signInWithPassword`), and the app resolves the role from the database after login:

- A matching row in `public.staff` with role `Administrator` -> **admin**.
- Any other matching `public.staff` row -> **librarian**.
- Otherwise a matching `public.borrowers` row uses its `account_type` -> **student** or **employee** (defaults to student when missing).

### Demo administrator

Documented demo credentials:

- Email: `admin@lrc.ph`
- Password: `admin123`

These are not seeded automatically. To activate the demo administrator:

1. In Supabase **Authentication -> Users -> Add user**, create `admin@lrc.ph` with password `admin123` and confirm the user (or disable email confirmation).
2. Add an active staff row for that email:

   ```sql
   insert into public.staff (id, name, email, role, status)
   values ('ST-001', 'Library Administrator', 'admin@lrc.ph', 'Administrator', 'Active')
   on conflict (email) do update
     set role = excluded.role,
         status = excluded.status;
   ```

3. Sign in at the app with `admin@lrc.ph` / `admin123`.

### Creating other accounts

- **Members (self sign-up):** On the sign-in screen choose **Need an account? Create one**, then enter full name, course/program, and password. The email is generated from the name at `@students.ph` (for example `santosa@students.ph`) and the account is stored as `student`. This flow works when email confirmation is disabled; if confirmation is enabled, the user must confirm the email before signing in.
- **Borrowers (admin/librarian):** Open **Borrowers -> Add borrower** and fill in name, 11-digit student ID, generated `@students.ph` email, course, optional password, and status. If a password is provided, the app calls `supabase.auth.signUp` for that email. Leave the password blank to let the student sign up later. New borrower accounts are saved with `account_type: "student"`.
- **Staff / librarians:** Open **Staff** (**Users & staff -> Add staff member**). Enter full name, generated `@lib.ph` email, and a password (required, at least 6 characters). New staff accounts are created as `Librarian`; edit the account afterward to change the role to `Administrator`. Creating a staff account also calls `supabase.auth.signUp` from the browser.
- **Books:** The schema starts with an empty catalog. Add titles from **Books -> Add book** or insert rows manually.

Because staff and borrower logins are created with `supabase.auth.signUp` from the browser, each account is a real Supabase Auth user. With email confirmation enabled, a newly created user cannot sign in until they confirm their address.

## Using BOOKHUB

- **Administrator:** Dashboard, Books, Borrowers, Circulation, Reports, Staff/Users & staff, Settings, and Profile. Administrators manage the catalog, borrowers, circulation, reports, staff accounts, and library settings.
- **Librarian:** Dashboard, Librarian Desk (borrow requests/claims), Books, Borrowers, Circulation (borrowing, returns, overdue items), Reports, Settings, and Profile. Librarians manage the catalog and circulation.
- **Member (student/employee):** Dashboard, Books, History, and Profile. Members browse the catalog, request books, and track their borrowing history.

Circulation records move through requested/pending, borrowed, returned, overdue, and cancelled/expired states. The SQL schema includes helper functions used by these flows (`request_borrow`, `staff_checkout`, `confirm_borrow`, `return_book`, `cancel_request`, `expire_pending`, `mark_overdue`).

## Security and demo limitations

- This project is configured as a demo. The RLS policies in `supabase/schema.sql` allow full CRUD on every table for both `anon` and `authenticated` roles, and the admin/librarian/member page checks happen in React. Anyone with the anon key can read or modify data directly. Replace the permissive policies with role-aware policies and server-enforced checks before storing real library data.
- The `password_hash` and `password_salt` columns are leftovers from an earlier local-auth version and are not used for Supabase Auth.
- Do not commit `.env` or any real Supabase keys. Use `.env` locally and environment variables in your hosting provider.
