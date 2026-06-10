[Contact Details Extractor](https://apify.com/taroyamada/contact-details-extractor?fpr=data)

RevOps, support ops, compliance reviewers, and data teams use this actor to turn Public pages from websites supplied by the user into a clean dataset for Site QA & Content Intelligence Pack.
Provide focused source inputs, keep the first run small, and expand only after the output shape is useful.
Each emitted row includes source context, timestamps, and fields designed for monitoring, QA, research, or workflow handoff.

## Store Quickstart

Start with owned or target-account websites, review source pages, and export only verified public contact-channel rows.

Recommended first run:

```
{
  "urls": [
    "https://example.com/contact"
  ],
  "includeSocialLinks": true,
  "limit": 25,
  "delivery": "dataset",
  "dryRun": false
}
```

## Input examples

### Company site

```
{
  "urls": [
    "https://example.com/contact"
  ],
  "includeSocialLinks": true,
  "limit": 25,
  "delivery": "dataset",
  "dryRun": false
}
```

### Account data hygiene

```
{
  "domains": [
    "example.com"
  ],
  "paths": [
    "/contact",
    "/about"
  ],
  "limit": 25,
  "delivery": "dataset",
  "dryRun": false
}
```

### Webhook validation

```
{
  "urls": [
    "https://example.com/support"
  ],
  "delivery": "webhook",
  "webhookUrl": "https://example.com/webhook",
  "dryRun": false
}
```

## Sample output

```
{
  "meta": {
    "actorName": "contact-details-extractor",
    "actorTitle": "Contact Details Extractor",
    "bundle": "Site QA & Content Intelligence Pack",
    "fetchedAt": "2026-05-06T00:00:00.000Z",
    "totalRows": 1
  },
  "rows": [
    {
      "actorName": "contact-details-extractor",
      "rowType": "public_contact_channel",
      "domain": "example.com",
      "sourceUrl": "https://example.com/contact",
      "email": "support@example.com",
      "phone": "+1 555 0100",
      "socialUrls": [
        "https://www.linkedin.com/company/example"
      ],
      "fetchedAt": "2026-05-06T00:00:00.000Z"
    }
  ],
  "warnings": []
}
```

## Output fields

- `rowType`
- `domain`
- `sourceUrl`
- `email`
- `phone`
- `socialUrls`
- `confidence`
- `warnings`
- `fetchedAt`

Rows also include source URLs, fetch timestamps, warnings when a source is partial, and stable IDs when the workflow supports recurring change detection.

## Pricing and no-change runs

$0.001 actor start and $0.008 per verified public contact-channel row. Empty scans and unverified rows should not create dataset charges.

The default dataset is the billable surface. Dry runs, validation-only runs, missing-key warnings, and unchanged recurring polls should not write payable default-dataset rows.

## Compliance guardrails

- Use with public pages and a lawful basis for downstream processing.
- Designed for account data hygiene, support-channel inventory, and compliance review.
- Bulk promotional messaging and consent-free communication workflows are outside the intended use.
- Do not use provider emblems or wording that implies approval by an upstream data provider.

## See also

- [website-content-extractor](https://apify.com/taroyamada/website-content-extractor)
- [bulk-url-health-checker](https://apify.com/taroyamada/bulk-url-health-checker)
- [broken-link-checker](https://apify.com/taroyamada/broken-link-checker)