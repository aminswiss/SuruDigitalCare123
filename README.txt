Suru Digital Care — Final restart bundle
Generated: 2025-12-04T18:55:17.694958Z

This bundle is the restart you requested. It keeps the preview theme and makes the "Get Estimate Now" form functional via SendGrid serverless.
WhatsApp number (visible on site): 00918866362533
(wa.me link included in homepage points to +91 8866362533)

Files included:
- index.html               (homepage, theme matching preview)
- contact.html             (contact page with address and contact details)
- api/sendgrid_send.js     (Vercel serverless function - no external deps)
- server/sendgrid_send.php (PHP fallback)
- submissions.csv          (empty log)
- README.txt               (this file)

Important: Do NOT commit SendGrid API keys. Use Vercel environment variables.

Step-by-step: Make the site live & form working on SendGrid
1) Prepare GitHub repo
   - Delete current repo files (or create a new repo).
   - Upload the files from this ZIP preserving folder structure:
     index.html
     contact.html
     api/sendgrid_send.js
     server/sendgrid_send.php
     submissions.csv
     README.txt
   - Verify the api/ folder is at repo root (Vercel requires this).

2) Add environment variables in Vercel (Project -> Settings -> Environment Variables) (Production):
   - SENDGRID_API_KEY = <NEW SendGrid API key>  <-- create a new key in SendGrid (see step 3)
   - FROM_EMAIL = surudigitalcare@gmail.com

3) Create a SendGrid API key (rotate old key)
   - Login https://app.sendgrid.com
   - Settings -> API Keys -> Create API Key
   - Name: SuruSite-Vercel
   - Permissions: Restricted -> Mail Send (only)
   - Click Create & View and copy the key immediately (you won't see it again)
   - In SendGrid -> Settings -> Sender Authentication -> Single Sender -> ensure surudigitalcare@gmail.com is VERIFIED

4) Redeploy on Vercel
   - Vercel will detect the api/ folder and deploy serverless functions automatically.
   - Wait for build to finish.

5) Test the form
   - Open live site and submit the Get Estimate Now form with sample data.
   - Successful response: "Request sent — we will contact you soon."
   - If error, collect:
     a) Browser DevTools Network -> Request Payload for /api/sendgrid_send
     b) Vercel Dashboard -> Functions -> /api/sendgrid_send -> Latest Execution -> Logs (look for DEBUG raw body and DEBUG parsed body)
     c) Exact status text shown under the form
   - Paste these three items to support and they will diagnose quickly.

6) If you exposed your old SendGrid API key earlier (in chat or repo), REVOKE it immediately:
   - SendGrid -> Settings -> API Keys -> find the old key -> Revoke/Delete

Notes about WhatsApp number
- Visible number on site: 00918866362533
- For clicking to open WhatsApp we used wa.me link that requires country code without leading zeros. The wa.me link in files points to https://wa.me/918866362533
  (If you want a different wa.me number, tell me the exact international format: e.g. +91xxxxxxxxxx)

If you'd like me to push these files to a new GitHub repo for you, tell me the desired repo name (I will create the files for you but you must connect your GitHub or copy them).

Security reminder
- Never paste API keys in public chat. Rotate keys immediately if accidentally shared.

---
If you want, download the ZIP and I'll guide you step-by-step while you upload and deploy on GitHub+Vercel. 
