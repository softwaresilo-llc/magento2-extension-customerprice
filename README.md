# Magento 2 Extension Customer-Specific Prices

> Commercial Magento 2 Open Source & Adobe Commerce extension by **[SoftwareSilo](https://softwaresilo.io/en/magento-extensions)** (formerly **MageB2B**).
> **[Product Page & Live Demo](https://softwaresilo.io/en/magento2-extension-customerspecific-prices)** · **[Documentation](https://kb.softwaresilo.io/customerprice)** · **[B2B Commerce Suite](https://softwaresilo.io/en/b2b-commerce-suite)**

This Magento 2 Extension lets merchants assign individual negotiated product prices to specific B2B customers without changing catalog prices for other buyers. Prices can be fixed amounts, discounts, or surcharges with quantity tiers, start/end dates, and website scope.

Built on the included SoftwareSilo Pricesystem Core, Customer-Specific Prices integrates cleanly with Magento catalog pricing, cart price rule conditions, and the customer account My Prices overview.

## What it is used for

- Define individual fixed or percentage product prices per customer account
- Configure quantity thresholds (tier pricing) tailored to specific B2B buyers
- Set start and end dates for temporary project or contract pricing
- Scope customer prices globally or to individual Magento websites
- Manage customer prices centrally or directly inside the customer profile in Magento Admin
- Expose assigned prices in the customer account My Prices section with CSV download
- Combine with CSV Import/Export, REST/SOAP API, GraphQL API, and Hyvä Theme compatibility add-ons

## Typical Magento 2 use cases

- Contracted net unit prices agreed with key B2B accounts
- Project-specific temporary prices with automatic expiration dates
- Volume tier discounts tailored to individual industrial or wholesale buyers
- ERP-synchronized per-customer price lists via REST API or CSV import
- Self-service net price exports for B2B buyers in their account area

## Feature overview

Customer-Specific Prices attaches price agreements directly to signed-in Magento customers. When multiple quantity thresholds exist, the closest eligible tier applies automatically. Guests continue to see standard catalog prices.

Because Pricesystem Core is included, merchants can start with Customer-Specific Prices and later add Price Lists, Category-Specific Prices, or Product-Customer Matrix on the same priority engine.

## Screenshots

### Customer price edit form

![Customer price edit form](screenshots/admin-customer-price-form.png)

Assign product, customer, quantity threshold, price type, validity dates, and website scope.

### Customer price management row

![Customer price management row](screenshots/admin-fixed-customer-price-row.png)

Review and maintain fixed or percentage customer-specific price records in Magento Admin.

### Hyvä storefront quantity-tier pricing

![Hyvä storefront quantity-tier pricing](screenshots/hyva-customer-price-quantity-five.png)

Optional Hyvä add-on renders customer-specific tier prices cleanly in Hyvä storefronts.

## Compatibility, Pricing & Add-ons

| Attribute | Details |
| --- | --- |
| **Vendor** | SoftwareSilo LLC (formerly MageB2B) |
| **Platform Compatibility** | Magento 2 Open Source & Adobe Commerce |
| **Composer Package(s)** | `mageb2b/pricesystem`, `mageb2b/pricesystem-customerprice` (private Composer repository) |
| **Base License** | **$349 USD** one-time fee per Magento domain (includes 3 months of support & updates; optional 6- and 12-month support extensions) |
| **Optional Installation Service** | $49 USD |
| **Hyvä Theme Compatibility** | Supported via optional **Hyvä Theme Compatibility** add-on ($399 USD) |
| **API & Headless Integration** | SOAP / REST API Interface ($149 USD) · GraphQL API ($149 USD) |

### Available Add-ons

| Add-on | Code | Price |
| --- | --- | ---: |
| CSV Import / Export | `importexport` | $149 USD |
| SOAP / REST API Interface | `api` | $149 USD |
| GraphQL API | `graph-ql` | $149 USD |
| Hyvä Theme Compatibility | `hyva` | $399 USD |
| Sample Data (optional development fixtures) | `sample-data` | Included ($0) |

> Prices reflect the current SoftwareSilo catalog and are subject to change. Check live pricing, bundles, and agency/reseller discounts on the [product page](https://softwaresilo.io/en/magento2-extension-customerspecific-prices).

## Part of the SoftwareSilo Magento 2 B2B Suite

SoftwareSilo (formerly MageB2B) develops a modular ecosystem of 25+ commercial Magento 2 Open Source and Adobe Commerce extensions designed to work standalone or together as a complete B2B storefront:

- **Accounts & Sales Operations**: [Sublogin / Company Accounts](https://softwaresilo.io/en/magento2-extension-subaccounts) · [Sales Staff](https://softwaresilo.io/en/magento2-extension-salesstaff) · [Customer ID](https://softwaresilo.io/en/magento2-extension-customerid) · [Customer Documents](https://softwaresilo.io/en/magento2-extension-customerdocuments) · [Customer 2FA](https://softwaresilo.io/en/magento2-extension-customer-two-factor-authentication)
- **Quoting, Procurement & Ordering**: [B2B Quote](https://softwaresilo.io/en/magento2-extension-b2b-quote) · [OCI & cXML PunchOut](https://softwaresilo.io/en/magento2-extension-punchout) · [Quick Order](https://softwaresilo.io/en/magento2-extension-quick-order) · [Ordered Products](https://softwaresilo.io/en/magento2-extension-ordered-products) · [One Step Checkout](https://softwaresilo.io/en/magento2-extension-one-step-checkout)
- **B2B Pricing & Catalog Control**: [Price System (Full Suite)](https://softwaresilo.io/en/magento2-extension-pricesystem) · [Customer-Specific Prices](https://softwaresilo.io/en/magento2-extension-customerspecific-prices) · [Category-Specific Prices](https://softwaresilo.io/en/magento2-extension-categoryspecific-prices) · [Price Lists](https://softwaresilo.io/en/magento2-extension-pricelists) · [Product-Customer Matrix](https://softwaresilo.io/en/magento2-extension-productcustomermatrix-prices) · [Custom Catalog](https://softwaresilo.io/en/magento2-extension-custom-catalog) · [Product Fees](https://softwaresilo.io/en/magento2-extension-product-fees)
- **Checkout, Shipping & Order Management**: [Payment Profiles](https://softwaresilo.io/en/magento2-extension-paymentprofiles) · [Shipping Conditions](https://softwaresilo.io/en/magento2-extension-shipping-conditions) · [Flex Shipping](https://softwaresilo.io/en/magento2-extension-flex-shipping) · [Order Split](https://softwaresilo.io/en/magento2-extension-order-split) · [Flexible Order Cancellation](https://softwaresilo.io/en/magento2-extension-flexible-order-cancellation) · [Workflow Automation](https://softwaresilo.io/en/magento2-extension-workflow-automation)
- **EU / DACH Compliance & Accounting**: [E-Invoice (XRechnung / ZUGFeRD)](https://softwaresilo.io/en/magento2-extension-e-invoice) · [DATEV Export Pro](https://softwaresilo.io/en/magento2-extension-datev-export) · [Digital Product Passport (DPP)](https://softwaresilo.io/en/magento2-extension-digital-product-passport)

Explore the complete catalog at [softwaresilo.io/en/b2b-commerce-suite](https://softwaresilo.io/en/b2b-commerce-suite).

## Installation

This is a commercial Magento 2 / Adobe Commerce extension. **The source code is not published in this repository** — this repository serves as an official information and documentation overview page.

Licensed customers install and update the module (`mageb2b/pricesystem`, `mageb2b/pricesystem-customerprice`) via Composer from SoftwareSilo's private package repository using the credentials provided in their SoftwareSilo account. Full setup instructions are available in the [documentation](https://kb.softwaresilo.io/customerprice).

## Documentation & Resources

- **Product page & demo**: https://softwaresilo.io/en/magento2-extension-customerspecific-prices
- **Knowledge Base documentation**: https://kb.softwaresilo.io/customerprice
- **All Magento 2 extensions**: https://softwaresilo.io/en/magento-extensions
- **B2B Commerce Suite overview**: https://softwaresilo.io/en/b2b-commerce-suite
- **Agency & Reseller Program (25% partner discount)**: https://softwaresilo.io/en/reseller
- **Support & sales contact**: https://softwaresilo.io/en/contact
- **Machine-readable catalog (`llms.txt`)**: https://softwaresilo.io/llms.txt
- **AI / Agent Commerce MCP server**: https://softwaresilo.io/mcp

## License

Commercial license by SoftwareSilo LLC. This repository is an information page only and does not contain source code or grant usage rights for the extension.
