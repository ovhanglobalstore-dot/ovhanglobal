OVHAN GLOBAL CUSTOMER MARKETPLACE — PRODUCT PAGES & SUPABASE NOTIFICATIONS UPDATE

This update adds the Notifications switch in Settings and connects it to the existing Supabase notification tables.

DATABASE TABLES USED
- public.customer_notifications: id, user_id, title, message, notification_type, is_read, created_at.
- public.notification_preferences: user_id, enabled, updated_at.
- public.orders: id, user_id, status (used by the automatic order-status trigger).

BEHAVIOUR
- The Notifications switch saves the customer's preference in Supabase, so it follows their account across devices.
- A missing preference row defaults to enabled, matching the database function.
- Order-status changes and admin announcements arrive live while the customer is signed in and the marketplace is open.
- Browser pop-up permission is optional; in-marketplace toast alerts can still appear while the page is open.
- Turning notifications off prevents new order-status notifications and excludes the customer from new announcements.

DEPLOYMENT
1. Back up the currently deployed customer website.
2. Upload this package's index.html to the customer website, replacing the previous index.html only after keeping a backup.
3. Keep the existing Supabase project URL and publishable/anon key configuration unchanged.
4. Sign in, open Settings, and test the Notifications switch. Check notification_preferences in Supabase to confirm the enabled value changes.
5. Keep the marketplace open and signed in while testing an order status change or admin announcement.

LIMITATION
This is live in-page/browser notification delivery. It does not provide background push notifications after the browser is closed.

DATABASE
The compatible notification and advertisement SQL setups have already been run successfully. Do not run an older package's SQL that creates a separate user_notifications table; this update uses customer_notifications.

TEST STATUS
The code has been aligned to the confirmed table/column names. It still needs deployment and live browser testing.


PRODUCT PAGE NAVIGATION UPDATE
- Each product image and product name now opens a dedicated page inside the same Ovhan Global website.
- Product page URLs use the format #product/<product-id>, for example https://your-domain/#product/123. The real product ID is generated from the live Supabase catalogue.
- The dedicated page reuses the existing product pictures/gallery, description, UGX and USD price display, category, availability/size information, and Add to Cart behaviour.
- Browser Back/Forward and direct product links are supported. The product page includes a link back to the catalogue.
- Existing product data continues to load from the same Supabase products table. No database schema change is required for this navigation update.

DEPLOYMENT NOTE FOR PRODUCT PAGES
1. Back up the currently deployed index.html before replacing it.
2. Upload this package's index.html to the same customer website hosting location.
3. Keep the Supabase URL and publishable/anon key exactly as configured in the existing file.
4. After deployment, open the Products page and tap a product image or name. Confirm that the URL changes to #product/<product-id>, the product details appear, and Back returns to the previous page.
5. Also copy a product URL into a new browser tab to verify direct linking after the catalogue loads.

TEST STATUS
- Inline JavaScript syntax checks passed.
- The updated file has not yet been deployed to the live website, so live Supabase/browser behaviour still needs to be checked after upload.
