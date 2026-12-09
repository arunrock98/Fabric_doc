# 06 · Data Privacy & Compliance on Databricks

Pseudonymization vs anonymization, hashing/encryption/tokenization, Data Classification, ABAC policies and masks, dynamic views, erasure requests (deletion vectors, REORG PURGE, VACUUM), lineage, audit evidence, HIPAA.

[← Back to index](README.md)

---

### Q1. Planning wants weekly trip counts by district and age group; support must contact individual riders, with every contact lookup audited. Which pairing fits?
- Encrypt rider_email with aes_encrypt for planning and give support no route to the original
- Give both teams the raw rider_email
- **Generalize birth_date into age bands for planning and give support a separately governed token vault** ✅
- Hash rider_email with a salted sha2 for both teams

**Why:** Planning only needs aggregates → generalization. Support needs re-identification → tokenization with an access-controlled, audited vault. A one-way hash can't be used to contact anyone.

### Q2. Evidence shows the column is classified/tagged, a named engineer ran DELETEs, and the subject returns zero rows. Tables use deletion vectors; VACUUM is next week. Most accurate reading?
- It proves nothing, since system tables lag and redact SQL text
- **It proves the deletes ran and the subject is absent now, while purge and outside copies stay open** ✅
- It proves the values are gone from storage
- It proves the erasure is complete everywhere, exports included

**Why:** Deletion vectors only mark rows; old files remain (time travel) until VACUUM. Exports and copies outside lineage need separate checks.

### Q3. Data Classification tagged `policy_start_date` as `class.date_of_birth` (false positive) and a matching mask is about to go live. What to do?
- Delete the row from `system.data_classification.results`
- Unset the tag by hand with `ALTER TABLE ... UNSET TAGS`
- Leave the tag until the next scan replaces it
- **Exclude the detection for that column in the Data Classification review panel** ✅

**Why:** Excluding removes the tag and stops future scans re-applying it. A manual unset gets re-tagged; system tables are read-only.

### Q4. Tax IDs encrypted with `aes_encrypt(..., 'GCM')` in two tables; joining on ciphertext returns 0 rows. Explanation and fix?
- **GCM uses a fresh random IV on every call, so link the tables on a salted sha2 pseudonym** ✅
- `secret()` returns a new key on every call
- base64 produces new output on every call
- GCM needs a 64-byte key to repeat its output

**Why:** Random IVs make ciphertext non-deterministic by design. Use a deterministic pseudonym, e.g. `sha2(concat(tax_id, salt), 256)`, as the join key.

### Q5. After DELETE + `REORG TABLE ... APPLY (PURGE)`, `VACUUM DRY RUN` lists no files. Deadline is 3 weeks away; a teammate suggests disabling the retention check and `RETAIN 0 HOURS`. How to proceed?
- Run `VACUUM ... RETAIN 0 HOURS` now
- **Keep the default retention and schedule VACUUM for after the old files pass the 7-day threshold** ✅
- Rerun REORG until the dry run lists files, then VACUUM
- Treat the purge as finished

**Why:** The rewritten-away files are still inside the 7-day retention window. Zero-hour retention risks breaking concurrent readers/writers and isn't needed with 3 weeks to spare.

### Q6. Show who ran erasure statements for a request and that UC authorized each write. Engineer is not an admin or in the PII access group. How to connect the request to the system tables?
- Filter query history on a `/* DSR-0917 */` comment in statement_text, then join audit on that text
- **Join the register to query history on statement_id, then match audit events by table, actor and time** ✅
- Join query history to audit on statement_id
- Join the register to audit on subject_key

**Why:** `system.query.history` gives executed_by/time/status by statement_id (statement text is redacted for this user). Audit events don't carry statement_id or subject — correlate on table, actor and time window.

### Q7. ABAC masks matching `class.*` tags directly vs. steward-reviewed mapping to a governed `risk_tier` tag. Evaluation?
- **Both designs can work, though risk_tier adds a human review and lets one value cover many classes** ✅
- Neither works until tags are copied to free-form tags
- Only risk_tier works; ABAC can't match system `class.*` tags
- Only class.* works; ABAC matches only platform-applied tags

### Q8. A notebook hashes `licence_no` with a hard-coded salt `'qs-2026-salt'` before commit. Which change addresses the reviewer's concern?
- Pass the salt through a notebook widget
- Drop the salt and use `sha2(licence_no, 512)`
- **Read the salt with `secret('qs_privacy', 'driver_salt')` so the value never appears in code** ✅
- Replace the hash with `base64(licence_no)`

**Why:** A salt in Git lets anyone rebuild pseudonyms by dictionary attack. Secrets are redacted and access-controlled; base64 is reversible encoding.

### Q9. Identifiers flow `core.customers` → `core.customer_360`; `core.branch_kpis` aggregates by branch and month with no identifier columns. Erasure scope?
- Delete the customer's rows from all three tables
- **Delete from core.customers and core.customer_360, then recompute core.branch_kpis if needed** ✅
- Delete from core.customer_360 only
- Delete from core.customers only, since lineage carries the delete on

**Why:** Lineage shows where data flows but doesn't propagate deletes. Aggregates hold no per-person rows; at most refresh them.

### Q10. Shipper codes `SHP-######` identify sole traders; tag every column holding them (including future columns) with `pii_level = restricted`. No built-in class matches. Approach?
- Trigger a full scan, which creates a new class for repeating patterns
- Edit the built-in `class.iban_code` detector
- Apply a free-form tag by hand and match it in ABAC
- **Create a custom classifier that applies `pii_level = restricted` when it finds the shipper codes** ✅

### Q11. Three new tables show no detections an hour later; how confident are detections?
- It scans each table as part of the write
- It scans once a steward approves each table
- It scans only on a SQL command and scores 0–100
- **It scans on its own schedule in the background and records each detection as HIGH or LOW confidence** ✅

### Q12. A Genie Code mask function for an ABAC policy (`TO payroll_analysts EXCEPT payroll_admins`) includes an `is_account_group_member('payroll_admins')` check. What to change?
- Keep it as drafted
- **Remove the is_account_group_member check so the function only rewrites the value it receives** ✅
- Change `RETURNS STRING` to `RETURNS BOOLEAN`
- Add a second membership check for payroll_analysts

**Why:** In ABAC the policy's `TO ... EXCEPT` decides who is masked; the UDF just transforms the value, e.g. `RETURN concat('****', right(v, 4))`.

### Q13. An analyst on an approved study has a working SELECT grant on a table with exact birth_date, full postcode and diagnoses. Privacy lead's likely concern?
- Reissue the grant to an account group
- Move the table to a separate workspace-bound catalog
- Rotate the analyst's access token
- **Whether the study needs exact birth dates and postcodes or could use masked or generalized values** ✅

**Why:** Access control ≠ data minimization. Quasi-identifiers combined with diagnoses are re-identifying.

### Q14. patient_id replaced with a salted sha2 pseudonym, names/emails dropped, but exact birth_date, full postcode and sex remain. Can it be labelled anonymized?
- Anonymized — salted sha2 can never be reversed
- Anonymized once access is limited by a SELECT grant
- Still personal data until an ABAC mask hides postcode
- **Still personal data, because the salt and the exact birth_date and postcode allow linkage** ✅

**Why:** This is pseudonymization, which is still personal data under GDPR.

### Q15. A dynamic view masks `ni_number`, but a reporting group also has SELECT on the base table. Assessment?
- The group sees masked values, since view logic also runs on the base table
- **The reporting group reads ni_number in the clear, so a column mask on the base table is the safer control** ✅
- The group loses access, since a dynamic view replaces base-table grants
- The group reads it in the clear, so one more CASE branch in the view fixes it

**Why:** Dynamic views only protect access through the view. Column masks / ABAC on the base table apply on every path.

### Q16. With deletion vectors: DELETE affected 1 row, `numRemovedFiles = 0`, `numFiles` unchanged, query returns no rows. What does this show?
- The rows are gone from storage
- The rows can never be purged
- The delete failed
- **The rows are hidden from queries, while their values still sit in the unchanged data file** ✅

**Why:** Physical removal needs `REORG TABLE ... APPLY (PURGE)` then `VACUUM` after retention.

### Q17. Schema-level ABAC policy `TO pharmacy_analysts EXCEPT pharmacist_reviewers` matching `phi_level = high`. A new table's `patient_mobile` is later tagged `phi_level = high`. What does each group see?
- Both see masked values until SET MASK is attached
- Reviewers masked, analysts originals
- Both see originals until the policy is recreated
- **Analysts see masked values and reviewers see the originals, with no change to the policy** ✅

**Why:** Schema-scoped ABAC policies cover future tables and match tags at query time.

### Q18. One division's tags would exceed the account's governed tag limit; its sensitive columns still need protection now. How?
- **Attach SET MASK and SET ROW FILTER to that division's tables and keep ABAC everywhere else** ✅
- Use free-form tags matched with `has_tag()` in ABAC
- Create extra governed tags in a second workspace
- Move the whole estate to SET MASK / SET ROW FILTER

**Why:** ABAC matches governed tags only; the limit is per account. Table-level masks and row filters don't depend on tags.

### Q19. A PM says "Databricks is HIPAA certified, so our workspace is covered from day one." Accurate correction?
- HIPAA is an attestation each workspace earns once UC governs every table
- HIPAA is a certification every workspace inherits
- HIPAA is a regulation that binds only the cloud provider
- **HIPAA is a regulation Databricks supports, so the team still enables the compliance security profile** ✅

**Why:** Shared responsibility: sign a BAA, enable the compliance security profile (HIPAA standard), and run your own controls.

### Q20. A draft erasure-request table copies emails and names into notes, adds a row per job rerun and has no request ID. Best redesign per the request control plane pattern?
- Track requests in a spreadsheet outside Databricks
- Keep one row per run and add a requester_email column
- Use each requester's email as the primary key
- **Key one row per request on a request ID, write it with MERGE and store a pseudonymous subject key** ✅

**Why:** Idempotent (MERGE, no duplicates on rerun), minimal PII in the control plane itself, governed and auditable in UC.
