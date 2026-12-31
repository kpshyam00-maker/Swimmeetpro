# SwimMeet Pro — Swimming Meet Manager

A lightweight, single-file web application for managing swimming meets directly in the browser.

## Features
- **Meet & Event Setup:** Configure meet details, course (`25m SCM` / `50m LCM` / `25yd SCY`), lane count (`6`, `8`, `10`), and event program.
- **Excel Swimmer Entry Import:** Upload `.xlsx`, `.xls`, or `.csv` files with automatic column mapping and smart event matching.
- **Start List & Marshalling:** Search, filter, check in swimmers, print, and export to Excel/CSV.
- **Auto-Seeded Heat List:** Center-Out, Circle Seeding, and Fastest-First seeding with printable pool-deck heat sheets.
- **SST Control Export:** Generate `generic.sch` and `startlist.slx` files for Superior Swim Timing (GNET shared folder).
- **Generic File Exchange:** Export/import `.json`, multi-sheet `.xlsx`, `.csv`, and `.sd3/.hy3`-style text files.
- **Private Owner Login & Access Control:** No public sign-up. Default Owner login (`admin@swimmeet.com` / `admin123`) can issue limited-access credentials and create full `.json` backups.

## Deploy on GitHub Pages
1. Create a new **Public** repository on [GitHub](https://github.com/new) (e.g., `swimmeet-pro`).
2. Click **Add file → Upload files** and upload `index.html`, `README.md`, and `.nojekyll`.
3. Click **Commit changes**.
4. Go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to `Deploy from a branch`, **Branch** to `main` / `/ (root)`, and click **Save**.
6. Wait ~1 minute — your permanent link will be live at:
   `https://<your-username>.github.io/swimmeet-pro/`

## How to Upgrade Later (Same Link)
1. Save a backup inside the app (**Users & Access → Download Backup**).
2. Open your GitHub repository → **Add file → Upload files**.
3. Upload the updated `index.html` and click **Commit changes**.
4. Your live link updates automatically in ~30–60 seconds.

## Security Note
This app runs purely in the browser and stores accounts/data in `localStorage`. Because free GitHub Pages repositories are public, do not hardcode real private passwords in `index.html`. For multi-device cloud login and real-time sync, connect a backend such as Supabase or Firebase Auth.
