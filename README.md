```markdown
# CaféFlow POS + MyInvois Hub

A modern, single‑file front‑end application combining a **Point of Sale system** for cafés with a **MyInvois e‑invoicing dashboard** – built with vanilla HTML, CSS, and JavaScript. Designed as a production‑grade prototype that demonstrates enterprise front‑end architecture.

![License](https://img.shields.io/badge/license-MIT-blue)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

## 📸 Preview

![CaféFlow POS Screenshot](https://via.placeholder.com/800x500?text=CaféFlow+POS+%2B+MyInvois+Hub)  
*The dashboard, POS terminal, and e‑invoicing views share a unified glassmorphism design system.*

## ✨ Key Features

### 🧾 Point of Sale
- **Product catalog** organised by categories with visual grid and live search
- **Cart management** with add/remove, quantity controls, and real‑time tax calculation
- **Checkout flow** with payment method selection (Cash, Card, Contactless)
- **Receipt preview** – a thermal‑style receipt before payment, with QR code placeholder
- **Inventory tracking** – stock levels decrease after each sale, with low‑stock warnings

### 📄 MyInvois E‑Invoicing (Malaysia LHDN)
- **Document management** – create, view, and filter invoices, credit notes, debit notes, etc.
- **Taxpayer registry** – maintain supplier and buyer TINs
- **Submission tracking** – each document gets a Submission UID and follows a status lifecycle (pending → valid / invalid)
- **Invoice generation during checkout** – optionally create a MyInvois e‑invoice directly from a POS sale

### 🎛️ Premium UX
- **Dark / light mode** with persistent theme
- **Command palette** (`Ctrl+K` / `⌘K`) to instantly navigate or search
- **Offline awareness** banner
- **Responsive design** – mobile‑first, works on tablets and desktops
- **Micro‑interactions** – animated toasts, modal dialogues, hover states, skeleton loaders
- **Full keyboard accessibility** and semantic HTML

## 🏗️ Architecture & Design

Despite being a single HTML file, the code follows **enterprise front‑end patterns**:

| Concept               | Implementation                                      |
|-----------------------|-----------------------------------------------------|
| State management      | Pub/Sub store with atomic `update()` pattern        |
| Rendering             | Modular renderer functions, targeted DOM updates    |
| Event handling        | Centralised event delegation                        |
| Persistence           | `localStorage` with namespaced keys and dirty‑check |
| Theming               | CSS custom properties (design tokens)               |
| Responsiveness        | Mobile‑first breakpoints, collapsible sidebar       |
| UI Kit                | Glassmorphism cards, status pills, consistent shadows|

### Why vanilla JS?
No frameworks were used to **keep the prototype dependency‑free** and to demonstrate that clean architecture is possible without React/Vue/Angular. The patterns used map directly to modern frameworks (Zustand, Redux Toolkit, TanStack Query).

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools, no server required

### Installation
Simply download or clone this repository and open `index.html` in your browser.

```bash
git clone https://github.com/your-username/cafeflow-pos-invois.git
cd cafeflow-pos-invois
# Open index.html directly or serve with any static server
python3 -m http.server 8000
```

All data is stored in your browser's localStorage. Refresh the page to reset to demo data, or use the Settings → Reset All Data button.

🧭 Usage

Switching Views

Use the sidebar to move between:

· Dashboard – sales stats, charts, recent invoices
· POS Terminal – start a new sale
· Inventory – view and manage stock
· E‑Invoices – manage all MyInvois documents
· Submit Documents – manually create an e‑invoice/credit note
· Taxpayers – add or validate TINs
· Settings – toggle theme, reset data

POS Checkout Flow

1. Tap products or use the category filter.
2. Adjust quantities in the cart.
3. Click 💳 Checkout.
4. Choose a payment method – the receipt preview updates live.
5. Optionally check "Generate MyInvois e‑Invoice" and fill in the buyer’s TIN.
6. Confirm payment – the sale is recorded, inventory is updated, and an e‑invoice is submitted (simulated).

Command Palette

Press Ctrl + K (Windows/Linux) or ⌘ + K (Mac) to open a quick‑search menu. Start typing to jump to any view.

🧪 Tech Stack

· HTML5 – semantic, accessible
· CSS3 – custom properties, glassmorphism, flex/grid, animations
· Vanilla JavaScript (ES6+) – no libraries or frameworks
· Canvas API – for charts
· localStorage – for data persistence

📁 File Structure

```
.
├── index.html       # The entire application
├── README.md        # You are here
└── (no other files)
```

Yes, it’s one self‑contained HTML file.

🔮 Limitations & Future Improvements

This is a front‑end prototype and not production‑ready for real deployment. Key limitations:

· No real backend – no authentication, no server‑side validation, no real API integration.
· localStorage only – data is not shared between devices, can be tampered with, and has size limits.
· Simulated MyInvois – API calls are mocked; no digital signing, no real submission to LHDN.
· No multi‑terminal sync – inventory updates are not atomic across tabs.
· No real authentication – roles are stored in plain localStorage.

Recommended upgrades for production:

· Backend (Node.js, Python, or Supabase)
· IndexedDB or a proper database
· JWT‑based authentication & role‑based access
· Real MyInvois API integration (OAuth 2.0, digital signatures, polling)
· PWA capabilities for offline‑first usage
· Component‑level rendering (React, Vue, or vanilla Web Components)

🤝 Contributing

Contributions, issues, and feature requests are welcome!
Feel free to check the issues page.

📄 License

This project is MIT licensed.
Please replace the placeholder image and repository links with your own.

---

Built with ❤️ by a front‑end engineer who believes vanilla JS can be beautiful.
If you find this useful, give it a ⭐!

```
```