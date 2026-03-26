# Setting Up API Monitoring from an OpenAPI Spec

This guide shows how to use an OpenAPI (Swagger) specification to set up comprehensive API monitoring with [Rumbliq](https://rumbliq.com?utm_source=github&utm_medium=repo&utm_campaign=devacq-w1).

## Why Monitor from OpenAPI Specs?

OpenAPI specs define the contract your API is supposed to follow. By monitoring the endpoints defined in the spec, you can:

- **Detect drift** between the spec and the live API
- **Catch breaking changes** before they reach your users
- **Verify** that deployments match the documented contract
- **Monitor** third-party APIs you depend on against their published specs

## Step 1: Get the OpenAPI Spec

Most APIs publish their spec at a well-known URL:

```
https://api.example.com/openapi.json
https://api.example.com/swagger.json
https://api.example.com/v1/openapi.yaml
https://api.example.com/docs/openapi
```

You can also find specs on:
- [APIs.guru](https://apis.guru) — directory of public API specs
- [SwaggerHub](https://app.swaggerhub.com) — hosted specs
- The API provider's developer docs

## Step 2: Import into Rumbliq

Rumbliq supports direct import from OpenAPI specs via the dashboard:

1. Go to [Monitors > Import](https://rumbliq.com/monitors/import?utm_source=github&utm_medium=repo&utm_campaign=devacq-w1)
2. Choose **OpenAPI / Swagger**
3. Paste the spec URL or upload the JSON/YAML file
4. Rumbliq will parse all `GET` endpoints and create monitors for each
5. Review and customize intervals, severity, and auth settings
6. Click **Create Monitors**

## Step 3: Configure Authentication

For authenticated APIs, add credentials in the [Credential Vault](https://rumbliq.com/credentials?utm_source=github&utm_medium=repo&utm_campaign=devacq-w1):

| Auth Type | Setup |
|-----------|-------|
| Bearer Token | Add as `bearer` credential, reference in monitor |
| API Key (header) | Add as `api_key` credential with header name |
| API Key (query) | Add as `api_key` credential with query parameter name |
| Basic Auth | Add as `basic` credential with username/password |
| OAuth2 | Add as `oauth2_client` with client ID/secret (Rumbliq handles token exchange) |

## Step 4: Choose What to Monitor

Not every endpoint needs monitoring. Focus on:

### High Priority (check every 1-5 min)
- Endpoints your app calls on every request (auth, user profile)
- Payment and billing endpoints
- Core data retrieval (list/get operations your UI depends on)

### Medium Priority (check every 5-15 min)
- CRUD operations for main resources
- Search and filter endpoints
- Webhook payload schemas

### Low Priority (check every 30-60 min)
- Admin/management endpoints
- Reporting and analytics
- Rarely-used operations

## Step 5: Set Up Alerts

Configure where you want to be notified:

- **Slack** — real-time team notifications
- **Email** — for on-call or individual monitoring
- **Webhook** — integrate with PagerDuty, OpsGenie, or custom systems

Set severity levels to route alerts appropriately:
- `critical` — breaking changes (removed fields, type changes) → page on-call
- `warning` — additive changes (new fields, new endpoints) → Slack channel
- `info` — cosmetic changes (description updates) → daily digest

## Example: Monitoring a Stripe-like API

Given an OpenAPI spec with these paths:

```yaml
paths:
  /v1/customers:
    get:
      summary: List customers
  /v1/customers/{id}:
    get:
      summary: Get customer
  /v1/payment_intents:
    get:
      summary: List payment intents
  /v1/subscriptions:
    get:
      summary: List subscriptions
```

Rumbliq would generate monitors for each `GET` endpoint. You'd then:

1. Add your Stripe test key to the credential vault
2. Set payment endpoints to `critical` severity with 5-min intervals
3. Set listing endpoints to `warning` severity with 15-min intervals
4. Route critical alerts to PagerDuty, warnings to Slack

## Manual Config from OpenAPI

If you prefer YAML configs (like the ones in this repo), you can manually translate:

```yaml
# From OpenAPI path: GET /v1/customers
monitors:
  - name: "My API - List Customers"
    url: "https://api.example.com/v1/customers?limit=1"
    method: GET
    headers:
      Authorization: "Bearer ${API_KEY}"
    interval: 300
    alertOnDrift: true
    severity: critical
```

**Tips:**
- Add `?limit=1` to list endpoints to minimize response size
- Use test/sandbox credentials when possible
- Start with `GET` endpoints — they're read-only and safe to poll

## Next Steps

- Browse [example configs](../examples/) for popular APIs
- Use `rumbliq-init.sh` to scaffold a config for any API
- Sign up at [rumbliq.com](https://rumbliq.com?utm_source=github&utm_medium=repo&utm_campaign=devacq-w1) to start monitoring

---

Questions? Open an issue in this repo or reach out at [rumbliq.com](https://rumbliq.com?utm_source=github&utm_medium=repo&utm_campaign=devacq-w1).
