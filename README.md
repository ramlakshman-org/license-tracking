# License Renewal Monitoring — clickable prototype

A clickable prototype of the License Renewal Program workflow: **licenses never renew on their own.** A customer has to request renewal, and only those requests reach the Admin Panel. Any license with no request ends automatically on its end date.

It is one self-contained file, `index.html`. It needs no build, no server code and no internet connection once loaded.

## What you can try

- **Customer Portal.** Open it as Brightline Logistics, Harbor Health Clinics or Kestrel Design Studio.
  - Each customer sees only their own licenses: how many days each one has left, and its status.
  - **Request renewal** locks the license as *Sent to Admin*.
- **Admin Panel.** Open it as the Admin team.
  - See every renewal request, the most urgent first, each marked *Pending Renewal*.
  - **Renew License** or **Decline** each one (declining needs a reason).
  - A bell counts unread requests, and unread rows are tagged *New*.
- **Demo controls.** The dark strip at the top changes the date for the demo:
  - **+1 Day** and **+7 Days** move the simulated date forward.
  - **Simulate End Date Passed** shows licenses with no request ending automatically.
  - **Reset Demo Data** starts over.
- **Guided walkthrough.** It follows Figure 1 of the workflow PDF, steps 1 to 4b. Each step has a **Show me** button.
- **Both sides at once.** Open the page in two browser tabs, one as a customer and one as Admin. They stay in sync, and Admin sees new requests arrive live.

All data is fictional sample data kept in the viewer's own browser (`localStorage`). Nothing is sent anywhere, and no account or password is involved.

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import this repository.
2. Set **Framework Preset** to **Other**. Leave **Build Command** and **Output Directory** empty, and leave **Root Directory** as `./`.
3. Choose **Deploy**.

Every push to `main` redeploys the site. The page has a `noindex` tag, so search engines will not list it; only people with the link will find it.

## Notes

- This is a prototype. It is not connected to Microsoft 365, Microsoft Graph or any billing system.
- Microsoft 365 is a trademark of Microsoft Corporation. This project is not affiliated with or endorsed by Microsoft.
