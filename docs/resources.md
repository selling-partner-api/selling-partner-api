# Resources & External Links

A curated list of official SP-API documentation, tools, community hubs, and practical guides to help you explore further—beyond these field notes.

---

## Official Amazon Resources

-   **SP-API Documentation Hub** — central portal for guides, API reference, onboarding, SDKs, tutorials, error handling, and more. [Amazon Developer Docs](https://developer-docs.amazon.com/sp-api)
-   **API Health Dashboard** — monitor current SP-API status across regions. [developer.amazonservices.com](https://developer.amazonservices.com/)
-   **SP-API Release Notes & Changelog** — track API version updates, deprecations, Finances API, Seller Wallet, Shipment Invoicing, etc. [Amazon Developer Docs](https://developer-docs.amazon.com/sp-api/docs/sp-api-release-notes)
-   **SP-API Roles & Access Control** — understand how permissions map to API operations, restricted data access, and app authorization flow. [Amazon Developer Docs](https://developer-docs.amazon.com/sp-api/docs/roles-in-the-selling-partner-api)
-   **SP-API Endpoints & Regions** — correct endpoint domains and AWS regions per marketplace. [Amazon Developer Docs](https://developer-docs.amazon.com/sp-api/docs/sp-api-endpoints)
-   **Using Postman with SP-API** — step-by-step setup: import models, authorize, sandbox testing. [Amazon Developer Docs](https://developer-docs.amazon.com/sp-api/docs/using-postman-for-selling-partner-api-models)
-   **SP-API Postman Workspace** — ready-made collections, flows, environments for real-world scenarios and rapid experimentation. [Postman](https://www.postman.com/amazon-selling-partner-api/sp-api/overview)
-   **SP-API GitHub Projects** — Swagger models, code artifacts, samples, community issues, discussions. [GitHub](https://github.com/amzn/selling-partner-api-docs)

---

## Community & Guides

-   **"List Items on Amazon using SP-APIs" (Part 1)** — approachable guide with developer reflections. [Medium](https://marco-tibaldeschi.medium.com/list-items-on-amazon-using-sp-apis-part-1-5896e9cf2a6d)
-   **r/AmazonSeller / r/FulfillmentByAmazon (Reddit)** — peer support, troubleshooting, candid developer discussions. [Reddit](https://www.reddit.com/r/AmazonSeller/comments/otbu11/video_tutorial_in_connecting_to_amazon_spapi/)

---

## Reading a JSON_LISTINGS_FEED processing report

Count issue rows and affected messages separately. For example, these two entries in the processing report refer to **one** submitted message:

```json
[
  { "messageId": 7, "severity": "ERROR", "message": "Example error" },
  { "messageId": 7, "severity": "WARNING", "message": "Example warning" }
]
```

1. Match the report header's `feedId` to the submission receipt and check the seller. Message IDs are scoped to that feed.
2. Join top-level `issues[].messageId` to the original `messages[].messageId` to recover the SKU. Do not use the array index: message 7 could be the first entry.
3. Keep issues without a message ID separate. If an ID is present but absent from the submitted copy, check that you have the right files before retrying anything.

See Amazon's [v2 processing report schema](https://github.com/amzn/selling-partner-api-models/blob/main/schemas/feeds/listings-feed-processing-report-schema-v2.json). For a worked example with fictional data, try the [Kit feed issue checker](https://kit.chcbz.net/tools/amazon-listings-feed-issue-readback/). A processing report alone does not confirm that a listing is live.

---

## Summary Table

| Category             | Purpose                                                  |
| -------------------- | -------------------------------------------------------- |
| Official Docs & APIs | Authoritative references: onboarding, reference, roles   |
| Tools & Tutorials    | Postman setup, sandbox workflows, code samples           |
| Community & Stories  | Real dev experiences, Q&A, error patterns                |
| GitHub & Models      | Swagger specs, change logs, pure-API models, repo issues |

---

> Pro Tip:
> Always use the official docs to verify behavior, but keep community links handy for quirks and context that docs often miss.
