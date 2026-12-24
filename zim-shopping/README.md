# Zim-Shopping — Client Orders Storefront

A responsive, editorial fashion storefront for selling **real clothes and shoes** in Zimbabwe. Built with a **client-orders-only** flow—no seller dashboards, no user account friction, and no card gateway requirements.

## Features
- **12-Item Curated Catalog**: Real-world footwear and apparel with sizes, material notes, and pricing in USD.
- **Live Filtering & Search**: Filter by category (All, Sneakers, Boots & Formal, Outerwear, Apparel, Dresses), search by keyword, and sort by price or featured.
- **Quick-View Modal**: Inspect product details, select sizes, and add directly to the order bag.
- **Slide-Over Order Bag**: Adjust quantities, remove items, and automatically calculate delivery fees (Harare Same-Day vs. Nationwide Courier).
- **Client-Only Checkout**: Supports **Cash on Delivery (COD)**, **EcoCash**, and **InnBucks**.
- **Instant Receipt & WhatsApp Integration**: Generates a unique `ZIM-2026-XXXX` reference ID, a printable receipt, and a pre-filled WhatsApp order confirmation message.

## Deploy to Vercel

### Option 1: Vercel Dashboard (Fastest)
1. Unzip this folder.
2. Push the files to a GitHub, GitLab, or Bitbucket repository (or drag-and-drop via Vercel CLI).
3. Go to [vercel.com/new](https://vercel.com/new), import the repository, and click **Deploy**.
   - Framework Preset: **Other**
   - Build Command: *(leave empty)*
   - Output Directory: **.** (root)

### Option 2: Vercel CLI
```bash
npm i -g vercel
cd zim-shopping-vercel
vercel --prod
```

## Customization
- Open `index.html` and search for `WHATSAPP_NUMBER` to update the business WhatsApp number that receives client orders.
- Update the `PRODUCTS` array inside `index.html` to add, remove, or edit clothes, shoes, prices, sizes, and image URLs.
