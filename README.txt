EQUALITY TRUTH — PUBLIC COMMUNITY STARTER (v2)

Files:
- index.html: responsive Burmese community website with signup/login, public feed,
  member post submission, and admin moderation interface.
- supabase_schema.sql: database tables, signup profile trigger, Row Level Security,
  and admin moderation policies.

IMPORTANT SETUP
1) Create a Supabase project at https://supabase.com/
2) In Supabase > SQL Editor, run all of supabase_schema.sql.
3) In Supabase > Project Settings > API, copy the Project URL and anon/public key.
4) Open index.html and replace:
   YOUR_SUPABASE_PROJECT_URL
   YOUR_SUPABASE_ANON_KEY
   with those values.
   Use only the anon/public key in the browser. NEVER use service_role key.
5) In Supabase Authentication > URL Configuration, set the Site URL to your deployed
   website URL. For local testing, use a local web server origin if supported.
6) Deploy index.html to an HTTPS static host. Do not use file:// for auth testing.
7) Register your owner account through the site. Then in Supabase SQL Editor run:
   update public.profiles
   set role = 'admin'
   where id = (select id from auth.users where email = 'YOUR_EMAIL_HERE');
   Replace the email with your actual registered email.
8) Repeat the same SQL for each additional trusted admin email.

HOW IT WORKS
- Anyone can register/login.
- Members can submit testimonies, encouragement, Bible studies, and prayer requests.
- New submissions are pending until an admin approves them.
- Public visitors can read published posts.
- Multiple admins can approve/reject submissions.
- Admin role is assigned only from the trusted Supabase SQL dashboard, not by users.
- RLS policies protect database access.

CURRENT LIMITATIONS / NEXT DEVELOPMENT
This is a working starter, not a fully production-ready social network. It does not yet include
password reset UI, email verification UX polish, comments, direct messages, friend requests,
image uploads, reporting/blocking, audit logs, or a full admin-user management screen.
Before a public launch, configure Supabase email verification, abuse protection/rate limits,
backups, moderation rules, and privacy/terms pages. Test all RLS policies with member/admin
accounts. Do not collect sensitive personal information unnecessarily.

ANDROID APK
First configure and deploy the website over HTTPS. Then wrap the deployed site in Android
WebView. The user's existing environment is Termux + Ubuntu 24.04, with Python/Kivy/Buildozer
previously installed. We will continue step-by-step on the phone after backend setup.
