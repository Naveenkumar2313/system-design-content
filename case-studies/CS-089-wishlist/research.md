# CS-089 — Design Wishlist

> **Content status:** Educational reference design. This case proposes a wishlist service and does not claim to describe the private infrastructure of a named provider.
>
> **Source alignment:** The catalogue identifies this as Case 89 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-089 |
| System name | Scalable wishlist platform |
| Real-world reference | Amazon, Flipkart, eBay, and other commerce wishlist systems are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 89 |
| Difficulty | Intermediate |
| Short description | A persistent wishlist platform for multiple lists, guest/auth synchronization, concurrent saves, catalog/availability updates, price tracking, sharing/privacy, notifications, and analytics. |
| Primary users | Shoppers, account guests, sellers, marketers, operators |
| Key concepts | Wishlist, saved item, guest merge, privacy, share, price tracking, stock, notifications, event fan-out, pagination |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- User can maintain default and named/multiple wishlists.
- Guest wishlist can merge to account on login.
- Wishlist is persistent relation storage, not inventory or checkout.
- Price/stock/availability updates arrive from catalog/pricing/inventory events.
- Sharing supports public/private/link/invite and can be read-only or collaborative.
- All values are illustrative.

---

## 01 — Story

A shopper adds a SKU or product to a wishlist. Wishlist service validates account/guest identity, wishlist/list state, SKU/region/offer, and idempotent mutation. It stores stable membership and optional note/variant/priority/added date.

Guest wishlists live in a signed guest scope. At login, merge service combines guest and account items with duplicate suppression and conflict policy. Account may have several named lists, such as Gifts, Home, or Holiday.

Wishlist reads enrich item metadata, price, stock, delivery, seller/offer, and region. User preferences control price-drop/back-in-stock notifications. Analytics track save/remove/share but should not expose private wishlist data.

Catalog/pricing/inventory events update derived item status and alert jobs. List sharing resolves viewer permission and privacy. Collaborative or public lists apply view/edit invitation policies and prevent cross-owner data leakage.

### Actors

1. **Guest/auth user:** Create/save/remove/share/notify.
2. **Identity/guest:** Account/session/device/merge.
3. **Wishlist/list:** List, item, membership, privacy.
4. **Catalog/offer:** Product/SKU/variant/region.
5. **Price/inventory:** Price drop/stock state.
6. **Share/privacy:** Public/private/link/invite.
7. **Notification:** Price/stock/list/share.
8. **Event/analytics:** Save/remove/share/merge.
9. **Outbox/workers:** Price/watch/reindex/cleanup.

### Core journey

1. Create guest/auth wishlist/list.
2. Save SKU/offer/variant with idempotency.
3. Store membership/mutation and state.
4. Enrich catalog/price/stock.
5. Share/private/invite if requested.
6. Watch price/stock/offer.
7. Merge guest account.
8. Notify eligible watchers.
9. Remove/archive/restore.
10. Analytics and lifecycle.

### Problem boundaries

This case covers persistent wishlist relationships, multiple lists, guest merge, privacy/share, price/stock watches, notifications, analytics, pagination, and cross-device consistency. It does not own catalog, inventory, payment, or order.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Add/remove/save/restore wishlist item | Must |
| FR-02 | Multiple named/archived wishlists | Must |
| FR-03 | Guest wishlist and login merge | Must |
| FR-04 | Cross-device synchronization | Must |
| FR-05 | Product/SKU/variant/offer/region | Must |
| FR-06 | Priority/note/added date/gift state | Should |
| FR-07 | Private/public/link/invite sharing | Must |
| FR-08 | Collaborative/editing permission | Should |
| FR-09 | Price-drop/back-in-stock watch | Must |
| FR-10 | Notification preference/rate limit | Must |
| FR-11 | Paginated/search/filter wishlist | Must |
| FR-12 | Bulk add/remove/import/duplicate | Should |
| FR-13 | Analytics/abandonment/merge | Must |
| FR-14 | Delete/archive/retention/restore | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Add/remove | p95 below 100 ms |
| NFR-02 | Wishlist read | p95 below 300 ms |
| NFR-03 | Availability | 99.95% wishlist |
| NFR-04 | Durability | no lost account membership |
| NFR-05 | Scale | millions users/billions relationships |
| NFR-06 | Consistency | strong membership; eventual enrichment |
| NFR-07 | Privacy | private default/share scoped |
| NFR-08 | Merge | idempotent no duplicate |
| NFR-09 | Notification | dedup/rate/opt-out |
| NFR-10 | Observability | save/remove/share/watch/merge |

### Out of scope

Named-provider architecture, complete cart/order, catalog/inventory implementation, email/push provider.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 1 billion |
| DAU | 300 million |
| Average wishlist items/user | 50 |
| Wishlist relationships | 50 billion |
| Save/remove RPS | 2 million |
| Wishlist read RPS | 5 million |
| Price/stock watches | 20 billion |
| Share links | 100 million |

### Back-of-envelope calculations

- 50 billion relationships = 10–100 TB+ depending index/replica/metadata.
- 2 million mutations/s requires partitioned membership store and dedup.
- 5 million reads/s requires cache/page/index.
- 20 billion watches require sharded watch tables and event filtering.
- Guest merge burst follows login and should be idempotent.

### Capacity implications

Membership partition by user/list/SKU. Read cache with cursor. Watches partition by product/offer/region. Share links use short data and signed tokens. Event pipelines partition by product/user.

---

## 04 — Naive Architecture

One database table stores `(user_id, product_id)` and a user row stores list JSON.

**Problems**

- Hot user JSON.
- No multiple lists/privacy.
- Duplicate add conflict.
- Guest merge data loss.
- Read catalog/price join expensive.
- Price/stock fan-out expensive.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Duplicate add | repeated rows | unique membership key |
| Remove race | stale add | version/tombstone |
| Guest merge duplicate | inflation | merge ledger/idempotency |
| Hot popular user | store load | partition/paginate/cache |
| Product hot watch | fan-out | watch shard/filter |
| Stale price | wrong notification | version/event |
| Public list leak | privacy | permission/token |
| Invite link leakage | data exfiltration | expiry/role/revoke |
| Large list read | latency | cursor/cache |
| Notification spam | abuse | dedup/rate/opt-out |
| Catalog removal | broken item | tombstone/status |
| Cross-region mismatch | wrong offer | region/SKU key |

---

## 06 — Architecture Evolution

### V1 — User-product table

Add/remove/read one list.

### V2 — Multiple lists/mutations

List, item, position, state, idempotency.

### V3 — Guest/auth merge

Merge ledger, duplicate, privacy.

### V4 — Price/stock watch

Product watch partition, event, notification.

### V5 — Share/collaboration

Link, invite, role, revoke, scope.

### V6 — Analytics/region/reliability

Event pipeline, regional cache, archive/replay.

### Proposed architecture

1. Identity assigns account/guest/list scope.
2. Membership store writes item/list/version.
3. Duplicate/remove use unique/idempotent state.
4. Merge guest/account and tombstone guest.
5. Read enriches catalog/price/stock.
6. Watch service subscribes product/offer.
7. Share/privacy validates role/link.
8. Price/stock event sends dedup notifications.
9. Analytics receives safe save/remove/share event.
10. Lifecycle archives/deletes/retains.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Wishlist/share/watch traffic |
| TBD | Identity/Guest | Account/guest/device/merge |
| TBD | Wishlist API | Create/save/remove/list/read |
| TBD | Membership Store | User/list/SKU/version |
| TBD | Merge Engine | Guest/account idempotent merge |
| TBD | Catalog Enrichment | Product/variant/offer/media |
| TBD | Price/Inventory View | Price/stock/status |
| TBD | Watch Service | Price/stock watches |
| TBD | Share/Privacy | Link/invite/role/revoke |
| TBD | Notification | Push/email/in-app dedup |
| TBD | Analytics/Event | Save/remove/share/merge |
| TBD | Lifecycle | Archive/delete/retention |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/wishlists` | Create list |
| GET | `/v1/wishlists/{id}` | Read cursor/page |
| POST | `/v1/wishlists/{id}/items` | Add SKU/variant/offer |
| DELETE | `/v1/wishlists/{id}/items/{sku}` | Remove |
| POST | `/v1/wishlists/{id}/save-later` | Move/save state |
| POST | `/v1/wishlists/merge` | Guest/account merge |
| POST | `/v1/wishlists/{id}/shares` | Create link/invite |
| PATCH | `/v1/wishlists/{id}/shares/{share}` | Revoke/role |
| POST | `/v1/watches` | Price/stock watch |
| DELETE | `/v1/watches/{id}` | Remove watch |

### Illustrative data model

**wishlists**

| Field | Type | Purpose |
|---|---|---|
| wishlist_id | UUID/ULID | Stable |
| owner_account/guest | IDs | Ownership |
| name/privacy/type | fields | List |
| state_seq | integer | Mutation |
| state | enum | Active/archived/deleted |
| region/currency | fields | Enrichment |

**wishlist_items**

| Field | Type | Purpose |
|---|---|---|
| wishlist_id | ID | List |
| sku/offer/variant | IDs | Product |
| membership_id | UUID | Idempotency |
| position/note/priority | fields | UX |
| state | enum | Active/saved/removed |
| state_seq/added_at | fields | Ordering |

**wishlist_watches**

| Field | Type | Purpose |
|---|---|---|
| watch_id | UUID | Stable |
| account/list/SKU | IDs | Scope |
| watch_type | enum | Price/stock/offer |
| threshold/last_seen | fields | Trigger |
| state | enum | Active/pause/remove |

**wishlist_shares**

| Field | Type | Purpose |
|---|---|---|
| share_id | UUID | Stable |
| wishlist_id | ID | Scope |
| role | enum | View/edit |
| invite/token | fields | Recipient/link |
| expires_at/revoke | fields | Policy |

---

## 08 — Data Flow

### Add/remove

1. Client sends account/guest/list/SKU/mutation ID.
2. Membership store unique key ensures duplicate add.
3. State sequence/tombstone resolves remove/add race.
4. Outbox sends item event.
5. Cache/page invalidates or version updates.

### Merge

1. Login creates merge request/ID.
2. Guest/account membership loads.
3. Merge engine deduplicates by wishlist/SKU/variant/offer.
4. Account list becomes target.
5. Guest tombstone and merge result persist.

### Read/enrich

1. List store loads membership page.
2. Catalog/price/stock cache enriches.
3. Privacy/share check applies.
4. Product unavailable/removal status returns.

### Price/stock watch

1. Membership or watch creates product watch.
2. Price/stock event partitioned by SKU/offer.
3. Watch lookup finds active user/list.
4. Dedup/rate/opt-out notification.
5. Watch threshold/last-seen updates.

### Share

1. Owner creates link/invite/role.
2. Share service stores expiry/revoke.
3. Reader validates share and wishlist.
4. Edit role appends membership mutation.
5. Audit/privacy event records.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Duplicate add | unique key | idempotent |
| Remove stale add | state sequence | tombstone precedence |
| Merge duplicate | merge ID | replay result |
| Membership store outage | health/timeout | read-only/fail back |
| Catalog stale | version mismatch | status/retry |
| Price event loss | sequence/checkpoint | replay watch index |
| Notification duplicate | event ID | dedup suppress |
| Share link leak | audit/revoke | expire/token rotate |
| Pagination drift | cursor/sequence | stable cursor |
| Hot product watch | shard/lag | partition/rate |
| Region mismatch | policy | region/SKU recheck |
| Private list leak | permission test | deny/audit |

---

## 10 — Scaling

### Membership

Partition by account/list or user/list/SKU. Unique key prevents duplicate. Large lists use cursor page and cache recent page.

### Watches

Partition by SKU/offer/region, with reverse index to user/list/watch. Product event fanout is bounded; notification dedup is separate.

### Share

Share state is small and cached. Public/private link uses signed/token scope and short cache TTL.

### Merge

Guest and account membership loads in batches. Merge ledger and tombstone prevent repeated action. Large merge is staged.

### Region

Wishlists follow account/region; shared links recheck region/privacy. Catalog/price/stock derived locally.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Unique membership | no duplicate | conflict/tombstone |
| Strong membership | accurate | write latency |
| Eventual enrichment | scale | stale status |
| Precomputed watch | fast | storage/fanout |
| Event-driven watch | flexible | loss/replay |
| Public share | UX | privacy/revoke |
| Invite-only | security | key/expiry |
| Full page cache | speed | invalidation |
| Cursor pagination | stable | cursor complexity |
| Batch merge | scale | login latency |

---

## 12 — Cost

### Cost drivers

- Membership/store/replica.
- Wishlist page cache.
- Price/stock watch reverse index.
- Notification provider.
- Share token/storage/audit.
- Event/analytics/archive.
- Region catalog/enrichment.

### Estimation worksheet

Let `U` = wishlist users, `I` = average items, `M` = mutations/s, `W` = watches.

- Relationships = `U × I`.
- Store cost = relationships × key/value × replica.
- Mutation cost = `M × write/outbox`.
- Watch cost = `W × reverse index/partition`.
- Read cache = reads × page × TTL.

Use provider database/key-value/cache/notification pricing.

---

## 13 — Security

- Authenticate account and signed guest scope.
- Private list default and role/share validation.
- Signed share tokens, expiry, revoke, and audit.
- Enforce wishlist/SKU/region/owner rights.
- Minimize notification PII and analytics.
- Prevent link enumeration and scraping.
- Audit create/share/merge/remove/delete.
- Rate-limit add/remove/share/watch.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Membership | add/remove/duplicate/tombstone |
| Merge | guest/account/dedup/conflict |
| Read | page, cache, enrichment |
| Watch | create/trigger/dedup/lag |
| Notification | send/delivery/opt-out |
| Share | create/view/edit/revoke |
| Catalog | stale/removed/region |
| Lifecycle | archive/delete/retention |

Propagate account/guest/list/item/share/mutation/watch IDs. Redact private list and PII. Alert on duplicate/merge mismatch, stale enrichment, watch lag, notification spam, share leak, pagination drift, and hot product.

---

## 15 — Simulation

### Learning objective

Demonstrate multiple lists, guest/auth merge, add/remove, concurrent save, sharing/privacy, price/stock watches, notifications, pagination, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| users | Wishlist users | Slider | 1000000000 | 10000 | 5000000000 |
| average_items_per_user | Items/user | Slider | 50 | 1 | 1000 |
| save_remove_rps | Save/remove RPS | Slider | 2000000 | 1 | 50000000 |
| wishlist_read_rps | Wishlist read RPS | Slider | 5000000 | 1 | 50000000 |
| watches | Active watches | Slider | 20000000000 | 1000 | 100000000000 |
| guest_user_ratio | Guest ratio | Slider | 0.2 | 0 | 1 |
| shared_list_ratio | Shared list ratio | Slider | 0.05 | 0 | 1 |
| region_count | Regions | Slider | 20 | 1 | 100 |

### Required scenarios

1. Create named list/add/remove.
2. Duplicate add/remove race.
3. Guest save and account merge.
4. Duplicate merge replay.
5. Cross-device sync.
6. Public/private/link revoke.
7. Collaborative edit.
8. Price drop/stock watch.
9. Notification dedup/opt-out.
10. Large page cursor.
11. Catalog removal/stale.
12. Region/privacy failover.

### Acceptance checks

- Duplicate add creates one membership.
- Merge cannot inflate items.
- Remove/tombstone wins stale add.
- Private list cannot be read by guest.
- Watch notification is deduplicated.
- Cursor page has no missing item.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design wishlist for 1 billion users, 50 items/user, 50 billion relationships, 2 million save/remove RPS, 5 million read RPS, and 20 billion active watches.

**Learner deliverables**

1. Requirements/capacity.
2. Membership/list model.
3. Guest/auth merge.
4. Share/privacy.
5. Price/stock watch.
6. Notifications.
7. Pagination/cache.
8. Event/analytics.
9. Security/region.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Wishlist vs cart? | Persistent intent vs purchase mutable |
| Q02 | Beginner | How duplicate add works? | Unique membership key |
| Q03 | Intermediate | How guest merge works? | Idempotent ledger/list dedup/tombstone |
| Q04 | Intermediate | How is privacy enforced? | Owner/role/share before read/edit |
| Q05 | Intermediate | How are price watches scaled? | Product partition/reverse watch index |
| Q06 | Intermediate | How are notifications deduped? | Event/threshold/last-seen ID |
| Q07 | Advanced | How are stale removes handled? | Tombstone/state sequence |
| Q08 | Advanced | How are large lists paged? | Keyset/cursor/cache |
| Q09 | Advanced | How are public links revoked? | Token state/TTL/permission |
| Q10 | Advanced | How are hot products watched? | Partition/rate/batch/dedup |
| Q11 | Advanced | How is cross-device sync done? | Membership/outbox/state sequence |
| Q12 | Advanced | How is catalog removal handled? | Tombstone/eligibility/status |
| Q13 | Advanced | How is analytics privacy protected? | Aggregate/no private list PII |
| Q14 | Advanced | How is region mismatch handled? | Region/SKU/share recheck |
| Q15 | Advanced | Which consistency differs? | Membership strong; enrichment/watch eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Users/items/mutations/watches |
| Architecture/data flow | 15 | Membership/merge/watch/share |
| Data consistency | 20 | Unique/state/tombstone/cursor |
| Catalog/watch/notification | 20 | Price/stock/event/dedup |
| Privacy/share/security | 20 | Owner/role/token/audit |
| Observability/cost/reliability | 15 | Cache/metrics/alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
