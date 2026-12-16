# KIRUBAI STUDIO — public website

Public website only. No website administrator account, login or browser-only enquiry storage.

## Publish on Render
1. Create a Supabase project. Run schema.sql in its SQL Editor.
2. Copy the project URL and server-only service_role key from project settings. Never commit the key.
3. Upload the contents of this folder (including render.yaml and package.json) to a GitHub repository.
4. In Render create a Node Web Service from the repository (Free plan if available). Build: npm install. Start: npm start. Health check: /health.
5. Set SUPABASE_URL and SUPABASE_SERVICE_ROLE_KEY in Render Environment. Set NODE_ENV=production. Deploy.
6. Open the assigned onrender.com URL. Submit a test enquiry using information you control. Check Supabase Table Editor > enquiries for the row. Delete the test row.

## Read enquiries privately
Sign in to your own Supabase project and open Table Editor > enquiries. No customer records are publicly readable. You can export records there.

## Portfolio
Add only authorized public images to the portfolio storage bucket and add corresponding title, category, kind=image, url and optional object_path in the portfolio table. For films use kind=video and a public YouTube or Vimeo URL. No upload interface is exposed on the website. Existing external sample photos remain illustrative and are not bundled AI images. Replace them with authorized photos before using them as studio work.

## Local test
Node 22: set the two environment variables in your shell and run npm start. Open http://localhost:3000. Opening index.html directly allows browsing but cannot send enquiries.

No live deployment or Supabase credentials are included. Review privacy notice before launch. WhatsApp click-to-chat opens the configured business number; automatic notifications are not configured.
# studio
