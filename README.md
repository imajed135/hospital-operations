# Hospital Operations

Arabic-first responsive operations update portal with five departments and a separately authenticated admin dashboard.

## Included
- Staff portal: no employee accounts; department-specific numeric forms.
- Admin portal: Supabase Auth sign-in, admin allow-list, dashboard, department filter, CSV export.
- Supabase SQL with Row Level Security: public can INSERT only; only allow-listed admins can SELECT/UPDATE/DELETE.
- Demo fallback stores submissions in the browser's localStorage only. It is not shared and is not secure/persistent server storage.

## Publish it (required to obtain a real public URL)
1. Create a Supabase project at https://supabase.com.
2. In Supabase SQL Editor, run `supabase/schema.sql`.
3. In Authentication > Users, create your admin user. Copy its UUID.
4. Run the final INSERT statement in the SQL file, replacing the placeholder with the admin UUID.
5. Copy Project URL and anon/publishable key from Project Settings > API.
6. Paste both into `public/config.js`. Never use the `service_role` key in browser code.
7. Deploy the contents of `public/` to a static host such as Netlify or Vercel (or any HTTPS static hosting). Set the publish directory to `public`.
8. Use the deployed `index.html` URL for staff and `admin.html` for admins.

## Security notes
- Keep `admin_users` inserts restricted to the Supabase dashboard/SQL editor. Never create a public INSERT policy on this table.
- Keep Supabase RLS enabled.
- Do not collect patient names, medical record numbers, or other patient-identifying details in this portal.
- The public form accepts operational counts and staff-entered names. If the portal is used in a regulated environment, confirm the hospital's security, privacy, retention, and hosting requirements before production use.

## Customization
Field definitions live in `public/app.js`. Adjust the numeric fields to match the hospital's approved reporting template before launch.
