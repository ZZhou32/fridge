# Fridge: lab cold-storage inventory (v1 spec)

A website for the joint **Braasch + Ganz** lab (about 20 people) that records what is in the shared fridges and freezers: who owns each sample, where every sample and reagent is, and which reagents are running low.

This spec was settled with Tony (admin) in a design interview on 2026-12-14. Where it says "decided", don't change it without asking. Where it says "open", the choice is still Tony's.

---

## 1. Goals for v1

1. **"Where is X?"** Anyone can find a sample or reagent by searching and see its full location path.
2. **Nothing gets orphaned.** Every sample has an owner. When someone leaves, their samples are flagged and an admin decides what happens to them.
3. **Knowing when to reorder.** Anyone can flag a reagent as running low or out, and there is a filter that lists everything flagged.

Use is **phone first** (standing at the open fridge) but the layout must also work on a desktop.

---

## 2. People, labs, and roles

### Labs
There are two labs, **Braasch** and **Ganz**, sharing storage. Each storage unit is tagged `Braasch`, `Ganz`, or `Shared`. Reagents and samples do **not** carry their own lab tag (decided).

### Users
| Field | Notes |
|---|---|
| name | required |
| email | required, must be a university-domain address. Every sample owner is a real user with an account (decided). No "no-login people". |
| lab | `Braasch`, `Ganz`, or both |
| role | `admin` or `member` |
| status | `active` or `departed` |

**Admins** are the two PIs and Tony. Admins add, edit, and remove members.

---

## 3. Locations

Locations form a **flexible nested tree**, not a fixed four-level structure. The usual shape is:

```
Unit (fridge / freezer)  ->  Shelf or Door  ->  Bucket  ->  Cryobox
```

but any level can hold items directly: a tube rack can sit straight on a shelf, a bottle can be loose in a bucket, a box can sit on a shelf with no bucket, and things can be on the door.

### Location fields
| Field | Notes |
|---|---|
| name | required, e.g. "Ganz -80 #2", "Shelf 3", "Bucket B", "Tony cDNA box" |
| kind | `unit`, `shelf`, `door`, `bucket`, `box`, `other` |
| unit_type | units only: `fridge (4 °C)`, `freezer (-20 °C)`, `freezer (-80 °C)`, `LN2 tank`, `other` |
| lab_tag | units only, required: `Braasch`, `Ganz`, `Shared` |
| parent_id | null for units, required for everything else |
| retired | admins retire instead of deleting; a location with active items cannot be retired |
| box rows / cols | **reserved, nullable, unused in v1.** For the later slot-grid feature (see §9). |

A location's **path** is its chain of names, e.g. `Ganz -80 #2 > Shelf 3 > Bucket B > Tony cDNA box`. The path is shown everywhere an item's location appears.

### Who can change the layout (decided)
- **Admins**: create, rename, move, and retire units, shelves, and doors, and anything else.
- **Members**: may create a new **bucket or box** inside an existing spot. They cannot create or edit units, shelves, or doors.

---

## 4. Items: samples and reagents

One record = one thing in one place. **Aliquots are one record with a tube count**, not one record per tube, because aliquots always stay together in the same location (decided). If someone splits a set across two boxes, that's two records.

### Fields shared by samples and reagents
| Field | Required | Notes |
|---|---|---|
| name | yes | |
| location | yes | must be an active location |
| tube_count | no | integer, default 1. Number of tubes/aliquots/bottles. |
| amount_per_tube + unit | no | e.g. `50 µL`. Optional now; needed later by the protocol calculator (§9). |
| label_on_tube | no | Exactly what is written on the tube/box (e.g. "L3 12/4"). Searchable, so a mystery tube can be matched to its record. Encouraged for samples. |
| tags | see below | many-to-many |
| notes | no | free text |
| status | system | `active` or `removed` |

### Samples
Owned by **an individual**.

| Field | Required |
|---|---|
| owner (user) | yes, defaults to the person creating it |
| experiment tag(s) | yes, at least one tag from the `experiment` group |
| concentration | no (free text with unit, e.g. "120 ng/µL") |
| solution / buffer it is in | no |

### Reagents
Owned by **the lab** (no individual owner).

| Field | Required |
|---|---|
| received_date | yes |
| vendor | no |
| catalog_number | no |
| lot_number | no |
| expiration_date | no (stored only, no alerts) |
| opened_date | no |
| product / SDS link | no (URL) |
| order_link | no. Link to the lab's **Excel order sheet on the shared OneDrive** (or the specific row). Plain text so a path also fits. No syncing in v1. |
| stock_flag | `ok` (default), `low`, `out`. Anyone can change it. |

### Tags (decided)
- Admins provide a preset list of tags; any member can add new tags while typing (type-ahead with "create new").
- Items can have **multiple** tags. Both samples and reagents can be tagged.
- Tags belong to a **group**: `experiment` or `general`. Samples must have at least one `experiment` tag.
- Search and tag suggestions are case-insensitive ("hcr" finds "HCR"); tags keep their exact spelling.
- Admins can rename and merge tags (so "qPCR liver" and "liver qPCR" can be combined).

### Using things up (v1)
There is no usage tracking in v1 (decided; it comes later). People just:
- edit `tube_count` when they take tubes (0 is allowed and shows as "0 left"; the item stays until someone presses Remove), and
- press **Remove** when something is finished or thrown out. Remove sets `status = removed`: it disappears from normal views but stays in history and can be found with a "show removed" filter. A removed item can be **restored** by anyone who could have removed it.

Only admins can **hard-delete** a record (for mistakes).

---

## 5. Permissions (decided)

All signed-in users can **see everything** in both labs.

| Action | Member | Admin |
|---|---|---|
| Search / view anything | ✓ | ✓ |
| Add a sample (owned by self) | ✓ | ✓ (for anyone) |
| Edit / remove **own** samples | ✓ | ✓ |
| Edit / remove **someone else's** samples | ✗ | ✓ |
| Move **own** samples to another existing location | ✓ | ✓ |
| Move **someone else's** samples | ✗ | ✓ |
| Add / edit / remove reagents, change count, set low/out flag | ✓ | ✓ |
| Move reagents to another existing location | ✓ | ✓ |
| Create bucket or box inside an existing spot | ✓ | ✓ |
| Create / edit / retire units, shelves, doors | ✗ | ✓ |
| Manage members, departed users, tags (rename/merge) | ✗ | ✓ |
| Hard-delete any record | ✗ | ✓ |

Enforce permissions on the server/database (e.g. row-level security), not only in the UI.

---

## 6. History

Every change is logged and visible on the item's page: create, field edits, moves (old path -> new path), tube-count changes, flag changes, remove/restore, ownership transfer. Each entry has who, when, and before/after values. History is never edited and survives removal.

---

## 7. When someone leaves (decided)

1. An admin marks a user **departed**. They can no longer sign in. Their name stays on history and records.
2. Their active samples appear on a **"Needs a decision"** page for admins, grouped by person.
3. For each sample (or all at once) an admin chooses **keep, transferring ownership to a named active user**, or **discard** (Remove).
4. Nothing is deleted automatically.

---

## 8. Pages for v1

1. **Sign in.** University-domain email only (method open, see §10).
2. **Search (home page).** One search box (case-insensitive, results in under 1 second with a few thousand items) over name, label on tube, owner, tags, vendor, catalog number, lot number, notes. Filters: samples/reagents, owner, tag, storage unit, lab tag of unit, stock flag (`low`/`out`), show removed. Each result shows: name, owner (samples), tags, tube count, label on tube, low/out flag, full location path. The "low/out" filter is how the lab sees what to reorder.
3. **Item page.** All fields, location path, history, and actions allowed for the viewer (edit, move, change count, flag, remove).
4. **Add item.** Choose sample or reagent; required fields first; optional fields collapsed. Fast on a phone. A "add another like this" button keeps location and tags.
5. **Location picker** (used in add/move). Step-by-step drill-down (unit -> shelf/door -> bucket -> box) with type-to-filter, plus "create new bucket/box here" for members. This is a picker, not the full browse view.
6. **Admin: Layout.** Tree editor for units, shelves, doors, buckets, boxes.
7. **Admin: Members.** Add, edit role/lab, mark departed.
8. **Admin: Needs a decision.** Departed users' samples (§7).
9. **Admin: Tags.** Preset list, rename, merge, set group.

No email or push notifications in v1.

---

## 9. Explicitly later (not v1)

Leave room in the data model for these but don't build them:

- **Slot grids in cryoboxes** (A1-I9 style, per-box size). Location rows/cols fields are reserved; items will later get an optional slot.
- **Browse-by-fridge view** (tap a freezer, see shelves, buckets, boxes, contents).
- **Usage tracking** (who took how much, when).
- **Alerts / emails** for low stock or expiry.
- **Printed labels / QR codes.**
- **Syncing with the Excel order sheet** on OneDrive.
- **Importing** existing records (none exist yet).
- **Protocols + calculator / assistant.** Tony will add lab protocols (e.g. HCR). A user says something like "I'll do 12 HCR samples" and the site works out whether enough of each solution is left. This needs protocols to list per-sample amounts of specific reagents, and reagents to have `amount_per_tube + unit` (which v1 already stores as optional). Keep units consistent and machine-readable to make this possible.

---

## 10. Technology

- **Recommended stack (default, may be swapped):** Next.js (App Router, TypeScript) deployed on Vercel, with Supabase for Postgres, auth, and row-level security. Free tiers are enough for ~20 users.
- **Open: sign-in method and hosting.** Tony has parked this decision. Build so that sign-in is restricted to a configurable list of allowed email domains, and keep the auth provider swappable. Do not assume Google sign-in.
- **Open: allowed email domain(s).** Get from Tony.
- Mobile-first responsive UI. No native app.

---

## 11. Suggested build order

Each step should be usable end to end before the next:

1. Sign-in with domain restriction; users table with roles; seed Tony as admin.
2. Locations tree + admin layout page.
3. Reagents: add, view, edit, count, low/out flag, remove; history log.
4. Search page with filters (including low/out).
5. Samples: owner, experiment tags, permissions for own vs others; tags admin.
6. Move flow with location picker (and member "create bucket/box").
7. Departed users + "Needs a decision" page.
