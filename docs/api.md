# Community API surface

All access flows through the app's Supabase RPC layer — no direct table writes
from clients. Copy the patterns, not the keys.

- **Feed**: collr_create_post(kind, payload) → post id
- **Quota**: collr_post_storage_used() → bytes
- **Live**: collr_list_my_rooms(), collr_joined_rooms(vk),
  collr_room_log(room, token), collr_room_polls(room, token)
- **Presence**: Realtime channel `collr-room-presence:{id}` (track + sync)
- **Forms**: intake RPCs — publish, respond (capacity/deadline enforced server-side)
- **GitHub**: link via OAuth installation flow → push artifacts to your own repo
