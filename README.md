# License Renewal Monitoring — clickable prototype

A clickable prototype of the License Renewal Program workflow: **licenses never renew on their own.** A customer has to request renewal, and only those requests reach the Admin Panel. Any license with no request ends automatically on its end date.

It is one self-contained file, `index.html`, copied to `admin/index.html` so the two sign-in pages have their own addresses. It needs no build, no server code and no internet connection once loaded.

## Two sign-in pages

- **Customer Portal:** [`/`](index.html). Customers see which licenses end and when, choose a term (1, 3, 6 or 12 months) and the licenses to keep, and send a renewal request.
- **Admin Panel:** [`/admin/`](admin/index.html). CloudSwift staff import sheets, renew or decline requests, and manage customers and the team.

Each page signs in only its own kind of account. Old `/v2/` and `/v2/admin/` links redirect here.

## Demo sign-ins

The sign-in pages do not list these.

| Who | Sign in at | Email | Password |
|---|---|---|---|
| Admin, Alex Morgan | `/admin/` | `alex.morgan@renewals.example` | `Alex#2026` |
| Admin, Priya Nair | `/admin/` | `priya.nair@renewals.example` | `Priya#2026` |
| Customer, Brightline Logistics | `/` | `dana.ortiz@brightline.example` | `Brightline#2026` |
| Customer, Harbor Health Clinics | `/` | `sam.patel@harborhealth.example` | `Harbor#2026` |
| Customer, Kestrel Design Studio | `/` | `mia.novak@kestrel.example` | `Kestrel#2026` |

Sign-ins live in the viewer's own browser, with passwords stored only as salted hashes. This shows how sign-in will work but is **not real security**; the live system will check passwords on a server.

## What it does

- **Import an Excel (.xlsx) or CSV sheet** with the columns Date, Domain and Quantity. The header can be on any of the first rows, bare account names are accepted, and dates that look like typos are flagged before anything is saved.
- **Importing again updates instead of adding twice:** later end dates and changed license counts are applied, and an older sheet never moves an end date back.
- **Email is switched off for now.** Admin and customer use only the portal. Customers see their end dates when they sign in, and anything without a request ends on its end date. Reminder emails and offers come back when a real email service (and later WhatsApp) is connected.
- **Requests** sorted by how soon the licenses end. Renew or decline each one; declining needs a reason, which the customer sees. The history records which admin acted.
- **Customers** pages with each customer's licenses, renewal term and history. The list shows who has a portal sign-in and who doesn't.
- **Customer sign-ins made by admins:** on each customer's page, **Customer Portal sign-in** creates a sign-in with a first password. The person must choose their own password the first time they sign in.
- **Steps** button at the top of both pages: a short numbered guide to that side's workflow. The next step is highlighted, finished steps are ticked, and each step opens the right screen.
- **Named admins:** the **Team** tab adds admins, resets passwords and switches sign-ins off.

## Demo controls

The dark strip at the top changes the simulated date. On a phone, it folds behind **Demo tools**.

- **+1 Day** and **+7 Days** move the date forward, so licenses with no request end.
- **Simulate End Date Passed** jumps past the next end date.
- **Reset Demo Data** starts over, after asking you to confirm.
- **Walkthrough** shows the whole workflow in six steps, signing in and moving between the two pages for you.

To watch both sides at once, open the customer page in one tab and the admin page in another, and sign in on each. They stay in sync.

All data is fictional sample data kept in the viewer's own browser (`localStorage`). Nothing is sent anywhere. Because of that, a customer and an admin on **different computers** do not see each other's changes; that needs the server planned for Phase 2.

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import this repository.
2. Set **Framework Preset** to **Other**. Leave **Build Command** and **Output Directory** empty, and leave **Root Directory** as `./`.
3. Choose **Deploy**.

Every push to `main` redeploys the site. `vercel.json` only redirects the old `/v2/` addresses. The page has a `noindex` tag, so search engines will not list it; only people with the link will find it.

## Notes

- This is a prototype. It is not connected to Microsoft 365, Microsoft Graph or any billing system.
- Microsoft 365 is a trademark of Microsoft Corporation. This project is not affiliated with or endorsed by Microsoft.
