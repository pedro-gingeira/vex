# Architecture

This is the shape of the system, not a deployment guide. Hostnames, ports, user
names and file paths are left out on purpose.

## Components

```mermaid
flowchart LR
    subgraph Clients
        B["Browser / PWA<br/>React 19 + TypeScript"]
        X["Chrome extension<br/>on marketplace seller pages"]
    end

    subgraph Server["Linux server"]
        N["Nginx<br/>TLS, rate limits"]
        subgraph Prod["Production channel"]
            A["FastAPI app<br/>API + static front end"]
        end
        subgraph Test["Test channel"]
            AT["FastAPI app<br/>next version"]
        end
        T["systemd timers<br/>collectors, invoices, alerts,<br/>backup, restore test, dependency audit"]
        P["Promote step<br/>fast-forward + restart + health check"]
        DB[("PostgreSQL<br/>row-level security per tenant")]
    end

    subgraph Marketplaces
        ML["Mercado Livre API"]
        SH["Shopee API"]
    end

    BK[("Off-site backup<br/>encrypted, key not on server")]
    PU["Web Push service"]

    B -->|HTTPS| N
    X -->|HTTPS| N
    N --> A
    N --> AT
    A --> DB
    AT --> DB
    T --> DB
    T -->|OAuth, official endpoints| ML
    T -->|signed requests| SH
    A -->|writes: prices, promotions, SKU fixes| ML
    A -->|writes| SH
    ML -->|webhook: order changed| N
    SH -->|webhook: order changed| N
    A -->|push notification| PU
    PU --> B
    T -->|nightly dump, encrypted| BK
    P -.->|moves production to a tested commit| A
```

## Data flow

**Reading from the marketplaces.** A single collector timer runs every few
minutes and walks every active tenant. For each store account it asks the
marketplace for orders changed since the last run (by creation date on one
platform, by update time on the other), then for listings, fees, shipping and
wallet or statement lines. A lock prevents two runs from overlapping; if one is
still running, the next one skips instead of competing. A new client is picked
up on the next cycle with no server change, because the tenant list comes from
the database.

**Webhooks.** When a marketplace notifies an order change, the app records it
and fetches the order through the official API. The webhook speeds things up;
the scheduled collector is still the backstop, so a missed notification is
caught on the next cycle.

**Writing to the marketplaces.** Price changes, promotion entries and SKU fixes
are explicit user actions in the panel. Each one goes through the account's own
OAuth token, which is stored per tenant and per account.

**Inside the database.** Every request and every job sets the tenant for its
transaction before touching data. Row-level security filters on that value, so
a query that forgets a tenant filter still only sees its own rows, and a query
with no tenant set sees nothing. Writes through the API also go to an
append-only audit trail.

**To the user.** The front end is a compiled React app served as static files;
the API returns JSON. New orders and loss-making orders trigger Web Push
notifications to installed devices. The Chrome extension reads the same API to
show cost, margin and stock on the marketplace's own pages.

**Release.** Code reaches the test channel first. Production moves only by the
promote step, which accepts only a commit already on the main branch, restarts
the service and waits for a healthy response. Schema migrations are applied
before promotion because both channels share one database.

**Backup.** A nightly dump stays on the server for a weekly automatic restore
test. The copy that leaves the server is encrypted with a public key; the
matching private key is kept off the server.

## Scheduled jobs

| Job | Purpose |
|---|---|
| Collector | Incremental sync of orders, listings, fees and statements for all tenants |
| Invoice and tax fetch | Picks up fiscal data that arrives hours after the sale |
| Alerts | Notifies on operational problems |
| Heartbeat | Records that the scheduled jobs are alive |
| Backup | Nightly database dump, encrypted copy sent off the server |
| Restore test | Weekly restore of the latest backup into a scratch database |
| Dependency audit | Weekly `pip-audit` against the pinned requirements |

## Front end

The panel started as a single large HTML file and was split into modules, then
moved to React 19 + TypeScript built with Vite. The build output is committed,
so the server never compiles anything at deploy time. Screens are being moved
to React components one at a time and compared side by side with the old ones.
Mobile gets its own layout only for the three screens people use on a phone;
the rest get a usable minimum.
