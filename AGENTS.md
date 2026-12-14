# Agent notes

Read `SPEC.md` before writing code. It is the agreed v1 design for the lab fridge/freezer inventory site.

**Tests come first.** `TESTS.md` lists the acceptance tests. Before building each slice, turn its tests into automated tests (keep the IDs in the test names), see them fail, then write code until they pass. Never edit, skip, or delete a test to make it pass; ask Tony if a test looks wrong. Permission tests must call the server/database directly.

- Items marked "decided" in the spec are settled with the lab admin. Ask before changing them.
- Items marked "open" (sign-in method, hosting, email domains) still need a decision. Ask instead of guessing.
- Features in "Explicitly later" (§9) are out of scope for v1. Leave room in the data model, but don't build them.
- Enforce permissions in the database/server, not only in the UI.
- Follow the build order in §11, one usable slice at a time.
