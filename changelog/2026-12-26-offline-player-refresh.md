# Offline players refresh less often

**Released:** 2026-12-26

## Changed

- **Public reads no longer re-pull a player who has not played.** When a player has been
  offline since their snapshot was taken, `GET /v1/players/:slug` keeps serving that snapshot
  for up to **2 hours** instead of pulling again every 30 (or 15) minutes. The save is the same
  either way, and no refresh quota is spent.
- `fetchedAt` can be up to about 2 hours old for these players, and `isStale` follows it.
  Players who are online refresh exactly as before.
- Signed-in `/v1/account/*` reads and `?refresh=true` are unchanged.

See [v1/refresh-quota.md](../v1/refresh-quota.md#how-this-affects-public-profiles).
