# Global Commerce Order Management

Order-to-cash backbone for an international online retailer: one platform
that sells in 20 countries and 14 currencies across three sales regions,
built with the SAP Cloud Application Programming Model (CAP) and deployed to
SAP BTP, Cloud Foundry, with SAP HANA Cloud.

| | |
| --- | --- |
| Regions | EMEA (seller: DE), Americas (seller: US), Asia Pacific (seller: SG) |
| Countries | DE, FR, IT, ES, NL, AT, IE, PL, SE, GB, CH, AE, US, CA, MX, BR, IN, JP, SG, AU |
| Currencies | EUR, GBP, CHF, SEK, PLN, USD, CAD, MXN, BRL, INR, JPY, SGD, AUD, AED |
| Languages | English, German, French, Spanish, Japanese |
| Runtime | Node.js 22 on Cloud Foundry (builds on Node.js 20 and 22) |

## What it does

- **Storefront API** for the web shop and mobile apps: country price lists,
  live quotes with tax, promotions and shipping, checkout with idempotency
  keys, order tracking, cancellation and returns.
- **Pricing and tax**: VAT, GST, US sales tax and Japanese consumption tax;
  tax-inclusive or exclusive prices per country; EU reverse charge for B2B;
  zero-rated exports; volume discounts; percentage and fixed promotions with
  redemption limits; currency-correct rounding (yen without decimals).
- **Inventory** across seven fulfilment centres, reserved at checkout with
  conditional updates so the last unit is never sold twice.
- **Risk and credit**: rule-based fraud screening puts risky orders on hold
  for review; B2B invoice orders are checked against the credit limit.
- **Payments**: authorization at checkout, capture on first shipment, partial
  and full refunds. The service only handles PSP tokens, never card data.
- **Fulfilment**: pack, ship and deliver parcels per warehouse; carrier
  tracking links; loyalty points and segment upgrades on delivery.
- **Back office** for customer service: regional work lists, hold release,
  cancellations, returns approval and refunds, full status history and an
  append-only audit log.
- **Analytics**: revenue by country, day and product in EUR, plus KPIs.

## Repository layout

```
app/                 Fiori elements apps (orders, products, inventory) and launch page
  services.cds       UI annotations entry point
db/                  Domain model
  common.cds         Regions, country/currency extensions, shared types
  master-data.cds    Customers, catalog, prices, promotions, tax, FX, logistics
  sales.cds          Orders, payments, shipments, returns, audit log
  analytics.cds      Reporting views
  data/              Reference data deployed to every landscape
srv/                 Services and business logic
  *-service.cds/js   Storefront, order management, catalog, fulfilment, analytics
  lib/               Pricing, tax, FX, allocation, fraud, payments, workflows
  _i18n/             Error messages in five languages
  server.js          Health endpoint, correlation IDs, security headers
_i18n/               UI labels
test/unit/           Unit tests of the business engines
test/integration/    End-to-end tests against a running server
test/data/           Sample customers for development and tests only
scripts/             Build helper and sample data generator
.deploy/app-router/  Application router (login, routing)
mta.yaml             Cloud Foundry deployment descriptor
mtaext/              Landscape-specific sizing (dev, prod)
xs-security.json     Roles, scopes and user attributes
docs/                Architecture, API and operations guides
```

## Run locally

```sh
npm ci
npm run watch          # http://localhost:4004, in-memory SQLite with sample data
npm test               # 82 unit and end-to-end tests
```

Open http://localhost:4004/launchpad.html. Development uses mocked users
(password `demo` for all), defined in `.cdsrc.json`:

| User | Role | Scope |
| --- | --- | --- |
| lena (DE), hugo (FR), emma (US), haruto (JP), priya (IN), oliver (GB), lucas (BR), lukas (CH), noah (CA) | Customer | own orders and returns |
| blocked | Customer | blocked account, for testing |
| nordwerk, lumiere | Customer (B2B) | own orders, invoice payment |
| agent.emea, agent.amer, agent.apac | OrderAgent | orders of one region |
| manager | OrderManager, Analyst | all regions, hold release, refunds |
| catalog | CatalogManager | products, prices, promotions, tax, FX |
| clerk.fra, clerk.rtm, clerk.nj, clerk.sin | WarehouseClerk | one warehouse |
| analyst | Analyst | reporting |

Example: place an order as Lena in Germany.

```sh
curl -u lena:demo -X POST localhost:4004/odata/v4/storefront/placeOrder \
  -H 'content-type: application/json' \
  -d '{"items":[{"sku":"GC-EL-1001","quantity":1}],"promotionCode":"WELCOME10","paymentToken":"tok_visa","idempotencyKey":"cart-123"}'
```

Payment tokens starting with `tok_decline` simulate a declined card.

## Build and deploy

```sh
npm run build:mta                       # mbt build -> mta_archives/global-commerce-oms_1.0.0.mtar
cf deploy mta_archives/*.mtar -e mtaext/prod.mtaext
```

Prerequisites in the subaccount: SAP HANA Cloud instance, entitlements for
XSUAA (application) and HANA HDI (hdi-shared), Cloud Foundry space.

After deployment, assign role collections to users. `GCO_OrderManager`,
`GCO_CatalogManager` and `GCO_Analyst` are created automatically. Roles with
attributes (Customer, OrderAgent, WarehouseClerk) need the attribute value per
user, for example Region = EMEA: create them in the BTP cockpit or map the
attribute from your identity provider.

Customers in `test/data` are not deployed to HANA. In production, customer
records come from your customer master or registration flow, and each shop
user carries the `CustomerID` attribute.

## CI/CD

The repository builds with SAP Project "Piper" `mtaBuild` on the standard
`devxci/mbtci-java11-node20` image (Node 20.18.1). CAP 9 is used because CAP 10
requires Node 22.12. To move to CAP 10, switch the build image to a Node 22
variant first.

## Further reading

- [docs/architecture.md](docs/architecture.md): domain model, flows and design decisions
- [docs/api.md](docs/api.md): service endpoints and examples
- [docs/operations.md](docs/operations.md): scaling, monitoring and runbooks
