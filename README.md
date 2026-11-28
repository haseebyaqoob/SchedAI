# SchedAI

**AI-powered meeting scheduling.** SchedAI helps you manage your calendar, optimizes your schedule, transcribes meetings live, and turns them into summaries and action items.

[Features](#features) · [Tech Stack](#tech-stack) · [Getting Started](#getting-started) · [Project Structure](#project-structure) · [Known Limitations](#known-limitations) · [The Journey](#the-journey) · [Contributing](#contributing)

---

## Features

### Calendar Management
- View your schedule in a weekly format
- Click any time slot to create an appointment
- Book, reschedule, and manage appointments
- Seed demo data to try out the app
- Drag-and-drop rescheduling *(coming soon)*

### AI Optimization
- Click **Optimize Schedule** to let AI reorganize your meetings
- Takes meeting priorities, travel time, and your preferences into account
- Preview changes before applying them
- Get email notifications when your schedule is updated

### Meeting Room
- Live transcription during meetings, powered by the Web Speech API
- Transcripts are saved automatically
- AI debriefs with summaries, action items, and follow-up suggestions

### Public Booking
- Share a booking link with guests
- Guests see your availability and book open time slots
- Automatic conflict detection
- Waitlist for when you're fully booked

### Settings
- Manage availability rules
- Set working hours and break times
- Customize your booking page
- Invite team members to your workspace

### n8n Workflow Automation
- Email notifications when appointments are booked, rescheduled, or cancelled
- Synchronization with external calendar systems
- Custom webhooks triggered by appointment events
- Multi-step workflows for appointment management

The endpoints for triggering workflows and managing automation rules live in `SchedAI_BE/app/blueprints/n8n.py`. This is a foundation you can extend with your own workflows, and it requires a separate n8n instance.

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, TypeScript, Vite, TailwindCSS, date-fns, Lucide React |
| **Backend** | Flask (Python), SQLAlchemy, JWT authentication |
| **Database** | PostgreSQL (via Supabase) |
| **AI** | Anthropic Claude API (AI features), Google Gemini API (optimization) |
| **Transcription** | Web Speech API |
| **Automation** | n8n |

## Getting Started

### Prerequisites

- Python and pip
- Node.js and npm
- A PostgreSQL database (we use Supabase)
- API keys for Anthropic Claude and Google Gemini
- An n8n instance, for workflow automation
- Chrome or Edge, for live transcription

### 1. Backend

From the repository root:

```bash
cd SchedAI_BE
pip install -r requirements.txt
```

Create a `.env` file with the following:

```env
DATABASE_URL=your_postgresql_url
JWT_SECRET=your_jwt_secret
SECRET_KEY=your_flask_secret
ANTHROPIC_API_KEY=your_anthropic_key
GEMINI_API_KEY=your_gemini_key
```

Start the server:

```bash
python run.py
```

The backend runs at `http://localhost:5000`.

### 2. Frontend

In a second terminal, from the repository root:

```bash
cd schedai-frontend
npm install
npm run dev
```

The frontend runs at `http://localhost:5173`.

## Project Structure

The main parts of the repository:

```text
.
├── SchedAI_BE/              # Flask backend
│   ├── app/blueprints/
│   │   └── n8n.py           # n8n workflow endpoints
│   ├── requirements.txt
│   └── run.py               # Backend entry point
├── schedai-frontend/        # React frontend (recommended)
└── schedai.html             # Vanilla HTML/CSS/JS version
```

## Known Limitations

| Area | Limitation |
|---|---|
| Google OAuth | The button is UI-only and not functional yet |
| Live transcription | Works only in Chrome and Edge |
| Demo data | The calendar starts from March 1, 2026 |
| n8n workflows | Require a separately configured n8n instance |

## The Journey

We started with ambitious plans. We got a lot done, with some bumps along the way.

### Three frontends, one winner

1. **Angular** was the original plan. None of us had really used it, and learning a new framework on a tight deadline got messy fast, so we pivoted.
2. **Vanilla HTML/CSS/JS** (`schedai.html`) works, but a large app with no type safety, no component architecture, and lots of DOM manipulation is no fun to maintain.
3. **React** (`schedai-frontend/`) is what we settled on. We know it best, and TypeScript and components let us move fast without breaking things. **Use this one.**

### The stretch goal we pulled off

We didn't think we'd have time for **n8n integration**, but we shipped a solid foundation for notifications, calendar syncing, and workflow automation.

### Other battles

- **Timezones:** UTC conversions, cross-timezone display, and daylight saving edge cases.
- **AI APIs:** Working with both Claude and Gemini meant handling quirks, rate limits, and response formats.
- **camelCase vs. snake_case:** Frontend and backend endpoint mismatches led us to have the backend return both formats.
- **Browser support:** The Web Speech API is most reliable in Chrome-based browsers, which limits where transcription works.

### What we'd do differently

- Stick with one frontend from the start
- Add more pre-built n8n workflow templates
- Fully implement Google OAuth
- Build deeper two-way Google Calendar sync with conflict resolution
- Smooth out the mobile experience
- Write more comprehensive tests

## Contributing

Fork the repo and submit a pull request. We'd especially love help with:

- Expanding the n8n workflow templates
- Completing Google OAuth integration
- Improving the Angular frontend (if you're brave)
- Adding more AI features
- Writing tests

Run into a problem? Open an issue on GitHub and we'll do our best to help.

---

Thanks for checking out SchedAI. Happy scheduling!
