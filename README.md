# NYANSATEK Pharmacy

Dispensing, stock by batch and expiry (first-expiry-first-out), expiry and low-stock alerts, write-offs, prescriptions, sales history, customers and suppliers.
Served at https://webstar-7.github.io/pharmacy/ and sold through https://nyansatek.systems/product-pharmacy.html (GH₵500/month, GH₵5,000/year).

- **Live edition** (default): owners sign in with their email, staff with a username the owner creates in Settings › Users.
  Roles: Superintendent and Dispenser. Data lives in the shared business-apps backend in the nyansatek-misc Supabase project
  (`public.biz_*`), and a copy is kept on the device so the app works offline.
- **Demo** (`#demo`): the sample pharmacy, stored only in the browser. The Template Apps tile in Resources opens this.

`cloud.js` is the sign-in, sync and offline layer shared by all the business apps (the copy in the accounts repo is the original).
