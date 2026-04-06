# Supabase Keep Alive

This repository uses GitHub Actions to keep multiple Supabase projects active and notify Telegram when something fails.

## What changed

The workflow now:

- touches a real database-backed endpoint instead of the API root
- retries transient failures
- restores inactive projects through the Supabase Management API when possible
- reports the actual failure reason in Telegram
- runs every 12 hours at minute 17 UTC to avoid the top-of-hour GitHub Actions congestion window

## Required repository secrets

- `PROJECTS_JSON`
- `SUPABASE_ACCESS_TOKEN` for auto-restore when one token can manage every project
- `SUPABASE_ACCESS_TOKENS_JSON` for multi-account setups
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`
- `NOTIFY_SUCCESS` optional, set to `true` to send success messages

## PROJECTS_JSON format

```json
[
  {
    "name": "portfolio builder",
    "ref": "abcdefghijklmnopqrs",
    "url": "https://abcdefghijklmnopqrs.supabase.co",
    "anon": "your-anon-key",
    "token_key": "main-account",
    "ping_path": "/rest/v1/keepalive?select=id&limit=1",
    "ping_method": "GET"
  }
]
```

Notes:

- `ref` is required if you want the workflow to restore inactive projects automatically.
- `token_key` is optional. Use it when different projects need different Supabase management tokens.
- `ping_path` is optional. If omitted, the workflow uses `/rest/v1/keepalive?select=id&limit=1`.
- `ping_method` is optional. Valid values are `GET`, `POST`, and `HEAD`.
- You can override the ping target per project if one project needs a different endpoint.

## Multi-account token setup

If your projects live under different Supabase accounts, store the management tokens in one GitHub secret named `SUPABASE_ACCESS_TOKENS_JSON`.

```json
{
  "main-account": "sbp_xxx",
  "client-account": "sbp_yyy"
}
```

Then set `token_key` on each project in `PROJECTS_JSON` to the matching key.

If every project can be managed by the same Supabase account, you can skip `token_key` and use the single `SUPABASE_ACCESS_TOKEN` secret instead.

## Recommended keepalive table

The default workflow expects a tiny public table that can be read with the anon key.

```sql
create table if not exists public.keepalive (
  id integer primary key,
  updated_at timestamptz not null default now()
);

insert into public.keepalive (id)
values (1)
on conflict (id) do nothing;

alter table public.keepalive enable row level security;

drop policy if exists "Public keepalive read" on public.keepalive;

create policy "Public keepalive read"
on public.keepalive
for select
to anon
using (true);
```

## Alternative: custom RPC ping

If you prefer an RPC instead of a table, configure the project like this:

```json
{
  "name": "portfolio builder",
  "ref": "abcdefghijklmnopqrs",
  "url": "https://abcdefghijklmnopqrs.supabase.co",
  "anon": "your-anon-key",
  "token_key": "main-account",
  "ping_path": "/rest/v1/rpc/ping",
  "ping_method": "POST"
}
```

Make sure the function exists, is exposed through the API, and is callable by the anon role.
