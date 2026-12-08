# Decisions

Each entry: the situation, what was decided, what it costs. These are the
decisions that shaped the system most, not a full log.

## 1. Tenant isolation is enforced in the database

**Context.** VEX started as a tool for one business and became multi-tenant. In
the first multi-tenant version, isolation depended on every query remembering a
`WHERE tenant = ...` clause. One forgotten clause in hundreds of queries is
enough to show one client's data to another.

**Decision.** Isolation moved into PostgreSQL with row-level security. Every
data table has a non-null tenant column, RLS enabled and forced, and a policy
that compares the row's tenant with a per-transaction setting. The application
connects as a role that is not a superuser and cannot bypass RLS. Only a small
login role can read the few tables needed to find out who the user is, and
nothing else. The policy set is reapplied on every startup, so code and database
cannot drift apart for long.

The isolation was **tested against the production database**, not only read in
code: with no tenant set, every table returned zero rows; with a made-up tenant,
zero rows; an update aimed at another tenant's row changed nothing, while the
same update as the owner changed one row (proving the test could write at all).

**Trade-off.** Every background job and every one-off script must set the tenant
explicitly. Forgetting it does not raise an error; it returns empty results,
which once looked exactly like an empty database. The fix was a single context
helper that all jobs use, and a habit of checking a known count before trusting
a zero.

## 2. Fail closed: nothing leaks

**Context.** Early on, a function that resolved the current tenant fell back to
the default tenant when there was no session. It was convenient during
development and would have been a leak in production.

**Decision.** Missing identity means an empty answer, never a default. Rules
that follow from it:

- A write route is created together with its authorization guard; the public
  allowlist is not a write protection.
- The allowlist question is "does a screen without a session need this?", not
  "is this dangerous?".
- New tables are created with the tenant column `NOT NULL`, because a null
  tenant defeats the policy.
- The public health endpoint says only whether the service is up; details
  require an operator session.
- Two-factor authentication (TOTP), cross-origin write refusal, security
  headers, and an append-only audit trail of every API write.

**Trade-off.** Bugs show up as empty screens instead of wrong numbers. That is
the intended failure, but an empty screen is harder to diagnose than an error
message, so the logs have to say why something came back empty.

## 3. Test channel, explicit promotion, migrations first

**Context.** VEX is used every day by real operations. Pushing straight to
production meant a typo in one screen could take down the whole panel, and
"the commit says it is deployed" proved false more than once.

**Decision.** Two checkouts of the same repository run side by side: a test
channel that follows the main branch, and production that follows a release
branch. Operators can switch their own browser to the test channel. Production
moves only through a promote step, available as a button in the panel. It
accepts only a full commit hash that is already on the main branch, moves the
release branch by fast-forward, restarts the service, waits for a healthy
response and records who promoted what. If production moves any other way, the
panel flags it.

Both channels share one database. A migration therefore takes effect the moment
it runs, not at promotion. The rule: run the migration before promoting any code
that reads the new table or column, and write migrations that the currently
running code can live with.

**Trade-off.** Destructive schema changes (dropping or renaming a column) need
two releases: first stop reading it, then remove it. And the question "what is
live right now?" is answered by checking the server, never by reading the git
log.

## 4. Off-site backups encrypted with a key the server does not have

**Context.** The nightly dump lived on the same disk as the database. Losing the
server would lose both. Sending it elsewhere in clear text would move the risk,
not remove it.

**Decision.** The off-site copy is encrypted with a public key. The private key
was generated on the developer's own machine and never touched the server. This
was verified with a real dump: the server encrypted it, failed to decrypt it,
and the off-server key decrypted it to a byte-identical file (same checksum).

A local copy stays on the server so that a weekly job can restore it into a
scratch database automatically. A backup nobody has restored is a hope, not a
backup. The dump does not include the application's secrets file, so the dump
alone cannot unlock stored credentials.

**Trade-off.** Losing the private key loses every off-site copy. The key has no
expiry and no passphrase, deliberately: for a disaster-recovery key, the most
likely failure is forgetting the passphrase, not theft. Its protection is where
it is stored.

## 5. Official APIs and webhooks, with jobs that are safe to run twice

**Context.** Marketplace data feeds the books: fees, shipping, payouts. Scraping
seller pages would be faster to start and would break silently. Some data
(for example, search ranking) is not offered by the official APIs at all.

**Decision.** Everything that feeds numbers comes from official APIs, with OAuth
tokens stored per tenant and per store account. Webhooks are used where the
marketplace offers them, to see order changes sooner; a scheduled incremental
collector stays as the backstop. One collector serves all tenants, with a lock
so that overlapping runs skip instead of fighting.

Jobs are written to be harmless when run twice. Reads are incremental and upsert
by the marketplace's own ids. Batch writers that *add* to a value (not just set
it) carry the value they expect to find and the target: if they find the old
value they act, if they find the target they do nothing, and if they find
anything else they refuse and report. That rule came from a real double run.

**Trade-off.** Slower to build, and features that depend on data the
marketplaces do not expose are left out rather than approximated. The Chrome
extension adds context on top of the marketplace pages, but it reads from VEX,
not the other way round.

## 6. Three stock measures, not one

**Context.** "How much stock do we have?" had three different answers depending
on who asked. The warehouse meant what is on the shelf. Sales meant what can be
sold. Purchasing meant what will be there next week. One number trying to be
all three was wrong for everyone, and some corrections were being subtracted
twice.

**Decision.** Three named measures:

| Measure | Answers | Built from |
|---|---|---|
| Physical | What is on the shelf | Last count, minus shipped, plus confirmed incoming invoices, minus manual exits |
| Effective | What can be sold | The system's working number; everything that sells or plans reads from it |
| Estimated | What will be there by date X | Effective plus expected arrivals, only when asked |

Details that mattered: a box already labeled and waiting at shipping when the
count was taken is not deducted again; a count is frozen when confirmed, not
when the session is closed days later; kit sales consume their base products.

**Trade-off.** More to explain on screen, and every label had to be checked so
that a card titled "physical" really shows the physical number.

## 7. Reconciliation as two lists of loose ends

**Context.** Marketplace payouts rarely match the order total: fees, shipping
credits, discounts, returns. The first design was a reconciliation report with
percentages. It was accurate and not useful; nobody acts on a percentage.

**Decision.** Every marketplace follows the same accounting path. A sale becomes
a receivable dated on the sale. When the credit lands in the marketplace wallet
or bank statement, it settles the receivable. The screen shows only two lists:

1. orders that should have been paid and were not (cancelled and returned orders
   are excluded, since they are not supposed to be paid);
2. money that arrived and is not attached to any order.

The overall match rate is context in a corner, not the screen.

**Trade-off.** Order of operations matters: the expected values must be written
and correct before reconciliation runs, or it creates "money missing" alerts
that are not real.
