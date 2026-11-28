# JM Venture Hotel

A hotel front-desk app for 8 rooms: room board, check-in, renewals, advance payments,
weekly income dashboard and reports. It works offline and installs on a phone's home screen.

Plain HTML, CSS and JavaScript. No build step and nothing to install.

## Run it in VS Code

1. Open this folder in VS Code (File, Open Folder).
2. Install the **Live Server** extension (VS Code suggests it automatically).
3. Right-click `index.html` and choose **Open with Live Server**.

Without Live Server you can run `python -m http.server 5500` in this folder and open
http://localhost:5500.

Double-clicking `index.html` also works, but offline install needs a web address (see below).

## Sign in

The app starts empty. The first time each account signs in it must choose its own PIN (the starting PINs below are only for that first sign-in). Five wrong PINs lock an account for 5 minutes. PINs are stored hashed when the browser allows it (HTTPS or localhost).

| Account | Role | Demo PIN |
|---|---|---|
| CEO | Super admin | 1111 |
| Manager | Admin | 2222 |

Sign in as the CEO, open **Manage, Users, Reset PIN**, and set real PINs.

## What each role can do

- **Super admin (CEO):** everything. Edit rates, add rates or hours, rename rooms, add or turn off
  admins, reset PINs, void payments, back up and restore data, see the activity log.
- **Admin (Manager):** check guests in and out, renew, take advance payments, view the dashboard
  and reports. Cannot change rates or users, and cannot void payments.

## Expenses

Both roles can record expenses in the **Expenses** tab (category, amount, note, date, cash or mobile money). Only the CEO can void one. Reports show expenses, net profit, expenses by category and the list, and the CSV export includes them.

## Rates

| Rate | Length | Price |
|---|---|---|
| Short stay | 2 hours | 40,000 SSP |
| Night | fixed checkout at 9:00 AM | 70,000 SSP |
| Full day and night | 24 hours | 120,000 SSP |

The CEO changes prices or adds more in **Manage, Rates**. A new price applies to future payments
only. Past payments keep the price that was charged.

## Settings in `js/config.js`

- `hotelName`: the name shown on screen.
- `seedDemo`: now `false` so the app starts empty. If you set it to `true`, the first
  launch loads sample payments. The CEO can remove them in **Manage, Data, Clear demo data**.
- `endingSoonMinutes`: how early a room is flagged "Ending soon".

## Files

| File | What it does |
|---|---|
| `index.html` | The page shell. |
| `css/styles.css` | All styling, light and dark mode. |
| `js/config.js` | Settings you are expected to edit. |
| `js/storage.js` | Saves data on the device. The one file to change when an online database is added. |
| `js/app.js` | The app: screens, rates, payments, dashboard, reports, roles. |
| `sw.js` | Service worker that keeps the app files on the device for offline use. |
| `manifest.webmanifest` | Lets the phone install the app to the home screen. |
| `icons/` | App icons. |

## Offline use and installing on a phone

Offline support and "Add to Home Screen" need a secure web address (HTTPS). `localhost` counts
during development, but a phone on your Wi-Fi opening your laptop's address does not.

1. Upload this whole folder to a static host with HTTPS (Netlify, Cloudflare Pages or GitHub Pages).
2. Open the link on the phone while it is online, once.
3. Add it to the home screen (Share, Add to Home Screen on iPhone; the Install prompt or the menu
   on Android Chrome).
4. After that it opens with no internet.

On `localhost` the service worker is switched off so your edits show straight away. To test offline
mode locally, open `http://localhost:5500/?pwa`, then use the browser DevTools (Application, Service
Workers, Offline). To remove it again, unregister it in the same panel.

When you change files, the new version arrives the next time the app is opened online. If you add
or rename files, list them in `ASSETS` in `sw.js` and change `CACHE` to a new name.

## Where the data lives, and backups

Right now every record is stored on the one device that entered it. Two phones do not share data
yet. Clearing the browser's site data erases it.

- Use **Manage, Data, Download backup** regularly and keep the file somewhere safe.
- **Restore** puts a backup back, including accounts and PINs.

Sign-in is still checked on the device only. Proper protection comes with the shared online database.

## Next step

Add a shared online database (Supabase) so the CEO sees the manager's income on their own phone.
The app already saves locally first, so it keeps working with no signal and sends new records when
a connection returns. Payments are only added, never edited, which keeps merging safe.
