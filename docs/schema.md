# Community backend schema (collr)

Reference for the live community stack (Supabase Postgres + RLS + RPCs).

## Tables (migrations 0016–0025)

| Table | Purpose | Key constraints |
| --- | --- | --- |
| collr_posts | Community feed items | kind: deck/document/form/photo/sheet/text; owner via profile |
| collr_post_media | Uploaded media per post | storage paths scoped per-user; quota-enforced |
| collr_comments / collr_reactions | Discussion + reactions | RLS: read all, write own |
| collr_live_links | 24h live rooms | slug + token hash; is_live/is_expired flags |
| collr_live_polls | Room polls | server-side tally |
| collr_room_events | Room log | append-only event stream |
| collr_intake_forms | Published forms | response_limit + close_at enforced server-side |
| collr_intake_responses | Form answers | status: pending/published/hidden |
| collr_github_connections | Per-user GitHub app link | deny-all RLS; RPC-only access |

## RPCs

collr_create_post, collr_post_storage_used, collr_list_my_rooms,
collr_joined_rooms, collr_room_log, collr_room_polls,
collr_github_link / get / set_repo / unlink — all SECURITY DEFINER with
caller-scoped checks (deny-all table RLS).

## Scale notes (1–2k concurrent)

- Broadcast + presence ride Supabase Realtime channels, not DB writes.
- Quota checks happen in-RPC before insert, not client-side.
- Media paths are per-user prefixed so storage RLS stays trivial.
