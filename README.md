# Migdalor – Unit Information Display

**Migdalor** ("lighthouse") is a full-screen information board for a unit's lobby screen. It rotates automatically between two pages of content, so everyone passing by can see the week's schedule, current notices, today's duty roster, birthdays and photos from unit life.

Built with **Vue 3 and Quasar**, with data served from a REST API (a `json-server` mock in development).

## Features

### Main page ("routine")
- **Live clock** with Gregorian and **Hebrew dates** (Hebcal) and an animated sun / moon indicator
- **Notice board** with the latest announcements
- **Today's duty roster and emergency numbers**: assignments are filtered by date in the `Asia/Jerusalem` time zone (moment-timezone)
- **Two-week calendar** of events, colour-coded by subject (FullCalendar, day-grid view)

### Second page
- **Birthdays** of the current period, grouped by company
- **Unit life gallery**: an auto-playing photo carousel (Quasar `q-carousel`)

### Display controls
- Automatic page rotation with smooth transitions
- On-screen buttons to switch pages manually and to pause / resume rotation
- Hebrew RTL layout with custom Hebrew fonts, sized for a TV screen

## Tech Stack

- **Vue 3** (Options API) + **Quasar 2**
- FullCalendar 5 (Vue 3 adapter, day-grid)
- Axios
- Moment.js / moment-timezone, Hebcal
- Bootstrap 5 and Bootstrap Icons
- json-server (mock REST API)
- Vue CLI, Babel, ESLint

## Project Structure

```
migdalor-new/
├── data/db.json                 # Mock data: notices, jobs, events, subjects, birthdayList
└── src/
    ├── App.vue
    ├── main.js                  # API base URL
    ├── views/Shigra.vue         # Page controller: data loading and page rotation
    └── components/
        ├── mainPage/
        │   ├── topBar/          # Header with swap / pause controls
        │   ├── time/            # Clock and dates
        │   ├── noticeBoard/     # Notices
        │   ├── jobs/            # Duty roster and emergency numbers
        │   └── calendar/        # Two-week calendar
        └── secondPage/
            ├── Birthdays/       # Birthdays by company
            └── havai/           # Photo carousel
```

## Getting Started

Requires **Node.js 16+**.

```bash
npm install

# terminal 1: mock API on http://localhost:3000
npx json-server --watch data/db.json --port 3000

# terminal 2: development server
npm run serve
```

Build for production:

```bash
npm run build
```

## Related Projects

- [migdalor-hirum](https://github.com/nlnl03/migdalor-hirum) – the emergency-mode version of the display

## Author

**Noam Lavi** · [GitHub](https://github.com/nlnl03)
