# Sinalite API — Distilled Reference for ENOUNCE

> This is not a copy of Sinalite's documentation. It's our project-specific
> distillation: what we use, how we use it, what to watch for, and the gotchas
> discovered during implementation.
>
> Canonical API docs: https://api.sinalite.com
> (Web portal for credential management: the CMS provisioned per account.)

## Environments

| Env | API base URL | Portal |
|---|---|---|
| Sandbox | `https://api.sinaliteuppy.com` | `https://apifrontend_stage.sinaliteuppy.com/` |
| Production | `https://liveapi.sinalite.com` | `https://liveapi.sinalite.com/` (docs) |

Credentials are distinct per environment. Sandbox credentials will not
authenticate against production and vice versa.

## Authentication

OAuth 2.0 Client Credentials flow.

**Endpoint:** `POST {API_BASE}/auth/token`

**Request body (JSON):**
```json
{
  "client_id": "...",
  "client_secret": "...",
  "audience": "https://apiconnect.sinalite.com",
  "grant_type": "client_credentials"
}
```

**Response:**
```json
{
  "access_token": "eyJ...",
  "token_type": "Bearer",
  "expires_in": 86400
}
```

**ENOUNCE rules:**
- Token is cached server-side (Supabase `sinalite_token_cache` table or
  in-memory on the server) for `expires_in - 60` seconds.
- Never call `/auth/token` on every customer request — it will burn rate
  limit and latency.
- The `audience` claim is always `https://apiconnect.sinalite.com` for
  both sandbox and production.

**Using the token:** attach to every subsequent request as
`Authorization: Bearer <access_token>`.

## Products — Catalog

**List all products:** `GET {API_BASE}/product`

Returns an array of products with basic metadata. Example response item:
```json
{
  "id": 1,
  "sku": "businesscard_14pt_profit_maximizer",
  "name": "Business cards 14pt (Profit Maximizer)",
  "category": "Business Cards",
  "enabled": 1
}
```

**Get product details:** `GET {API_BASE}/product/{id}/{storeCode}`

Returns option groups (size, quantity, stock, coating, turnaround, etc.)
available for this product under our specific reseller account. The
`storeCode` is our reseller store identifier, issued by Sinalite.

Each option group has an array of valid values with their IDs. A price
query combines IDs across groups. Example option-group shape:
```json
{
  "group": "qty",
  "name": "100",
  "id": "7"
}
```

**ENOUNCE rules:**
- The full catalog is synced to our Postgres `products` table nightly via
  a cron job. Customer-facing pages read from our DB, not Sinalite live.
- Option details (from `/product/{id}/{storeCode}`) are cached with a
  short TTL (1 hour) since they change less frequently than price.
- `enabled: 0` products are excluded from our storefront even if they
  sync — the architect may explicitly enable them in the ENOUNCE admin.
- We maintain our own curated subset of Sinalite products in v1; not
  every SKU gets listed.

## Pricing — Live Quote

**Endpoint:** `POST {API_BASE}/price/{id}/{storeCode}`

**Request body:**
```json
{
  "productOptions": {
    "qty": "7",
    "size": "59",
    "Stock": "30",
    "Coating": "133",
    "Turnaround": "140"
  }
}
```

The option values are **IDs**, not labels. Matching the IDs to human-
readable labels requires data from `/product/{id}/{storeCode}`.

**Response:** pricing breakdown including base price and shipping options.

**ENOUNCE rules:**
- Prices are fetched live on every product detail page option change.
  Debounced (300ms) to avoid hammering the API during rapid selection.
- Prices are **never** persisted in our DB. Sinalite's prices can change
  and a stale price becomes a margin disaster.
- Our markup is applied server-side after receiving the Sinalite quote.
  Markup logic lives in `src/lib/pricing.ts`.
- Shipping quotes returned by Sinalite are used to populate the shipping
  selection at checkout — we do not apply a shipping markup in v1.

## Order Submission

**Endpoint:** `POST {API_BASE}/order/new`

**Request body (abbreviated):**
```json
{
  "items": [
    {
      "productId": 1,
      "options": {
        "Stock": "30",
        "size": "4",
        "qty": "105",
        "Coating": "93",
        "Turnaround": "140"
      },
      "files": [
        { "type": "front", "url": "https://..." },
        { "type": "back",  "url": "https://..." }
      ]
    }
  ],
  "shippingInfo": {
    "ShipFName": "...", "ShipLName": "...", "ShipEmail": "...",
    "ShipAddr": "...", "ShipCity": "...", "ShipState": "ON",
    "ShipZip": "...", "ShipCountry": "CA",
    "ShipPhone": "...", "ShipMethod": "UPS Standard"
  },
  "billingInfo": { /* similar shape */ }
}
```

**ENOUNCE rules:**
- Orders are submitted **only after** Stripe payment confirmation. The
  Stripe webhook handler triggers the Sinalite order submission.
- The `files[].url` points to our Supabase Storage bucket via a signed
  URL with a long expiry (30 days minimum — Sinalite needs time to fetch
  the artwork server-side).
- The returned Sinalite order ID is stored in our `orders.vendor_order_id`
  column for status lookups.
- Shipping info comes from the customer's checkout — validated against
  the address format Sinalite expects (US/CA state codes, postal format).
- Billing info can reuse shipping info unless the customer specifies a
  separate billing address.
- Blind shipping is handled by Sinalite by default under a reseller account.
  Confirm with Sinalite support that blind shipping is enabled on the
  ENOUNCE account before going live.

## Order Status (TBD — Verify Endpoint)

The 2023 dev chat referenced order status lookups but the specific endpoint
wasn't captured. To verify against Sinalite's current API:
- Does `GET /order/{id}` return status + tracking?
- Is there a webhook for status changes?
- What are the status state values (processing, printing, shipped, etc.)?

**Task:** confirm with Sinalite documentation or support during Phase 1.
Log the answer here when known.

## Gotchas & Known Quirks

- **Option values are IDs, not strings.** A "14pt stock" is a numeric ID,
  not the string "14pt". Always use the IDs from `/product/{id}/{storeCode}`.
- **storeCode is required on pricing and details endpoints.** Missing it
  returns empty or error responses that can be mistaken for "no options
  available." Always include the storeCode for our reseller account.
- **Currency on the pricing response** is Sinalite's base currency (USD
  historically). Confirm with a real API call during Phase 1 whether our
  Canadian reseller account returns CAD — if not, we apply a conversion.
- **Artwork URLs must be publicly fetchable from Sinalite's servers.**
  Signed URLs with long expiry work; URLs requiring our auth do not.
- **Blind shipping must be explicitly enabled on the reseller account.**
  Default behaviour varies. Confirm.
- **Turnaround times are production only — they do not include shipping.**
  Customer-facing delivery estimates need to combine Sinalite turnaround
  with the shipping method's transit time.

## TypeScript Client Location

`src/lib/sinalite/` — module structure:
- `client.ts` — token management and base fetch wrapper.
- `products.ts` — catalog list, product details.
- `pricing.ts` — live price quote with markup application.
- `orders.ts` — order submission, status lookup.
- `types.ts` — shared response types, option group shapes.
- `errors.ts` — Sinalite-specific error types and mapping.

No UI code lives in `src/lib/sinalite/`. UI concerns are in
`src/components/` and `src/app/`.

## Reference Payloads

Canonical request/response examples live in `src/lib/sinalite/__fixtures__/`
once the TypeScript client is built. These are snapshots of real sandbox
responses used for unit tests — they are the ground truth for shape
assertions, more reliable than any documentation including this file.
