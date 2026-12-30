# NYC multifamily sales — 2026 (Manhattan, Brooklyn, Bronx, Queens)

**Answer: yes, it is possible.** Using the live CoStar browser bridge on the VPS
(the same one the `costar-mcp` / `costar-sdk` uses), the CoStar **Sale Comps**
search returns every multifamily sale in the four boroughs for 2026. This folder
is the resulting list.

| File | What it is |
|---|---|
| `nyc_multifamily_sales_2026.csv` | The list, one row per sale (2,108 rows) |
| `nyc_multifamily_sales_2026.json` | Same rows, full field set |
| `pull_nyc_sales_2026.py` | The script that pulled it (run on the VPS) |
| `nyc_multifamily_sales_2026_enriched.csv` | The list plus property-level enrichment (106 columns) |
| `nyc_multifamily_sales_2026_enriched.json` | Same, full field set |

## Result

| Borough | Sales (2026) |
|---|---:|
| Brooklyn | 965 |
| Manhattan | 486 |
| Queens | 391 |
| Bronx | 266 |
| **Total** | **2,108** |

- 1,366 rows carry a sale price (65%); the rest are CoStar public-record
  transactions with no reported price.
- 2,108 unique `SaleCompKeyId`s, no duplicates.
- All rows: `SaleStatus = Sold`, `SaleDate` in 2026, `PropertyType = Multifamily`.

## How it was pulled (live, 2026-12-30)

CoStar was reached through the VPS bridge at `http://127.0.0.1:19229/web`
(container `costar-cook`, browser CDP `127.0.0.1:19225`), which owns the logged-in
`product.costar.com` session. Endpoints:

- `POST /home/api/v1/search/sale-comps/placards` — search + key ids
- `POST /home/api/v1/search/sale-comps/list/by-key-ids` — full rows

Criteria (identical for all four boroughs, one bounding box each):

```json
{
  "BoundingBox": {"UpperLeft": {...}, "LowerRight": {...}},
  "ListingType": 0,
  "Property": {
    "PropertyTypes": [11],
    "Building": {"Multifamily": {"Condos": 1, "Cooperative": 1}}
  },
  "Sale": {
    "SaleComp": {
      "ReturnPortfoliosAsIndividuals": true,
      "ExcludeNonArmsLength": true,
      "SaleStatuses": [5],
      "SoldDate": {"Minimum": "2026-01-01T00:00:00.000Z"}
    }
  }
}
```

- `PropertyTypes: [11]` = Multifamily (the account's product).
- `SaleStatuses: [5]` = Sold (completed sales only).
- `SoldDate.Minimum` = 2026-01-01. CoStar's schema only supports a minimum date
  (no maximum), which is fine here because "today" is 2026-12-30 — everything
  returned is in 2026.
- `Building.Multifamily.Condos: 1` / `Cooperative: 1` are CoStar's condo / co-op
  **exclusion** filters on the Sale Comps search (they remove condo and co-op
  unit sales). A residual 24 rows still flagged `IsAllCondos` in the placards
  were removed client-side.
- `ExcludeNonArmsLength: true` and `ReturnPortfoliosAsIndividuals: true` match
  the Sale Comps page defaults.

### Geography

One bounding box per borough (generous enough to cover the whole borough),
union of the four searches, then filtered on the hydrated row's `County` field:

| Borough | County | Box (UpperLeft → LowerRight) |
|---|---|---|
| Manhattan | New York | 40.882,-74.022 → 40.698,-73.906 |
| Brooklyn | Kings | 40.740,-74.045 → 40.545,-73.833 |
| Bronx | Bronx | 40.918,-73.935 → 40.785,-73.765 |
| Queens | Queens | 40.810,-73.965 → 40.535,-73.690 |

Each borough box returned well under CoStar's 2,000-pin cap (962 / 1,268 / 322 /
1,130 placards), so nothing was truncated. The boxes overlap, so rows were
deduped by `SaleCompKeyId`.

## Notes and limits

- The CoStar account is **US multifamily only**. "All sales" here means all
  **multifamily** sales (apartment buildings), which is what the product covers.
- Condos and co-ops are excluded two ways: CoStar's `Condos`/`Cooperative`
  exclusion flags, then a client-side drop of rows the placard marks
  `IsAllCondos`.
- `SalePrice` is blank on public-record sales; use `sale_price` (numeric) or
  `sale_price_raw`.
- Data is as of **2026-12-30**; December is still filling in (102 sales recorded
  in December so far).
- `true_buyer` / `true_seller` / broker names are CoStar's entities; public-record
  rows often only have `recorded_buyer` / `recorded_seller`.
- The VPS bridge is a shared browser; other jobs can steal the tab. The pull
  script opens a fresh tab before each call and retries on the transient
  "no tab showing product.costar.com" 503.

## Enrichment

Yes — the list can be enriched, and the cheapest layer is bulk. The
`*_enriched.csv` file adds **property-level** fields to every sale by joining on
the sale comp's `PriPropertyId`:

- **Bulk, 2 HTTP calls for all 2,108 sales:** `POST /home/api/v1/search/properties/list/by-ids`
  accepts **2,000 ids per request** (2,059 unique properties → 2 calls). Adds
  `prop_condo`, `prop_construction_status`, `prop_year_built`, `prop_units`,
  `prop_building_sf`, `prop_style`, `prop_class`, `prop_vacancy`, `prop_rent_type`,
  `prop_true_owner`, `prop_recorded_owner`, `prop_property_manager`,
  `prop_loan_type`, `prop_origination_amount`, `prop_maturity_date`,
  `prop_last_sale_date`, `prop_last_sale_price`, flood/zoning and more (63 fields).
- **Sale comp row itself** already carried 72 fields; the enriched file exports
  the useful ones (buyer/seller ids and keys, brokers, cap rate, GRM, hold time,
  fund, recording/publication dates) plus the placard fields
  (`PropertyTypeDetail`, `SaleCompBasicInfo`, portfolio flags).

Coverage in the enriched file: `prop_recorded_owner` 2,012, `prop_true_owner`
1,683, `prop_origination_amount` 1,359, `prop_property_manager` 521,
`cap_rate` 358, `buyer_broker` 352.

### Deeper layer (optimized, optional)

- `POST /home/api/v1/properties/contacts` (`{"propertyId": id}`) adds
  `developer`, `ownerType`, `propertyManager`, `architect`, `saleBroker`,
  `freeHolder`. It is **per property**, so batch it: the bridge's
  `POST /home/api/v1/__batch__` takes **10 subrequests per HTTP** (mixed
  GET/POST). 2,059 properties → **~206 HTTP calls**, ~35–45 min at the bridge's
  ~10 s prelude per call.
- Richer contacts: `GET /properties/{id}/contact-details` (company/person ids,
  phones, emails, roles), same 10-per-batch pattern.
- Per-sale-comp detail endpoints (`/sale-comps/{id}/transaction`, `/contacts`,
  `/sale-conditions`) return **403 Forbidden** on this account — not usable.
- `sale-comps` list hydration is 2,000 ids per HTTP, so the comp side needs no
  per-row calls.

The contacts layer was started (10 properties done) but the VPS laptop browser
bridge began timing out mid-run; re-run `/tmp/enrich_contacts2.py` on the VPS
when the bridge is healthy to fill `contact_*` columns.
