# DeliveryKit for Claude

DeliveryKit lets you sell digital downloads and memberships with Stripe Checkout and automatic file delivery. This plugin connects Claude to your DeliveryKit workspace and adds guided workflows, so you can set up a store, launch a product, publish to a subscriber library, collect leads, and review sales by describing what you want.

## Connect DeliveryKit

Sign in to DeliveryKit when Claude asks you to connect. If you're new to DeliveryKit, ask Claude to help you set up a workspace and connect Stripe. Choose a Stripe sandbox to try selling without taking real payments.

## Skills

- `set-up-store`: create a workspace and connect Stripe.
- `launch-product`: product, price, file, delivery rules and checkout link.
- `review-sales`: sales, orders, customers and subscription status.
- `run-membership-library`: subscription products, library posts and subscriber imports.
- `collect-leads`: free downloads exchanged for a confirmed email address.

## What it connects to

The plugin uses the DeliveryKit MCP server. You authorize it by signing in to DeliveryKit with OAuth, and you can revoke access at any time under Settings, AI connections.

Claude can manage products, prices, files, delivery settings, library posts, and branding in the workspace you authorize. It can also review customers, orders, and sales. Customer names and emails are read only to answer your questions. When you ask Claude to add a file, it sends that file to the temporary upload destination provided by DeliveryKit. That transfer does not use your DeliveryKit sign-in credentials.

## What it will not do

Claude asks before changes that affect your store or email your subscribers. It cannot refund orders, cancel buyer subscriptions, or take buyer payments in chat; buyers pay on Stripe-hosted checkout.

Support: support@deliverykit.app. [Privacy policy](https://deliverykit.app/privacy).
