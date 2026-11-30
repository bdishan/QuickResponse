# QuickResponse 🔥🤝

**Wildfire health-relief matching: connect people who need help with neighbours who can give it, in a few taps.**

### ▶️ [Try the live demo](https://bdishan.github.io/QuickResponse/)

Built at the **University of Alberta Climate-Health (Wildfire) Hackathon**, November 28, 2026.

> ⚠️ **Demo only, not an emergency service.** All posts, people and alerts are fictional. In an emergency, call 911 and follow official alerts (for example, Alberta Emergency Alert).

<p align="center">
  <img src="docs/screenshots/7-dashboard.png" alt="Command Dashboard with relief map, need and offer pins, and match lines" width="900">
</p>

---

## The problem

During a wildfire evacuation, help gets scattered across Facebook groups, WhatsApp chats, Nextdoor, SMS and phone calls. Someone who needs power for an oxygen concentrator, a cold spot for insulin, or an accessible ride may post once and get lost in the noise. People who can help often don't see them in time.

People with health needs, people without a car, older adults and people who don't speak English are hit hardest.

## The idea

QuickResponse has two sides:

1. **Quick Intake (for the public):** tap what you need or can offer. It takes about three taps, with no long form and no account.
2. **Command Dashboard (for volunteers and coordinators):** posts from many channels go into one place. Duplicate posts are merged, urgent health needs go to the top, and each need is paired with the nearest matching offer on a map.

---

## Walkthrough

### 1. Quick Intake: ask for help or offer it
Big buttons, plain language, English and French. Choose **I need help**, **I can help**, or **Check on someone**.

<p align="center"><img src="docs/screenshots/1-home.png" alt="Quick Intake home screen" width="320"></p>

### 2. See help near you
After you pick a need (for example **Shelter**), QuickResponse shows matching offers sorted by distance. The **📤 Share with someone who can help** button opens your phone's share sheet. If that isn't available, it copies the text or falls back to SMS, so it works without a server.

<p align="center"><img src="docs/screenshots/3-matches.png" alt="Matching offers near the user with a Share button" width="320"></p>

### 3. Helpers get alerted (simulated)
If you offer help, the **helper inbox** shows the alert you would get when a nearby need matches your offer. For example, an urgent request for a wheelchair-accessible van 3.8 km away.

<p align="center"><img src="docs/screenshots/4-helper-inbox.png" alt="Simulated helper inbox showing an urgent nearby need" width="320"></p>

### 4. Check on someone
Record whether a person is **Safe**, **Needs help** or **Can't reach**, with an optional name and contact. Consent is required before saving. The demo only uses example people.

<p align="center"><img src="docs/screenshots/5-check-in.png" alt="Check on someone form with status options" width="320"></p>

### 5. Works when the connection drops
Wildfires knock out cell service. If you post while offline, the post is queued and marked **"waiting to send"** (simulated). There is also a **low-bandwidth text-only** mode and a **printable checklist**.

<p align="center"><img src="docs/screenshots/6-offline-queue.png" alt="Offline status showing 1 post waiting to send" width="320"></p>

### 6. Command Dashboard: matches, urgent first
Each need is paired with an offer **in the same category within 10 km**, sorted **urgent first, then nearest first**. Coordinators can **Claim** a match and **Mark resolved** when it's done; resolved needs drop off the map and out of the counts. An **equity gap** warning flags needs with no offer nearby, so someone reaches out directly.

<p align="center"><img src="docs/screenshots/8-matches-claim.png" alt="Matches list with urgent-first ordering, claim and equity gap warning" width="800"></p>

### 7. One feed from many channels
Posts from Facebook, WhatsApp, SMS, Nextdoor and others are shown in one feed. Duplicate posts about the same need are merged.

<p align="center"><img src="docs/screenshots/9-merged-feed.png" alt="Merged feed of posts from several channels" width="800"></p>

---

## Example stories (fictional)

- **An evacuation ride.** A dialysis patient in Jasper needs a wheelchair-accessible van. Their family posts in a WhatsApp group. The dashboard flags it urgent, and a volunteer 700 m away with an accessible van claims it.
- **Shelter for a family.** A family of five with a dog finds the hotels full. They tap **Shelter**, see a spare room 2.9 km away where pets are welcome, and use **Share** to send their request to the host.
- **A wellness check.** A daughter in Edmonton can't reach her father in Fort McMurray. She logs **Can't reach** with consent, and a nearby volunteer checks on him.

## Features at a glance

| Feature | What it does |
|---|---|
| 🆘 Quick Intake | Need / offer / check-in in ~3 taps, no account |
| 🗺️ Relief map | Need and offer pins with match lines (Leaflet + OpenStreetMap) |
| 📍 Location | Demo towns (Jasper, Edson, Fort McMurray, Kelowna) or your own location |
| 🔀 Matching | Same category, ≤10 km, urgent first, nearest first |
| 🧹 De-duplication | Merges repeated posts about the same need |
| ⚖️ Equity gap | Flags needs with no nearby offer |
| ✅ Claim / Mark resolved / Reopen | Closes the loop so the board stays current |
| 📤 Share | Native share sheet → copy → SMS fallback |
| 📶 Offline | Queued posts, text-only mode, printable checklist |
| 🇨🇦 Bilingual | English and French |

## How to run it

- **Online:** open **https://bdishan.github.io/QuickResponse/**
- **Offline:** download [`index.html`](index.html) and double-click it. It's one file, with no install, build or server needed. The street map needs internet; everything else works offline.

Tip: pick **Jasper** as the demo location, then try **I need help → Shelter**, and open the **Command Dashboard** tab.

## How it's built

- A **single HTML file** with plain JavaScript and CSS, and no framework or build step
- **[Leaflet](https://leafletjs.com/)** for the map, with **[Humanitarian OpenStreetMap](https://www.hotosm.org/)** tiles
- Distances are calculated in the browser with the haversine formula
- No backend: entries live in the page and clear on reload

## Privacy and limits

- All posts, names and check-ins are **fictional**. Do not enter real personal or health information.
- Alerts, claims, SMS/WhatsApp replies and offline sending are **simulated**. Nothing is sent anywhere.
- **Share** hands text to your own device's share sheet, and may include a map link.
- A real version would need consent flows, verification of helpers, moderation, secure storage, and coordination with official emergency services.

## Data and credits

- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), tiles by Humanitarian OpenStreetMap Team / OSM France
- Town coordinates: GeoNames, [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada)
- Built by **Team QuickResponse** at the University of Alberta Climate-Health (Wildfire) Hackathon 2026, with help from GitHub Copilot.
