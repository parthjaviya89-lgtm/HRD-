# HRD Real E-commerce Starter

This is a real full-stack starter, not the earlier browser-only demo.

## Included
- Customer storefront
- Server-side SQLite database
- Secure HTTP-only admin session cookie
- Admin login
- Product add/edit/delete
- Price, MRP, stock, category and image URL management
- Real order creation with stock decrement
- Admin order list + status changes
- Responsive mobile/desktop UI
- Razorpay package included for the next payment integration step

## Run
1. Install Node.js 18+.
2. Copy `.env.example` to `.env`.
3. Change `JWT_SECRET` and `ADMIN_PASSWORD`.
4. Run `npm install`.
5. Run `npm start`.
6. Open `http://localhost:3000`.
7. Admin: `http://localhost:3000/admin/`

## Important
Online payment is intentionally not enabled until the real Razorpay account keys are supplied. Do not put secrets into frontend JavaScript. For production, use HTTPS, a strong admin password, regular database backups, and proper hosting.

The demo product photos are placeholders and can be replaced from the Admin panel by changing each image URL.