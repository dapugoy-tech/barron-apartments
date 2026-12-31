BARRON APARTMENTS — WEBSITE STARTER PACKAGE
============================================

WHAT IS INCLUDED
- index.html: redesigned public apartment website
- content/site.json: editable website information, 8 unit listings, rates and availability
- admin/: Decap CMS owner content dashboard
- images/: five real apartment photos extracted from your original uploaded HTML
- netlify.toml: Netlify publish and basic response-header settings

IMPORTANT: THIS PACKAGE IS PREPARED BUT NOT YET LIVE.
The domain barronapartments.com has not been connected, and no owner login has been created. You must complete the account and hosting steps below. Never send anyone your password or private invitation link.

PUBLISHING CHECKLIST
1. Create/sign in to the owner's GitHub account: https://github.com/
2. Create a NEW repository named barron-apartments. Set it to Private if available for your plan.
3. Upload the CONTENTS of this folder (not the outer folder) to the repository's main branch.
4. Create/sign in to Netlify: https://app.netlify.com/
5. Add a new site by importing the GitHub repository. Build command: leave blank. Publish directory: .
6. After first deploy, open the Netlify site dashboard.
7. Enable Netlify Identity (or the current Identity feature shown in the dashboard) and set registration to INVITE ONLY / disable public sign-ups.
8. Invite ONLY the property owner’s email address. The owner accepts the invitation and creates their own password.
9. Enable Git Gateway for the site. This lets the authenticated owner account save content changes back to the Git repository.
10. Open https://YOUR-NETLIFY-SITE.netlify.app/admin/ and sign in as the invited owner. Confirm that the website content collection opens.
11. In Netlify Domain management, add barronapartments.com and follow the exact DNS instructions shown by Netlify.
12. In GoDaddy DNS, update only the records Netlify tells you to change. Keep access to the existing domain account. Wait for DNS and SSL to finish.

OWNER-ONLY SECURITY
- Keep registration invite-only; do not enable public registration.
- Invite only the owner's email. Do not invite the public or tenants as CMS users.
- The admin page is not protected by a hard-coded password. Its write access is controlled by Netlify Identity + Git Gateway.
- Keep the GitHub repository private if your plan allows it. Never put tokens, passwords, or private keys in this folder.

HOW THE OWNER UPDATES THE SITE
1. Open https://barronapartments.com/admin/ (after publishing and domain setup).
2. Sign in using the owner's invited account.
3. Open Website content > Website settings, units & rates.
4. Expand the unit to edit. Change the 6-month/12-month rate, availability, note, features or photos.
5. To upload a photo, use the Photos field and upload from the phone or computer.
6. Save and Publish. Netlify deploys the updated site from the repository.
7. Check the public website on phone and desktop.

PHOTO GUIDANCE
- Use real, current photographs of each unit.
- Upload landscape or portrait images with good lighting; keep each photo focused on one room/feature.
- Add several photos to the Photos list for a unit. The public card currently displays the first photo; the site can be extended to a click-through gallery later.
- The five included photos are the photos found embedded in the original HTML. Unit 6, the executive suite and Unit 3 have no photo in the provided HTML.

VIEWING REQUEST FORM
The public form is configured for Netlify Forms. After deployment, submit one test request and check the Forms area in the Netlify site dashboard. Configure form notification to the owner's email in Netlify. Do not advertise the form until a test submission has been received successfully.

CONTENT CHECK BEFORE LAUNCH
- Check every rate, utility amount, status and lease detail with the property owner.
- Original content says Unit 1 occupied until January 2027 and Unit 3 reserved until June 2027; confirm these dates before launch.
- Confirm which units include complimentary Wi-Fi.
- Confirm the Google Maps pin and landmark travel times.
- Confirm that the caretaker phone number is correct and approved for public display.

CURRENT TECHNICAL NOTES
- This is a static website with JSON content and Decap CMS editing.
- CMS saves content to the Git repository; Netlify then deploys it.
- Netlify currently advertises a Free plan with a monthly credit limit. Monitor usage and pricing before committing to it as a permanent zero-cost service.
- Domain renewal at GoDaddy is separate from hosting.
- The public site uses the Google Fonts CDN and Google Maps embed, which require internet access.
