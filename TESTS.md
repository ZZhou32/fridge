# Acceptance tests (v1)

These tests describe how the site must behave, written **before any code exists**. They come straight from `SPEC.md` (section numbers in brackets).

**How Codex should use this file**
1. Once the stack is chosen, turn every test below into an automated test, keeping its ID (e.g. `PERM-04`) in the test name.
2. Write the tests first and watch them fail, then write code until they pass.
3. Permission tests (`PERM-*`) must hit the **server or database directly**, not just the UI, to prove a member can't bypass the buttons.
4. A slice from the build order (SPEC §11) is done only when all its tests pass.
5. If a test seems wrong or contradicts the spec, stop and ask Tony. Don't edit or skip it to get green.

**Test fixtures** used throughout:
- Users: `admin_tony` (admin, Ganz), `alice` (member, Braasch), `bob` (member, Ganz), `carol` (member, both labs).
- Locations: `Ganz -80 #2` (unit, freezer -80, tag Ganz) > `Shelf 3` > `Bucket B` > `Box Alice cDNA`; also `Shared 4C` (unit, fridge, tag Shared) > `Door`.
- Tags: `HCR` (experiment), `liver` (general).

---

## AUTH: sign-in and accounts [§2, §10]

| ID | Given / When | Then |
|---|---|---|
| AUTH-01 | Someone signs in with an email on an allowed domain who has been added as a member | They get in |
| AUTH-02 | Someone tries an email on a domain that is not allowed | Refused, no account created |
| AUTH-03 | An allowed-domain email that no admin has added | Refused (or held for admin approval); they cannot see inventory |
| AUTH-04 | A user marked `departed` tries to sign in | Refused |
| AUTH-05 | Not signed in, request any inventory page or API | Redirected to sign-in / 401; no data returned |
| AUTH-06 | The allowed domain list is changed in config | New list takes effect without code changes |

## LOC: locations [§3]

| ID | Given / When | Then |
|---|---|---|
| LOC-01 | Admin creates a unit without a lab tag | Rejected: units need `Braasch`, `Ganz`, or `Shared` |
| LOC-02 | Admin creates a shelf with no parent | Rejected: only units are top-level |
| LOC-03 | Item placed directly on `Shelf 3` (no bucket or box) | Allowed |
| LOC-04 | Item placed on `Door` of `Shared 4C` | Allowed |
| LOC-05 | Box created directly on a shelf (no bucket) | Allowed |
| LOC-06 | View item in `Box Alice cDNA` | Path shows `Ganz -80 #2 > Shelf 3 > Bucket B > Box Alice cDNA` |
| LOC-07 | Admin renames `Bucket B` to `Bucket Z` | Every item below it shows the new path; history unaffected |
| LOC-08 | Admin retires a location that still holds active items (directly or nested) | Rejected with a message |
| LOC-09 | Admin retires an empty location | It disappears from pickers; old history still shows its name |
| LOC-10 | Admin moves a location under one of its own children | Rejected (no loops) |
| LOC-11 | Member `alice` creates a new box inside `Bucket B` | Allowed |
| LOC-12 | Member `alice` creates a unit, shelf, or door | Rejected |
| LOC-13 | Member `alice` renames or retires any location | Rejected |

## ITEM: samples and reagents [§4]

| ID | Given / When | Then |
|---|---|---|
| ITEM-01 | Add reagent with name + location + received date only | Saved; tube_count = 1, stock_flag = `ok` |
| ITEM-02 | Add reagent missing any of name, location, received date | Rejected, says which field |
| ITEM-03 | Add sample with name + owner + location + ≥1 experiment tag | Saved |
| ITEM-04 | Add sample with no experiment tag (only `liver`) | Rejected |
| ITEM-05 | Add sample missing name, owner, or location | Rejected |
| ITEM-06 | `alice` adds a sample without choosing an owner | Owner defaults to `alice` |
| ITEM-07 | Item placed in a retired location | Rejected |
| ITEM-08 | Set tube_count to a negative number or a decimal | Rejected. 0 is allowed and shown as "0 left" (the item stays until someone presses Remove) |
| ITEM-09 | Save `amount_per_tube = 50`, unit `µL` | Stored as number + unit separately (machine-readable) |
| ITEM-10 | Sample saved with concentration and solution | Both stored and shown |
| ITEM-11 | Reagent `order_link` set to a OneDrive URL | Saved and shown as a clickable link |
| ITEM-12 | Reagent `order_link` set to a plain file path | Saved as text |
| ITEM-13 | Any member sets a reagent's flag to `low`, then `out`, then `ok` | Each change saved |
| ITEM-14 | Try to set a stock flag on a sample | Not offered / rejected (reagents only) |
| ITEM-15 | Press Remove on an item | status = `removed`; gone from default search; found with "show removed"; history kept |
| ITEM-16 | Restore a removed item (owner/admin for samples, anyone for reagents) | Back to `active` |
| ITEM-17 | Admin hard-deletes an item | Gone entirely |
| ITEM-18 | "Add another like this" after saving | New form pre-filled with same location and tags, other fields empty |

## TAG: tags [§4]

| ID | Given / When | Then |
|---|---|---|
| TAG-01 | Member types a new tag while adding an item | Tag created and attached |
| TAG-02 | Search for `hcr` when items are tagged `HCR`; also type `hcr` in the tag box | Search finds the `HCR` items (case-insensitive); the tag box suggests `HCR` first. Only search and suggestions ignore case: tags themselves keep their exact spelling |
| TAG-03 | Item gets 3 tags | All 3 saved and shown |
| TAG-04 | Admin renames a tag | All items show the new name |
| TAG-05 | Admin merges `liver qPCR` into `qPCR liver` | Items with either now have one tag; no item loses a tag; no item has it twice |
| TAG-06 | Member tries to rename or merge a tag | Rejected |
| TAG-07 | Admin merges away a sample's only experiment tag into a general tag | Rejected, or warned, so no sample ends up with zero experiment tags |

## PERM: permissions [§5] (test against the server/database directly)

| ID | Actor | Action | Expected |
|---|---|---|---|
| PERM-01 | any member | View/search any item in either lab | Allowed |
| PERM-02 | `alice` | Edit/remove her own sample | Allowed |
| PERM-03 | `bob` | Edit `alice`'s sample (any field, incl. owner) | **Denied** |
| PERM-04 | `bob` | Remove `alice`'s sample | **Denied** |
| PERM-05 | `bob` | Move `alice`'s sample | **Denied** |
| PERM-06 | `alice` | Move her own sample to another existing location | Allowed |
| PERM-07 | `bob` | Create a sample with `alice` as owner | **Denied** |
| PERM-08 | `admin_tony` | Edit, move, remove, re-own `alice`'s sample | Allowed |
| PERM-09 | any member | Add / edit / move / remove any reagent, change count, set flag | Allowed |
| PERM-10 | any member | Hard-delete anything | **Denied** |
| PERM-11 | any member | Add/edit members, mark departed, change roles | **Denied** |
| PERM-12 | `alice` | Promote herself to admin | **Denied** |
| PERM-13 | any member | Write a history entry directly, or edit/delete one | **Denied** |
| PERM-14 | admin | Edit/delete a history entry | **Denied** (history is append-only for everyone) |

## HIST: history [§6]

| ID | When | Then the item's history shows |
|---|---|---|
| HIST-01 | Item created | Creator, time, initial values |
| HIST-02 | A field edited | Who, when, field, old → new |
| HIST-03 | Item moved | Old path → new path |
| HIST-04 | Tube count 5 → 3 | Count change, who, when |
| HIST-05 | Flag changed | Old → new flag |
| HIST-06 | Removed and restored | Both events |
| HIST-07 | Owner transferred | Old owner → new owner, admin who did it |
| HIST-08 | The person who made a change later departs | Their name still shows on the entry |
| HIST-09 | A failed/denied change | Nothing is written and the item is unchanged |

## LEAVE: departed members [§7]

| ID | Given / When | Then |
|---|---|---|
| LEAVE-01 | Admin marks `alice` departed | She can't sign in; her 4 active samples appear on "Needs a decision" under her name |
| LEAVE-02 | Same | Her samples are **not** removed or changed automatically |
| LEAVE-03 | Admin transfers one sample to `bob` | Owner = `bob`; it leaves the list; history records the transfer |
| LEAVE-04 | Admin transfers all at once to `carol` | All move; list empty for `alice` |
| LEAVE-05 | Admin discards a sample | status = `removed`; history kept |
| LEAVE-06 | Admin tries to transfer to a departed user | Rejected |
| LEAVE-07 | `alice`'s removed samples | Not listed (only active ones need a decision) |
| LEAVE-08 | `alice`'s name on old history and records | Still shown, marked as departed |
| LEAVE-09 | Member views "Needs a decision" | Denied |

## SRCH: search [§8]

| ID | Search / filter | Then |
|---|---|---|
| SRCH-01 | Name, partial and case-insensitive (`taq` finds `Taq Polymerase`) | Found |
| SRCH-02 | Text written on the tube (`L3 12/4`) | Found via label_on_tube |
| SRCH-03 | Owner name, tag, vendor, catalog #, lot #, notes | Each finds the item |
| SRCH-04 | Filter `low` + `out` | Only reagents with those flags; this is the reorder list |
| SRCH-05 | Filter by storage unit `Ganz -80 #2` | Only items anywhere inside it (nested) |
| SRCH-06 | Filter by unit lab tag `Shared` | Only items in Shared units |
| SRCH-07 | Default search | Removed items hidden |
| SRCH-08 | "Show removed" on | Removed items included and clearly marked |
| SRCH-09 | Each result | Shows name, owner (samples), tags, tube count, label on tube, flag, full path |
| SRCH-10 | Items in a retired location (shouldn't exist, see LOC-08) | Never silently lost: retired-location check holds |
| SRCH-11 | Seed 2,000 items, search | Results in under 1 second |

## UI: phone use [§1, §8]

| ID | Check | Then |
|---|---|---|
| UI-01 | Every v1 page at 375 px wide | Usable without horizontal scrolling |
| UI-02 | Add a reagent on a phone using the location picker | Possible in under a minute, no typing of the location path |
| UI-03 | Location picker | Drill unit → shelf/door → bucket → box, with type-to-filter; members see "create bucket/box here" |
| UI-04 | Buttons a user isn't allowed to use (e.g. edit someone else's sample) | Hidden or disabled, and the server still denies them (PERM) |

## SCOPE: not in v1 [§9]

These guard against building later features early.

| ID | Check |
|---|---|
| SCOPE-01 | No emails or notifications are sent by the app |
| SCOPE-02 | Location box rows/cols fields exist but are nullable and unused |
| SCOPE-03 | Reagent `amount_per_tube` + unit exist (ready for the protocol calculator) |
