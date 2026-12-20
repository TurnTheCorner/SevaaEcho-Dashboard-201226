SEVAA ECHO Business Intelligence Dashboard

Vercel deployment:
1. Extract this ZIP file.
2. Open https://vercel.com and sign in.
3. Choose Add New -> Project.
4. Import the extracted project folder using Vercel CLI/Git, or drag the folder into the Vercel deployment flow if available.
5. Framework Preset: Other.
6. Build Command: leave blank.
7. Output Directory: leave blank (project root).
8. Deploy.

This is a static single-page HTML application. Chart.js is loaded from a CDN, so charts require internet access.
Data is stored in the browser's LocalStorage and is not synced between devices. Export JSON regularly to back up your changes.
