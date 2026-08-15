# Cong. Badette Portal — CMS Edition

This build keeps the existing public site and adds a custom `/admin/` CMS backed by Supabase.

## One-time setup
1. Create a Supabase project.
2. Open Supabase SQL Editor and run `supabase/schema.sql`.
3. In **Authentication > Users**, create the first admin user (email + password).
4. Copy that user's UUID and run: `insert into public.cms_admins(user_id) values ('YOUR_USER_UUID');`
5. Run `supabase/seed-manjagao.sql` to put the verified Manjagao NHS project into the database.
6. In Supabase **Project Settings / API**, copy the Project URL and anon/publishable key into `config/cms-config.js`.
7. Deploy the folder to Vercel again. After that, normal content changes happen at `/admin/` and no new ZIP is needed.

## CMS sections
- Projects
- Media Center
- Legislation
- Homepage & Services (`content_blocks`)

## Public fallback
If Supabase is not configured or temporarily unavailable, the existing local JS data remains visible. This prevents the public website from becoming blank.

## Homepage & Services blocks
`content_blocks` can update any element tagged `data-cms-key="your-key"`. Example:
`<h2 data-cms-key="home-projects-heading">Projects</h2>`
Create a CMS block with the same key.

## Security
The browser uses only the Supabase anon/publishable key. Do not place a service-role key in this project. Database writes are restricted to UUIDs listed in `cms_admins` through RLS.
