# Deploy Shelf.nu ke Vercel (salinan, AGPL-3.0)

Upstream: https://github.com/Shelf-nu/shelf.nu — lisensi AGPL-3.0 dipertahankan.

## Pengaturan project Vercel
- Root Directory: `apps/webapp`
- Node.js: 24.x
- Konfigurasi build ada di `apps/webapp/vercel.json` (install pnpm monorepo,
  build `@shelf/webapp`, output `build/client`, semua route non-statis
  diteruskan ke function `api/index.ts` yang memakai server Hono yang sama,
  jadi session/protect/getLoadContext tidak berubah).

## Environment variables wajib (isi di dashboard Vercel, jangan lewat chat)
Dari project Supabase baru khusus Shelf (jangan pakai database WMS):
- `DATABASE_URL` — connection string pooler Supabase
- `DIRECT_URL` — connection string session-mode port 5432 (migrasi Prisma)
- `SUPABASE_URL`
- `SUPABASE_ANON_PUBLIC` — publishable key
- `SUPABASE_SECRET_KEY` — secret key server-only
- `SESSION_SECRET` — string acak panjang baru
- `INVITE_TOKEN_SECRET` — string acak panjang baru
- `SERVER_URL` — URL production Vercel, mis. https://shelf-vercel.vercel.app

Opsional: `ENABLE_PREMIUM_FEATURES=false` (fitur premium tanpa Stripe),
`DISABLE_SIGNUP`, SMTP_* untuk email, `MAPTILER_TOKEN`, Sentry.

## Database
Setelah env terisi, jalankan migrasi sekali dari lokal/CI:
`pnpm --filter @shelf/database exec prisma migrate deploy`
(atau `pnpm webapp:setup` dengan `.env` root berisi nilai yang sama).
Supabase Auth juga perlu Site URL / redirect URL diarahkan ke domain Vercel.

## Catatan
- Workers/scheduler di `app/entry.server.tsx` (email, booking, reminder)
  dirancang untuk server long-running; di Vercel Function mereka hanya
  jalan selama instance hangat. Fitur inti inventaris tetap jalan,
  pengingat terjadwal tidak dijamin.
- Rate limit in-memory per instance, bukan global.
