# License Renewal Monitoring — clickable prototype

A clickable prototype of the License Renewal Program workflow: **licenses never renew on their own.** A customer has to request renewal, and only those requests reach the Admin Panel. Any license with no request ends automatically on its end date.

It is one self-contained file, `index.html`. It needs no build, no server code and no internet connection once loaded.

## Preview v2 (`/v2/`)

A newer version is at [`/v2/`](v2/index.html), next to this one. It adds:

- **Import an Excel (.xlsx) or CSV sheet** with the columns Date, Domain and Quantity. The header can be on any of the first rows, bare account names are accepted, and dates that look like typos are flagged before anything is saved.
- **Importing again updates instead of adding twice:** later end dates and changed license counts are applied, and an older sheet never moves an end date back.
- **Catch-up reminders:** customers imported with less than 14 days left can get a reminder at once, if you tick the box.
- **Customers** pages with each customer's licenses, emails, reminder settings and history.

- **Separate sign-in pages:** customers sign in at [`/v2/`](v2/index.html), CloudSwift staff at [`/v2/admin/`](v2/admin/index.html). Each page signs in only its own kind of account.
- **Named admins:** each admin has their own email and password. The **Team** tab adds admins, resets passwords and switches sign-ins off, and processed requests show who renewed or declined them.
- **Customer sign-ins made by admins:** on each customer's page, **Customer Portal sign-in** creates a sign-in with a first password. The person must choose their own password the first time they sign in.

Its data is separate from this version's, and all of it is made-up sample data.

### Preview v2 demo sign-ins

The sign-in pages do not list these. Admins sign in at `/v2/admin/`, customers at `/v2/`.

| Who | Sign in at | Email | Password |
|---|---|---|---|
| Admin, Alex Morgan | `/v2/admin/` | `alex.morgan@renewals.example` | `Alex#2026` |
| Admin, Priya Nair | `/v2/admin/` | `priya.nair@renewals.example` | `Priya#2026` |
| Customer, Brightline Logistics | `/v2/` | `dana.ortiz@brightline.example` | `Brightline#2026` |
| Customer, Harbor Health Clinics | `/v2/` | `sam.patel@harborhealth.example` | `Harbor#2026` |
| Customer, Kestrel Design Studio | `/v2/` | `mia.novak@kestrel.example` | `Kestrel#2026` |

Sign-ins live in the viewer's own browser, with passwords stored only as salted hashes. This shows how sign-in will work but is **not real security**; the live system will check passwords on a server.

## Sign in

Each account sees only its own side. Choose **Use** next to an account on the sign-in screen to fill in the form.

| Opens | Email | Password |
|---|---|---|
| Admin Panel (Admin team) | `admin@renewals.example` | `Admin#2026` |
| Customer Portal (Brightline Logistics) | `dana.ortiz@brightline.example` | `Brightline#2026` |
| Customer Portal (Harbor Health Clinics) | `sam.patel@harborhealth.example` | `Harbor#2026` |
| Customer Portal (Kestrel Design Studio) | `mia.novak@kestrel.example` | `Kestrel#2026` |

These are demo accounts stored in the page itself. They show how sign-in will work, but they are **not real security**: anyone can read them in the page source. The live system will check passwords on a server.

## One license = one seat

Every seat is its own license, with its own id and holder. A 45-seat Business Standard subscription is 45 licenses.

- In the Customer Portal, **Request renewal** opens a checklist of the licenses in that row. Tick the ones to keep (for example **Only assigned**). Licenses left unticked end on their end date. On plans with 10 or more licenses, **Find a license** searches by name, email or license ID, and **Show** filters to ticked or unticked licenses.
- Until Admin acts, the customer can **Withdraw request**. The licenses go back to *Ends unless you act*, and Admin sees the request as *Withdrawn* in Processed requests.
- In the Admin Panel, each row is one request with its number of licenses, and shows how many of that subscription the customer left out. **Renew** (for example *Renew 72 licenses*) and **Decline** act on the whole request. **Find a request** searches by customer, plan or subscription ID.

## What else you can try

- **Customer Portal:** see which licenses end and when, and open **Show licenses** to see who holds each one.
- **Admin Panel:** requests sorted by urgency and marked *Pending Renewal*. A bell counts unread requests, and unread rows are tagged *New*. Declining needs a reason, which the customer sees.
- **Demo controls:** the dark strip at the top changes the simulated date. On a phone, they fold behind **Demo tools**.
  - **+1 Day** and **+7 Days** move the date forward.
  - **Simulate End Date Passed** shows licenses with no request ending automatically.
  - **Reset Demo Data** starts over, after asking you to confirm.
- **Guided walkthrough:** it follows Figure 1 of the workflow PDF, steps 1 to 4b, and signs in with the demo accounts for you.
- **Both sides at once:** open the page in two browser tabs, sign in as a customer in one and as Admin in the other. They stay in sync, and Admin sees new requests arrive live.

All data is fictional sample data kept in the viewer's own browser (`localStorage`). Nothing is sent anywhere. Because of that, a customer and an admin on **different computers** do not see each other's changes; that needs the server planned for Phase 2.

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import this repository.
2. Set **Framework Preset** to **Other**. Leave **Build Command** and **Output Directory** empty, and leave **Root Directory** as `./`.
3. Choose **Deploy**.

Every push to `main` redeploys the site. The page has a `noindex` tag, so search engines will not list it; only people with the link will find it.

## Notes

- This is a prototype. It is not connected to Microsoft 365, Microsoft Graph or any billing system.
- Microsoft 365 is a trademark of Microsoft Corporation. This project is not affiliated with or endorsed by Microsoft.
