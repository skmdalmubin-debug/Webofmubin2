# Al Mubin — Personal Universe

A cinematic black-and-white personal site with an owner-only admin dashboard.
Plain HTML/CSS/JS front end, Supabase (Postgres, Auth, Storage, Edge Functions) back end, hosted on Cloudflare.

```
public/index.html        public site (hero, About, Travel, Achievements, Memories, Journal,
                         Companies, Guest Book, Hidden Room, Time Capsule, Contact)
public/admin.html        owner dashboard (CMS)
supabase/migrations/     database schema, RLS, storage policies, hidden-room functions
supabase/functions/      track-visit edge function (visit log + Discord notification)
wrangler.jsonc           Cloudflare Workers static-assets config
```

## Set-up

1. **Database.** Apply the files in `supabase/migrations/` in order (SQL editor, or `supabase db push`).
   The owner email is set in the first migration (`private.claim_owner`); change it to yours before applying.
2. **Edge function.** `supabase functions deploy track-visit --no-verify-jwt`, then add the secret
   `supabase secrets set DISCORD_WEBHOOK_URL=<your Discord webhook>`. Without the secret visits are still
   stored, they just are not posted to Discord.
3. **Keys.** `public/index.html` and `public/admin.html` contain the project URL and the **publishable** key
   (safe for the browser). Never put the service-role key in the front end. If you use another Supabase
   project, replace both values in the two files.
4. **Owner account.** Open `/admin.html`, press "Create owner account", confirm the email, then sign in.
   Then turn off public sign-ups in Supabase → Authentication, since only the owner needs an account.
5. **Hidden Room.** Admin → Room password.
6. **Deploy.** Connect this repo in Cloudflare (Workers & Pages → Create → Import a repository) with no build
   command, or run `npx wrangler deploy`.

## Notes

- Visit tracking only runs after the visitor clicks "Allow" in the consent banner.
- Device information is a best guess from the browser's User-Agent; browsers do not expose exact models.
- Guest book notes start as `pending` and show up only after approval in the admin.
- Time-capsule text is hidden by row-level security until `opens_at`, not by front-end code.
- UI ideas adapted from free MotionSites designs: Portfolio About (scroll-driven text reveal),
  Stark Minimal Footer (dotted strip and wordmark), Animated Cards (inertial pointer tilt).
