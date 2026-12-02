# 🌍 Radha Raman Tours & Travels

> **Your journey, *devotedly* planned.** — Booked by people, not a bot.

Official web platform for **Radha Raman Tours & Travels**, a Nairobi-based full-service travel agency with 10+ years of experience arranging domestic and international flights, curated Kenyan safaris, beach getaways, hotel reservations, visa assistance, and travel insurance across 100+ destinations worldwide.

🔗 **Live Website:** [radharamantoursandtravels.com](https://radharamantoursandtravels.com)

---

## ✨ What This Site Does

- **Service Showcase:** Highlights core offerings including Flight Bookings, Game Drives & Safaris, Hotel Reservations, Visa Assistance, Custom Travel Packages, and Travel Insurance.
- **Featured Destinations & Indicative Pricing:** Displays popular packages from Nairobi (Maasai Mara, Diani Beach, Zanzibar, Dubai, London, and India) with clear starting rates.
- **Human-First Booking Flow:** Direct WhatsApp (`@rrt_travels_ltd`), phone, and email CTAs so travelers talk straight to a real travel advisor—no ticket queues or bots.
- **Responsive & Theme-Ready:** Clean, mobile-friendly layout featuring a dark/light mode toggle and smooth section navigation.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (`index.html`)
- **Hosting & CI/CD:** [Netlify](https://netlify.com) (`netlify.toml`) with automatic builds on push to `main`
- **Domain & SSL:** Custom `.com` domain managed via Netlify DNS with automatic HTTPS

---

## 📂 Project Structure

```text
radha-raman-travels/
├── index.html       # Complete multi-section website (markup, styles, and scripts)
├── netlify.toml     # Netlify deployment and routing configuration
└── README.md        # Project documentation
```

---

## 🚀 Setup & How to Run Locally

Because this is a lightweight static web project, you do not need any heavy build tools to run it locally.

### 1. Clone the Repository
```bash
git clone https://github.com
cd radha-raman-travels
```

### 2. Environment Configuration (`.env`)
This static frontend currently requires **zero environment variables** to run out of the box (no private API keys are stored in client-side code). 

If you extend the site with custom form handlers, analytics, or map integrations, create a `.env` file in the root directory (and ensure `.env` is added to `.gitignore`):
```env
# Optional: Add third-party keys if extending the project
NETLIFY_SITE_ID=your_site_id_here
CONTACT_WEBHOOK_URL=your_webhook_url_here
```

### 3. Launch the Site
- **Option A (Quickest):** Double-click `index.html` to open it directly in your browser.
- **Option B (Recommended for development):** Open the folder in VS Code, right-click `index.html`, and select **Open with Live Server** (or run `npx serve .` in your terminal).

---

## 🏢 Agency Details

- **Location:** Maruti Heights, 4th Floor, Langata Link Rd, Nairobi, Kenya
- **Contact:** +254 721 380 830 · `travelsradheradhe@gmail.com` · `@rrt_travels_ltd`

---

## 👤 Built By

**Jamine Muete**
- GitHub: [@Jyn8140](https://github.com)
