FIVE STAR GENERAL DESIGN AND CONSTRUCTION
BILINGUAL WEBSITE + AI CHAT + ADMIN DASHBOARD

WHAT IS INCLUDED
- index.html: current bilingual Amharic/English company website with AI chat.
- admin.html: protected bilingual admin dashboard.
- netlify/functions/chat.mjs: server-side AI endpoint (API key is never in browser code).
- netlify/functions/inquiry.mjs: saves website enquiries.
- netlify/functions/auth.mjs: admin login/logout and signed secure session cookie.
- netlify/functions/admin.mjs: protected enquiry and project management API.
- netlify/functions/projects.mjs: public read-only published gallery.
- netlify/functions/lib/common.mjs: shared session and storage helpers.
- Netlify Blobs: persistent storage for enquiries and gallery records.

BEFORE DEPLOYING
1. Open your Netlify account and choose the existing site: five-star-construction.
2. Open Project configuration > Environment variables.
3. Add these variables (use secret values; never paste them into index.html):
   ADMIN_PASSWORD = choose a long, unique admin password.
   SESSION_SECRET = a random secret of at least 32 bytes. Generate one with:
     openssl rand -hex 32
   OPENAI_API_KEY = your secret API key from https://platform.openai.com/api-keys
   OPENAI_MODEL = a text model enabled for your API account (default in code: gpt-6.2-sol).
4. Save the environment variables.
5. Deploy through a Git-connected Netlify build or the Netlify CLI so the Functions and npm dependency are bundled. A plain static drag-and-drop deploy does not run the build step required by serverless functions.
   CLI path (from this extracted project folder):
     npm install
     npm install -g netlify-cli
     netlify login
     netlify link   (select the existing five-star-construction site)
     netlify deploy --prod
   Git path: upload these project files to a GitHub repository, then in Netlify choose Add new project > Import an existing project and connect that repository. Keep the project root as the base directory; netlify.toml configures publish and functions directories.
6. Wait for the deploy to finish. Open https://five-star-construction.netlify.app/.
7. Test the AI assistant in Amharic and English. Submit a test enquiry.
8. Open https://five-star-construction.netlify.app/admin.html and sign in with ADMIN_PASSWORD.
9. In the dashboard, check the test enquiry. Add a project using an HTTPS image URL to test the public gallery.

IMPORTANT
- OpenAI API usage is billed separately from a ChatGPT subscription. Set usage limits/budget alerts in your API account.
- Do not share ADMIN_PASSWORD, SESSION_SECRET or OPENAI_API_KEY with anyone.
- The admin page is protected by a signed HttpOnly/Secure/SameSite cookie. Change the password by updating ADMIN_PASSWORD in Netlify and redeploying/restarting the site functions.
- Enquiries and project records are stored in Netlify Blobs. Back up important business records regularly.
- The gallery form accepts an HTTPS image URL; it does not upload image files yet.
- AI replies are customer-service assistance, not approved structural designs, official BOQs or binding quotations. Qualified professionals must review engineering decisions and estimates.
- The previous live website is not changed by preparing this ZIP. The new version becomes live only after you deploy it to the existing Netlify site.
