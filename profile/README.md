<p align="center">
  <a href="https://www.beocca.com/en"><img src="https://raw.githubusercontent.com/Beoccabags/.github/main/profile/assets/beocca-hoofdlogo-zwart-goud-op-beige.png" alt="Beocca · Made to last." width="420"></a>
</p>

<h1 align="center">Beocca on GitHub</h1>
<p align="center"><strong>Handmade leather bags from a Dutch family business</strong><br>Open-source tools for selling through Shopify and European marketplaces</p>

<p align="center">
  <a href="#our-story">Our story</a> ·
  <a href="#shopify-integrations">Shopify integrations</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#contributing">Contributing</a> ·
  <a href="#shop-and-support">Shop and support</a>
</p>

## Our story

We’re [Lisa and Sven Dijk](https://www.beocca.com/en/pages/about-beocca), sister and brother from Doetinchem in the east of the Netherlands. We started Beocca to build a leather goods brand together. Lisa looks after design, marketing, sales and supplier relationships. Sven takes care of finance, technology and the day-to-day operations behind the shop.

We make bags and accessories by hand using [vegetable-tanned leather](https://www.beocca.com/en/pages/quality-and-sustainability). A compact shoulder bag and a laptop backpack have very different jobs. For both, we start with what you carry, where you need to reach it and how the bag will feel after a day on the move.

### Why a bag brand writes software

Imagine we have one cognac bag left. A customer buys it on a marketplace while someone else is looking at it in our webshop. We need the right colour to appear on the order, the available quantity to change across channels and the tracking number to reach the right customer.

We built the tools below around those three jobs. We share them so other merchants can inspect the code, try it with their own catalogues and adapt it to their fulfilment process.

## Shopify integrations

All three connectors are written in JavaScript for Node.js and available under the MIT licence. Each runs independently and needs its own seller account, Shopify access and configuration. Most setup instructions are in Dutch.

| Marketplace | Orders into Shopify | Stock and shipping | Project links |
| --- | --- | --- | --- |
| [bol](https://github.com/Beoccabags/bol-shopify-sync) | Imports open retailer-fulfilled orders. Matches the EAN to a Shopify barcode and accounts for price differences. | Compares offers with Shopify stock, skips stock held by bol and reports shipments by order line. | [Guide](https://github.com/Beoccabags/bol-shopify-sync#readme) · [MIT](https://github.com/Beoccabags/bol-shopify-sync/blob/main/LICENSE) |
| [Amazon](https://github.com/Beoccabags/amazon-shopify-sync) | Imports eligible seller-fulfilled orders from European marketplaces through the Selling Partner API. Excludes FBA orders. | Checks shared European inventory by SKU, validates changes and sends tracking for linked orders. | [Guide](https://github.com/Beoccabags/amazon-shopify-sync#readme) · [MIT](https://github.com/Beoccabags/amazon-shopify-sync/blob/main/LICENSE) |
| [Kaufland](https://github.com/Beoccabags/kaufland-shopify-sync) | Imports seller-fulfilled order lines awaiting dispatch. Preserves the order currency and accounts for shipping separately. | Updates the quantity on eligible existing offers per storefront and sends shipment details back to Kaufland. | [Guide](https://github.com/Beoccabags/kaufland-shopify-sync#readme) · [MIT](https://github.com/Beoccabags/kaufland-shopify-sync/blob/main/LICENSE) |

### Follow a bag through an order

1. **Identify the variant.** A model name can describe several colours. A barcode identifies the exact variant. Amazon also uses seller SKUs and ASINs, so check the mapping for every market you enable.
2. **Bring the order into Shopify.** The connector checks whether the marketplace order has already been processed. A paid order in Shopify records a sale already made on the marketplace. The customer should only pay once.
3. **Compare the quantities.** A stock buffer lets you hold units back. A maximum limits how many you advertise. Each connector applies its own eligibility rules before updating an offer.
4. **Report the parcel.** Match the carrier, tracking number and shipped quantities to the right lines. When two parcels leave on different days, the second item stays open until it ships.

<details>
<summary><strong>Worked example · Two colours and a split shipment</strong></summary>

A fictional order contains a black bag and a cognac bag. Shopify holds four black bags and two cognac bags before the sale. A buffer of one applies to both. Assume no other sales, returns, locations or limits affect the result.

| Variant | Before sale | After Shopify records the sale | Quantity to offer after buffer |
| --- | ---: | ---: | ---: |
| Black | 4 | 3 | 2 |
| Cognac | 2 | 1 | 0 |

The black bag ships first. Its tracking number belongs to the black order line only. When the cognac bag leaves, the second parcel gets its own tracking number. A useful test is to repeat the comparison after each step and check that no second order or shipment appears.

</details>

### Product photos and descriptions

The bol repository also contains our catalogue scripts. Start with one product and verify the colour mapping before publishing a batch. Some scripts contain Beocca-specific assumptions about channels, language and file layout.

| Guide | What it covers |
| --- | --- |
| [Shopify photos to bol](https://github.com/Beoccabags/bol-shopify-sync/blob/main/src/image-sync/README.md) | Match photos to a specific variant and prepare an image-only update. |
| [Shopify photos to Amazon](https://github.com/Beoccabags/bol-shopify-sync/blob/main/src/amazon-image-sync/README.md) | Use the variant image mapping to update listings by SKU and marketplace. |
| [Shopify photos to Kaufland](https://github.com/Beoccabags/bol-shopify-sync/blob/main/src/kaufland-image-sync/README.md) | Prepare and check product images across Kaufland storefronts. |
| [Product content for bol](https://github.com/Beoccabags/bol-shopify-sync/blob/main/src/content-sync/README.md) | Inspect how we prepare Dutch and French titles, descriptions and attributes. |

## Getting started

Choose one marketplace and begin with a small test catalogue. Read its setup guide before connecting accounts. Check which system already manages orders, inventory and shipping so two services never send the same update.

### Amazon and Kaufland

Both projects use Node.js 22.12 or newer and have no external npm dependencies. From a fresh checkout of **one** connector, run the tests and create a local configuration.

```sh
npm test
umask 077
cp -n .env.example .env
```

Add your own credentials and market selection locally. Leave `LIVE=false` and choose a separate persistent state directory for each installation. Then run the preview.

```sh
npm run dry-run
```

The preview reads the configured APIs and writes local review files. Check the proposed matches, totals and quantities before allowing writes. If a stock change needs review, inspect the affected listings and the reason in the project guide.

### bol

Start with the [bol setup guide](https://github.com/Beoccabags/bol-shopify-sync#readme). The stock and tracking tasks have separate preview settings, `BOL_STOCK_DRY_RUN=true` and `TRACKING_DRY_RUN=true`. These settings cover their respective tasks only. **Order import can still create actual Shopify orders.** Check the selected task before running it.

### Before enabling a schedule

- Check one active variant, a missing barcode and a duplicate barcode. Keep ambiguous matches out of a live batch.
- Verify currency, discounts, shipping costs and the final total against a test order.
- Compare the proposed inventory with an independent count. Include a sold-out item and a marketplace-fulfilled item.
- Check a partial shipment and confirm which service is responsible for sending tracking.
- Keep one scheduler per installation. Preserve its state across updates so the next run can recognise previous work.

## Contributing

Read our [contribution guide](https://github.com/Beoccabags/.github/blob/main/contributing.md). For a larger change, open a discussion in the relevant issue tracker first. Small documentation fixes are welcome as pull requests.

[bol issues](https://github.com/Beoccabags/bol-shopify-sync/issues) · [Amazon issues](https://github.com/Beoccabags/amazon-shopify-sync/issues) · [Kaufland issues](https://github.com/Beoccabags/kaufland-shopify-sync/issues)

A good report names the marketplace, country, task, Node.js version and commit. Include what you expected, what happened and a minimal example using invented order numbers, barcodes and addresses. For a pull request, add a regression test where practical and tell us how you checked the change.

**Private reports.** Please keep customer records, real tracking links, access tokens and unedited logs out of GitHub. To report a security concern, [contact us privately](https://www.beocca.com/en/pages/contact-us) with the project name and a short summary. We can arrange how to share sensitive details.

**Licensing.** Each connector includes its own MIT licence. Keep the copyright and permission notice with copies of the software. The shop’s product photography and brand assets are separate from the connector code.

## Shop and support

| Looking for… | Start here |
| --- | --- |
| A bag for everyday use | [All bags](https://www.beocca.com/en/collections/all-bags) · [Shoulder bags](https://www.beocca.com/en/collections/shoulder-bags) · [Backpacks](https://www.beocca.com/en/collections/backpacks) |
| Something for work or travel | [Laptop bags](https://www.beocca.com/en/collections/laptop-bags) · [Weekend bags](https://www.beocca.com/en/collections/weekend-bags) · [Toiletry bags](https://www.beocca.com/en/collections/toiletry-bags) |
| A smaller leather piece | [Accessories](https://www.beocca.com/en/collections/accessories) · [Wallets and card holders](https://www.beocca.com/en/collections/wallets-card-holders) · [Belts](https://www.beocca.com/en/collections/belts) |
| Help choosing or caring for leather | [Materials and craftsmanship](https://www.beocca.com/en/pages/quality-and-sustainability) · [Leather care guide](https://www.beocca.com/en/pages/leather-care-guide) |
| Help with a purchase | [Shipping](https://www.beocca.com/en/pages/shipping) · [Returns](https://www.beocca.com/en/pages/returns) · [Warranty](https://www.beocca.com/en/pages/warranty) · [FAQ](https://www.beocca.com/en/pages/frequently-asked-questions) |
| Working together | [Stock Beocca in your shop](https://www.beocca.com/en/pages/sell-beocca) · [Collaborations](https://www.beocca.com/en/pages/collaborations) |

For a product question, personal advice or help with an order, use our [contact form](https://www.beocca.com/en/pages/contact-us) or email [info@beocca.com](mailto:info@beocca.com). You can write to us in Dutch or English.

<p align="center">
  <a href="https://www.beocca.com/">Nederlands</a> ·
  <a href="https://www.beocca.com/en">English</a> ·
  <a href="https://www.instagram.com/beocca.bags/">Instagram</a> ·
  <a href="https://www.linkedin.com/company/beocca-bags/">LinkedIn</a>
</p>
<p align="center"><sub>Beocca · Doetinchem, the Netherlands · Bags for the Bold</sub></p>
