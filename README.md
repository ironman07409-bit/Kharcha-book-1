# Kharcha Book with login (Supabase)

## Files
| File | What it does |
|---|---|
| site/index.html | Login, register, forgot/reset password and dashboard screens |
| site/style.css | Design, works on phones to desktops |
| site/app.js | Login logic and expense features |
| site/config.js | YOUR Supabase URL and publishable key (the only file you must edit) |
| site/terms.html | Sample terms; replace with your own |
| schema.sql | Database tables and security rules (run in Supabase, do not upload) |

Entries saved in the earlier Kharcha Book page are not copied over.

## 1. Create the Supabase project
1. Go to supabase.com, sign up, choose New project.
2. Set a name, a strong database password (keep it private) and a region near you.

## 2. Create the database
SQL Editor > New query > paste all of schema.sql > Run.

## 3. Connect the website
Open the Connect dialog (or Settings > API Keys). Copy the Project URL and the
publishable key (sb_publishable_...) into site/config.js.
Never put the secret or service_role key in any website file.

## 4. Deploy
Netlify: app.netlify.com/drop, then drag the `site` folder onto the page. Create or sign in
to a Netlify account to keep the site. Copy the https address you get.

## 5. Authentication settings (in Supabase)
- Authentication > URL Configuration: set Site URL to your https address and add the
  same address, ending with /, to Redirect URLs. Also add .../index.html if you open it that way.
- Email provider: keep "Confirm email" ON; set minimum password length to 8.
- Emails: the built-in sender only delivers to your own project team members and is
  limited to about 2 per hour. For other users, set up custom SMTP.
  https://supabase.com/docs/guides/auth/auth-smtp

## 6. Test checklist (on the live address)
- [ ] Register with your own email; the verification email arrives; its link works
- [ ] Logging in before verifying is refused
- [ ] Log in; your name and email show
- [ ] Add and delete an expense; change name and budget; reload and check they stay
- [ ] Log out; the dashboard is hidden
- [ ] Remember me off: close the browser, you must log in again
      (some browsers restore tabs and keep you signed in)
- [ ] Forgot password: link arrives, new password works, old one does not
- [ ] Second account cannot see the first account's entries

## Security notes
Supabase stores password hashes, not passwords. Your data is protected by Row Level
Security in the database; hiding screens in the browser is only for convenience.
Sessions are kept in browser storage, so log out on shared devices.
Account deletion is done by you in Supabase > Authentication > Users.
