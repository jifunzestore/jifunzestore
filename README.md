# Jifunze Store

Responsive learning platform starter for AI Development, Blockchain Technology, Crypto Market, Web3 Internet and Digital Skills.

## Mfumo uliopo
- Levels: Beginner, Intermediate, Advanced, Professional.
- Kila level ina bei ya TZS 20,000/=.
- Student account registration/login through Supabase Auth.
- One-time Special Pay Code redemption per level.
- Course catalogue grouped by level and topic.
- Admin can add courses and lessons with video, image, PDF or external link.
- Admin uploads files into a private Supabase Storage bucket.
- Supabase Row Level Security protects course lessons and admin operations.

## 1. Supabase setup
1. Create a project at https://supabase.com.
2. Open SQL Editor and run all contents of `supabase/schema.sql`.
3. In Authentication > Users, create your admin account through the app's registration.
4. Run the admin promotion SQL at the bottom of `schema.sql`, replacing `YOUR_ADMIN_EMAIL` with your email:
   ```sql
   update public.profiles
   set role='admin'
   where id=(select id from auth.users where email='YOUR_ADMIN_EMAIL');
   ```
5. Sign out and sign in again to refresh your admin profile.

## 2. Local/browser configuration
Create `.env` based on `.env.example` with your Supabase Project URL and anon/publishable key.
Never put the Supabase service_role key in this frontend project or GitHub.

## 3. Run/build
```bash
npm install
npm run dev
npm run build
```

## 4. GitHub + Vercel (without VS Code)
1. Extract the ZIP on your computer.
2. Create a GitHub repository.
3. Upload the *contents* of the extracted `jifunze-store` folder, not the ZIP itself. Ensure `package.json`, `index.html`, `src/` and `supabase/` are at repository root.
4. Import the repository in https://vercel.com.
5. Vercel project settings > Environment Variables: add `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_WHATSAPP_NUMBER`.
6. Deploy. Add your custom domain in Vercel > Settings > Domains and follow the DNS instructions shown there.

## 5. Create Special Pay Codes
Admin manually confirms payment first, then creates a unique code for a level. Until a dedicated code-generation UI is added, use Supabase SQL Editor:
```sql
insert into public.special_pay_codes(code, level_name, created_by)
values ('JFS-BEGIN-001', 'Beginner',
 (select id from auth.users where email='YOUR_ADMIN_EMAIL'));
```
Use one unique code for one student. A code unlocks the entire level, not an individual course.

## Important production notes
- This is a functional starter/MVP, not a fully audited production payment platform.
- Payment confirmation is manual; automatic mobile-money integration is not included.
- The upload UI stores files in a private bucket. Production delivery of private video/PDF files should use authenticated signed URLs; the starter UI's current file-link display needs that delivery layer to play private media securely.
- Admin code-generation and used/unused code management screens are planned next; current code redemption and database support are included.
- For large videos, use a dedicated video hosting/streaming provider rather than general object storage.
- Never share passwords, service-role keys or private credentials in chat.
