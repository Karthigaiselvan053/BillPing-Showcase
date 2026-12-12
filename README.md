# BillPing V1.1

**Track. Remind. Get paid.**

BillPing is an installable invoicing and payment-tracking app for freelancers, tutors, and small businesses in India.

**[Open the live demo](https://billping-demo.vercel.app)**

The portfolio and pricing pages are public. The workspace is an **invite-only, noncommercial portfolio demonstration** for a small group of reviewers. Access is time-limited and all demo records are synthetic. This showcase contains documentation and screenshots. The application source is maintained in a private repository.

![BillPing portfolio page showing an illustrative invoicing dashboard](assets/desktop-portfolio.png)

## The problem

Small businesses often manage invoices, payment follow-ups, and partial payments across spreadsheets and chat threads. It can be difficult to see how much was invoiced, what has been collected, and what is still due. BillPing ties each payment to its invoice and gives the business one place to see outstanding balances and prepare follow-ups.

## Features

| Workflow | What BillPing does |
| --- | --- |
| Customer records | Search customers and see their invoice history and outstanding balances. |
| Invoicing | Create numbered invoices with line items, discounts and optional taxes. Download an invoice PDF. |
| Payment tracking | Record full or partial payments and update the remaining balance and invoice status. |
| Reminders | Prepare editable due and overdue messages for manual sharing on WhatsApp. |
| Dashboard and reports | Review invoiced, collected, outstanding and overdue amounts. Filter reports and export PDF or CSV. |
| India-first PWA | Use INR, Indian number grouping and local date formats. Install on supported devices and use light, dark or system theme. |

## Technology and architecture

| Layer | Stack |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, Lucide and Recharts |
| API and persistence | Node.js, Express, Mongoose and MongoDB |
| Documents and installation | jsPDF, CSV exports, web app manifest and service worker |
| Hosting | Vercel Hobby, Render Free and MongoDB Atlas Free |

```mermaid
flowchart TD
    Browser["Browser or installed PWA"]
    subgraph Vercel["Vercel Hobby"]
        Frontend["React and Vite frontend"]
        Gateway["Same-origin HTTPS API proxy"]
    end
    API["Render Free · Node.js and Express"]
    Database[("MongoDB Atlas Free")]

    Browser -->|HTTPS pages and assets| Frontend
    Browser -->|Same-origin API requests| Gateway
    Gateway -->|HTTPS| API
    API -->|Certificate-verified TLS| Database
```

Express checks access and scopes records to the signed-in business. The service worker caches the public shell and keeps private API responses out of its caches.

## Screenshots

**Desktop dashboard** · Synthetic totals, outstanding balances and revenue trends.

![BillPing desktop dashboard in light mode with synthetic invoice and payment totals](assets/desktop-dashboard.png)

| Mobile dashboard | Mobile administrator |
| --- | --- |
| <img src="assets/mobile-dashboard.png" width="280" alt="BillPing mobile dashboard in dark mode with synthetic amounts"> | <img src="assets/mobile-admin-invitations.png" width="280" alt="Mobile administration dashboard with an empty invitation form"> |

## Administrator system

The separate, mobile-friendly administration dashboard lets the owner create and revoke single-use invitations, set access expiry, revoke reviewer access, and review audit history. Administrator sign-in uses a passphrase and time-based two-factor authentication. Sensitive actions require recent reauthentication, and one-time recovery codes support offline account recovery.

## Release verification

**100 automated tests passed** during the V1.1 release verification.

| Suite | Passed |
| --- | ---: |
| Backend | 91 |
| Frontend | 9 |
| **Total** | **100** |

The production build and local Chromium PWA and administrator workflow checks also passed. The owner completed live checks on desktop and Android, including installation, invitation acceptance, administrator sign-in and revocation, and a synthetic invoice paid in two installments.

## Illustrated project review

[Download the illustrated project review (PDF)](docs/BillPing-V1.1-Illustrated-Project-Review.pdf)

## Deployment and current limitations

- **₹0 additional deployment cost.** The release uses existing free plans for Vercel, Render and MongoDB Atlas. Free-tier quotas apply, and the API can cold-start after inactivity.
- **Synthetic and manual workflows.** Reviewer access requires an invitation. Payments are manually recorded, and WhatsApp reminders are prepared for manual sending. Pricing is illustrative.
- **Connectivity.** The public PWA shell can open offline. Workspace records and changes require an internet connection.
- **Deferred security verification.** Existing-session invalidation after reviewer revocation passed in local tests. Live verification of that case and the remaining authenticated hosted security checks is deferred.

## Developer

Built and maintained by **Karthigaiselvan**. [GitHub profile](https://github.com/Karthigaiselvan053)
