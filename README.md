# Deva Medical Center — website, booking, WhatsApp bot & staff portal

A complete, self-hosted hospital website:

- **Public website** — modern responsive design with services, doctors, live weekly schedules, news, contact/map and a floating WhatsApp button.
- **Online booking** — service → doctor → date → only free time slots → details. The patient instantly gets a booking reference and a confirmation message (text you can edit).
- **Patient tracking** — patients enter reference + phone to see a live timeline (Booked → Confirmed → Checked in → With the doctor → Completed), how many patients are ahead of them today, and can cancel.
- **WhatsApp assistant** — patients send “Hi” and can book (using real doctor availability), list/track, cancel, see services & hours, view doctors' schedules, or ask for a human. Reception can take over any chat from the inbox.
- **Staff portal** (`/admin`) for super admin, admins and receptionists:
  - Dashboard with live queue (one-click Check in → Send to doctor → Complete), 7-day chart, doctor load, channels
  - Appointments: filter, search, change status, reschedule, notes, walk-in bookings, printable slip, CSV export
  - Patients: records, history, edit, delete
  - Doctors & schedules: add/edit/delete doctors, photos, services, **weekly hours** and **leave / special days**
  - Services, News & posts (post, update, pin, unpublish, delete)
  - Website & clinic info: name, logo, contacts, hours, homepage text, statistics, colours, booking rules, patient messages
  - **Daily report**: printable A4 / Save as PDF (by doctor, service, channel, full list, new patients, revenue, signature lines)
  - **Staff & access** (super admin only): create accounts and tick exactly which areas each person can see or change
  - Activity log of every change

## Run it

Requires **Node.js 22.5 or newer** (uses Node's built-in SQLite — nothing else to install).

```bash
npm install
cp .env.example .env      # optional
npm start
```

Open http://localhost:3000 for the website and http://localhost:3000/admin for the staff portal.

### First sign-in

| Role | Email | Password |
|---|---|---|
| Super admin | superadmin@devamc.com | ChangeMe123! *(must be changed at first sign-in)* |
| Admin (demo) | admin@devamc.com | Admin123! |
| Receptionist (demo) | reception@devamc.com | Reception123! |

Delete or disable the demo accounts in **Staff & access** before going live. Set `SEED_DEMO=0` before the first start to begin with an empty hospital (no demo doctors/services/posts/staff).

## Roles & permissions

The **super admin** always has full access and is the only one who can manage staff. For every other account the super admin ticks the areas they can use:

view dashboard · view appointments · manage appointments · view patients · manage patients · services · doctors · doctor schedules · news & posts · website & clinic info · daily reports · WhatsApp · activity log

“Receptionist defaults” and “Admin defaults” buttons fill in a sensible starting set. Access is enforced on the server, not just hidden in the menu.

## Connect WhatsApp (Meta WhatsApp Cloud API)

You can test the full bot right away in **Staff portal → WhatsApp → Test the bot** (nothing is sent to a phone; bookings made there are real).

To connect your real number:

1. Put the site on a public **HTTPS** address (see Deploy).
2. At developers.facebook.com create an app, add **WhatsApp**, and add your business number.
3. Copy the **Phone number ID** and create a **permanent access token** (Business settings → System users, permission `whatsapp_business_messaging`).
4. In WhatsApp → Configuration set **Callback URL** to `https://YOUR-DOMAIN/webhook/whatsapp`, **Verify token** to the value shown in the portal (default `deva-verify`), and subscribe to **messages**.
5. In the portal paste the token, phone number ID and **App secret**, tick **Enable**, save. Send “Hi” to your number.

Notes: replies to patients are free-form text inside WhatsApp's 24-hour customer-service window. Status updates you start later (e.g. “your appointment was moved”) outside that window need a Meta-approved message template. Every message — sent, failed or received — is logged in the inbox.

## Deploy

Any Node host works (VPS, Render, Railway, Fly.io, a hospital server). Keep `data/` (database) and `uploads/` (images) on persistent storage and back up `data/hospital.db` daily.

```bash
# Docker
docker build -t carepoint .
docker run -d -p 3000:3000 -v carepoint-data:/app/data -v carepoint-uploads:/app/uploads --env-file .env carepoint
```

Put it behind HTTPS (Nginx/Caddy or your host's TLS) and set `NODE_ENV=production` so login cookies are secure-only.

## Project structure

```
server.js              Express app, auth routes, WhatsApp webhook
src/db.js              SQLite schema, settings, permissions, demo data
src/core.js            Availability engine, bookings, status changes, messages
src/bot.js             WhatsApp conversation flow
src/whatsapp.js        Meta Cloud API sender, signature check, message log
src/routes-public.js   Website API (site data, slots, booking, tracking)
src/routes-admin.js    Staff API (all management, reports, users)
public/                index.html (website), admin.html (portal), report.html (print)
```

## Customising

Almost everything visible is editable in the portal (Website & clinic info). The booking confirmation and status messages support `{name} {ref} {service} {doctor} {date} {time} {status} {hospital} {phone} {address}`. Colours: Website & clinic info → Branding.
