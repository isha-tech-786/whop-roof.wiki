Step 1 — Install Node.js

If you don't already have Node.js:

Go to the official Node.js website.
Download the LTS version.
Install it using the default options.
Restart your computer.

Then open PowerShell and check:

node -v
npm -v

You should see version numbers.

Step 2 — Extract the ZIP

Extract:

summit-roofing-whop-template.zip

You should get a folder like:

summit-roofing-whop/
│
├── src/
├── public/
├── scripts/
├── server/
├── package.json
├── vite.config.ts
├── tsconfig.json
├── index.html
├── .env.example
└── README.md
Step 3 — Open the project

Open the extracted folder in VS Code.

Then open:

Terminal → New Terminal

Run:

npm install

Wait until it finishes.

Step 4 — Install Whop CLI

In the same terminal:

npm install -g @whop/cli

Check that it installed:

whop --version
Step 5 — Login to Whop

Run:

whop

Follow the login process.

Make sure you select the Whop business that should receive the roofing payments and leads.

Step 6 — Create your Whop Website

If you haven't created a Whop Website yet:

whop apps init --app_type website --name "Summit Roofing" --route summit-roofing

This creates the Whop Website project.

Important: If the CLI creates a new folder, put the template files from the ZIP into that project folder.

Step 7 — Create your environment file

Inside the project, make a copy of:

.env.example

Rename the copy:

.env.local

It will contain something like:

WHOP_API_KEY=your_key_here
WHOP_COMPANY_ID=your_business_id_here

VITE_INSPECTION_PLAN_ID=plan_xxxxx
VITE_DEPOSIT_PLAN_ID=plan_xxxxx
VITE_REPAIR_PLAN_ID=plan_xxxxx

VITE_WHOP_SANDBOX=true

WHOP_WEBHOOK_SECRET=your_webhook_secret

Never upload or share your real WHOP_API_KEY.

Step 8 — Get your Whop API key

Go to your Whop dashboard and create an API key with the permissions your project needs.

Copy the key into:

WHOP_API_KEY=...

Then find your Whop business/company ID:

WHOP_COMPANY_ID=biz_...
💰 Step 9 — Create the 3 roofing plans

The project contains a script that creates the plans.

Run:

npm run setup:plans

It creates:

Plan 1
Roof Inspection
$149
Plan 2
Project Deposit
$500
Plan 3
Flat-Rate Roof Repair
$350

The terminal will give you plan IDs such as:

plan_xxxxxxxxx

Copy them into .env.local:

VITE_INSPECTION_PLAN_ID=plan_xxxxxxxxx
VITE_DEPOSIT_PLAN_ID=plan_xxxxxxxxx
VITE_REPAIR_PLAN_ID=plan_xxxxxxxxx
🧪 Step 10 — Use Sandbox first

Keep:

VITE_WHOP_SANDBOX=true

Do not test your first payment using production.

Start the site:

whop apps dev

The CLI should give you a development URL.

Open it in your browser.

🏠 Step 11 — Test the website

Check these sections:

Home
 ↓
Services
 ↓
Service Area
 ↓
Reviews
 ↓
Request Estimate
 ↓
Whop Checkout

Make sure the three payment options appear:

$149 Inspection
$500 Project Deposit
$350 Flat-Rate Repair
📝 Step 12 — Test the Estimate form

Go to:

Request an Estimate

Enter test information.

Example:

Name: John Smith
Phone: 555-123-4567
Email: test@example.com
ZIP: 78701
Service: Roof Inspection
Message: I need a roof inspection.

Click:

Request my estimate →

The website sends the information to:

/api/leads

The server then sends the lead to Whop.

Check your Whop dashboard to verify that the Lead was created.

💳 Step 13 — Test Whop Checkout

Go to:

Pay

Choose:

$149 Inspection

You should see the Whop payment interface.

The project uses:

CheckoutElement
ExpressCheckoutElement
BrandingElement

There is no custom credit-card form.

Whop controls the payment experience.

Eligible payment methods such as Apple Pay, Google Pay and financing options can appear depending on the merchant/customer/payment eligibility.

💵 Step 14 — Test the $500 deposit

Select:

$500 Project Deposit

The intended production flow is:

Customer
   ↓
Roof estimate
   ↓
$500 deposit
   ↓
Setup intent
   ↓
Payment method saved
   ↓
Roofing work completed
   ↓
Final balance calculated
   ↓
Whop Invoice
   ↓
Automatic charge OR manual payment

This is the important part of the roofing-business demo.

🧾 Step 15 — Final invoice

After the job is completed, your server can create a final invoice using the saved payment method.

Example:

Roof project
──────────────
Total:       $8,500
Deposit:      -$500
──────────────
Balance:     $8,000

The server can create the invoice for:

$8,000

and either:

Automatic
Charge saved payment method

or:

Manual
Send invoice to customer

The ZIP contains the invoice helper and webhook structure for this flow.

📊 Step 16 — Test tracking

The website fires these custom events:

estimate_requested
service_viewed
deposit_started

For example:

Customer opens service
        ↓
service_viewed

Customer submits estimate:

estimate_requested

Customer starts deposit:

deposit_started

Whop handles standard page-view/checkout tracking automatically on its hosted Website environment.

🔔 Step 17 — Set up Webhooks

In your Whop developer/dashboard settings, create a webhook endpoint for the project.

Your production server should process events such as:

setup_intent.succeeded
payment.succeeded
payment.failed
invoice.created
invoice.paid

The ZIP contains:

server/webhook.ts

This is where you connect the webhook events to your database/job system.

🌎 Step 18 — Change the demo company

Open:

src/lib/config.ts

You'll see:

name: "Summit Roofing",

You can change it to:

name: "Texas Pro Roofing",

You can also change:

phone
email
service area
address
services
reviews
pricing

The website is structured so you don't have to rebuild the page to create another roofing-company demo.

🎨 Step 19 — Change colors/design

The main design variables are at the top of:

src/styles.css

For example:

--ink:#0b1220;
--paper:#f5f3ee;
--accent:#e5ff5c;

Change these values to match the roofing company's branding.

🚀 Step 20 — Deploy to Whop

When everything works in sandbox:

npm run typecheck

Then:

npm run build

If everything is okay:

whop apps deploy

Whop will provide the hosted deployment information.

Use the exact hosted URL shown by your Whop dashboard/CLI for the challenge submission.

✅ Final challenge checklist

Before submitting, make sure all of these work:

☑ Whop Website
☑ Live Whop-hosted URL
☑ Mobile responsive
☑ Desktop responsive

☑ Roof Repair
☑ Roof Replacement
☑ Roof Inspection

☑ $149 inspection plan
☑ $500 deposit plan
☑ $350 flat-rate repair plan

☑ Estimate form
☑ Whop Lead created

☑ CheckoutElement
☑ ExpressCheckoutElement
☑ BrandingElement
☑ Apple Pay / Google Pay where eligible
☑ No custom card form

☑ Sandbox payment successful
☑ Deposit flow tested
☑ Setup intent tested
☑ Payment method saved
☑ Final invoice tested

☑ estimate_requested
☑ service_viewed
☑ deposit_started

☑ Webhooks configured
☑ Production environment tested


The ZIP also contains a README.md and DEPLOY-WINDOWS.md with the commands in order, so you can keep those open while setting it up.