# Kajabi GA4 Ecommerce Tracker: GTM template

A Google Tag Manager tag template for Kajabi offer checkouts. It pushes the GA4 ecommerce events to the dataLayer:

`view_item_list`, `select_item`, `view_item`, `begin_checkout`, `apply_coupon`, `add_payment_info` and `purchase`

It reads Kajabi's own checkout responses, so prices, coupons, order bumps and the order ID come from Kajabi, not from page text. `purchase` uses Kajabi's checkout ID as `transaction_id`, survives Kajabi's instant redirect after payment, and is sent once per order. It can also add customer data for Google Ads Enhanced Conversions and Meta Advanced Matching.

## Before you install

- GTM must load on checkout pages. Kajabi's Page Scripts don't run there, so add your GTM snippet under **Settings > Payment settings > Checkout > Checkout Tracking Code** as well as in your site's Page Scripts.
- Disconnect Kajabi's native GA4 integration, or purchases count twice.

## Install

1. In GTM, go to **Templates**, **Tag Templates**, **Search Gallery**, and add **Kajabi GA4 Ecommerce Tracker**. Before the gallery listing is live: **New**, menu, **Import**, choose `template.tpl`, **Save**.
2. Create a tag from it and fire it on **Initialization - All Pages**.
3. Add a Custom Event trigger for the events above and a GA4 Event tag with **Send Ecommerce data** on.
4. Remove any older Kajabi ecommerce script in the same container, or events will double count.

Full walkthrough: [iyrexmedia.com/kajabi-conversion-tracking](https://iyrexmedia.com/kajabi-conversion-tracking/)

## Fields

| Field | Default | What it does |
| --- | --- | --- |
| Customer data on purchase | Off | Off, Plain (for Enhanced Conversions and Advanced Matching) or Hashed (SHA-256). Plain or Hashed adds `user_data` and `meta_user_data` to `purchase` |
| Offer link events | On | `view_item_list` and `select_item` on pages that link to offers |
| Health events | On | Pushes `kajabi_ecom_error` when Kajabi's checkout looks different than expected |
| Item details | Site title, `Kajabi Offer`, 12 | `item_brand`, `item_category` and the most offers listed |
| Server-side backup | Off | Worker URL and GA4 Measurement ID, only for the optional Cloudflare Worker in the tracker repo |
| Pending order time, debug | 120 minutes, off | Advanced |
| Tracker file | Pinned release on jsDelivr | Advanced. Change only the commit or tag after `@` |

## Permissions

- **Accesses global variables:** reads and writes `window.KJB_ECOM_CONFIG`, the tracker's settings.
- **Injects scripts:** only `https://cdn.jsdelivr.net/gh/Iyke76/kajabi-gtm-ecommerce-tracker@*`, the tracker's own releases.
- **Logs to console:** only in debug and preview.

GTM's template sandbox can't watch Kajabi's checkout requests, so the template sets the config and loads the tracker file. The tracker's code, tests and changelog are in [Iyke76/kajabi-gtm-ecommerce-tracker](https://github.com/Iyke76/kajabi-gtm-ecommerce-tracker) (MIT). The template is tested there too, against a stand-in for GTM's test API and the real tracker.

## Limits

- Kajabi's checkout API is internal and undocumented, so a Kajabi change can break tracking. The health event is there so you hear about it.
- One-click upsell pages aren't tracked: Kajabi doesn't run Checkout Tracking Code there.
- `value` is the amount due now. Payment-plan installments, subscription renewals and refunds aren't sent from the browser. Free offers send `value` 0 and `payment_type` `free`.
- `transaction_id` is Kajabi's checkout ID, not the order number shown in Kajabi's admin.
- Kajabi Cart (several offers in one order) isn't verified yet.
- Templates can't add an integrity hash to the script. The file is pinned to a release commit, so list that URL in your checkout script inventory if you keep one.
- A Content-Security-Policy that doesn't allow `cdn.jsdelivr.net` would block the tracker. Kajabi checkout pages don't send one by default.

## License

The template is licensed under Apache 2.0 (see `LICENSE`). The tracker it loads is MIT.

## Author

Iyke Abel, Iyrex Media. [LinkedIn](https://www.linkedin.com/in/iykeabel/) · [iyrexmedia.com](https://iyrexmedia.com/)
