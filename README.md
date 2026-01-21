# Shopping App (Next.js + Supabase) — Starter

What you get:
- Next.js frontend (React)
- Supabase Postgres used for products, auth, and storage
- Simple product catalog and product page
- Simulated checkout (placeholder for Stripe)

## Quick local setup
1. Install:
   ```bash
   npm install
   ```
2. Create a Supabase project (https://supabase.com) and get:
   - NEXT_PUBLIC_SUPABASE_URL
   - NEXT_PUBLIC_SUPABASE_ANON_KEY

3. Create a `.env.local` with:
   ```
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
   ```

4. Create `products` table in Supabase (SQL):
   ```sql
   create table public.products (
     id serial primary key,
     name text,
     description text,
     price numeric,
     image_url text
   );
   insert into products (name, description, price, image_url) values
     ('Black Hoodie', 'Comfy hoodie', 799, 'https://via.placeholder.com/400x400?text=Hoodie'),
     ('Graphic Tee', 'Cool tee', 399, 'https://via.placeholder.com/400x400?text=Tee'),
     ('Mug', 'Ceramic mug', 199, 'https://via.placeholder.com/400x400?text=Mug');
   ```

5. Run locally:
   ```bash
   npm run dev
   # open http://localhost:3000
   ```

## Deploy for free (recommended path)
- Host frontend on Vercel (Hobby free tier). Vercel supports Next.js deployments and serverless API routes. (See Vercel docs)
- Use Supabase free tier for database, auth and storage. Supabase free projects pause after 7 days of inactivity — see notes.

## Notes & next steps
- To accept payments, integrate Stripe (requires Stripe account and keys)
- To add user auth, use Supabase Auth (client-side integration)
- To run server-side logic, you can use Vercel serverless functions (API routes) or Supabase Edge Functions
- For production, consider rate limits and supabase/Vercel quotas; links in the companion message explain free tier limits.

Good luck! If you want, I can:
- Expand this with auth, cart persistence, admin panel, image uploads, and Stripe integration
- Prepare deployment env variables and one-click deploy instructions for Vercel + Supabase
