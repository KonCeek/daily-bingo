# Daily Bingo v2

Czarno-pomarańczowa wersja React + Vite + Supabase.

## Uruchomienie
1. W Supabase SQL Editor uruchom `supabase/schema_v2.sql`.
2. W Netlify dodaj zmienne `VITE_SUPABASE_URL` oraz `VITE_SUPABASE_ANON_KEY`.
3. Build command: `npm run build`.
4. Publish directory: `dist`.

## Administrator
Po rejestracji uruchom w SQL Editor:
```sql
update public.profiles set role='admin'
where id=(select id from auth.users where email='twoj@email.pl');
```
Potem wyloguj się i zaloguj ponownie.
