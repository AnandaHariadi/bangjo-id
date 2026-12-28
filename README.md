# BANGJO AR — Penglipuran Spatial Tourism & WebAR Platform

An integrated WebAR and 3D spatial tourism platform for **Desa Wisata Penglipuran, Bali**, uniting interactive cultural simulations, local culinary mapping, and digital MSME storefronts without visual clutter.

## Key Features

- **3D Spatial & WebAR Experience:** Interactive 3D canvas (`Three.js`) and AR camera modal for exploring Balinese *Angkul-Angkul* architecture and cultural landmarks.
- **Festival & Ritual Simulation:** Virtual cultural festival showcase paired with synthesized spatial gamelan audio (`audioSynth`).
- **Smart MSME Storefront & QRIS:** Zero-visual-pollution digital storefronts for local artisans with integrated QRIS payment flow.
- **Culinary Map & Digital Passport:** Interactive culinary discovery map and visitor digital passport system.
- **AI Makeover Preview & Multilingual UI:** Interactive visual preview module with built-in translation support.

## Tech Stack

- **Frontend:** React 19, Vite 8, Tailwind CSS 3
- **3D & Spatial:** Three.js
- **UI & Utilities:** Lucide React, `clsx`, `tailwind-merge`, `canvas-confetti`
- **Code Quality:** Oxlint

## Project Structure

```text
src/
├── components/
│   ├── AIMakeoverSection.jsx
│   ├── ARCameraModal.jsx
│   ├── CulinaryMapSection.jsx
│   ├── DigitalPassportSection.jsx
│   ├── FestivalSimulationSection.jsx
│   ├── QRISModal.jsx
│   ├── SmartStorefrontSection.jsx
│   └── ThreeCanvas.jsx
├── data/
│   └── mockData.js
└── utils/
    ├── audioSynth.js
    └── translations.js
```

## Getting Started

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Run linter
npm run lint

# Build for production
npm run build
```

## Author

**Muhammad Ananda Hariadi** — [GitHub](https://github.com/AnandaHariadi) · [LinkedIn](https://www.linkedin.com/in/anandahariadi/)
