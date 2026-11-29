# Clearhale — Local Setup & Development Guide

Follow these steps to set up, run, and test Clearhale on your local machine.

---

## 1. Prerequisites

Ensure you have the following installed on your system:
* **Node.js**: `v18.18.0` or higher (Node `v20.x` or `v22.x` recommended)
* **npm**: `v9.x` or higher
* **Git**: `v2.x`
* A modern web browser (Chrome, Edge, Firefox, Safari)

Verify your installation:
```bash
node -v
npm -v
```

---

## 2. Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/nilesh0199/ClearHale.git
   cd ClearHale
   ```

2. **Install project dependencies**:
   ```bash
   npm install
   ```

---

## 3. Environment Configuration

Clearhale is designed to run **out-of-the-box with zero configuration** (using built-in telemetry fallbacks and standard atmospheric models). 

To customize upstream API keys or enable full dual-AI streaming:

1. Copy the example environment file:
   ```bash
   cp .env.example .env.local
   ```

2. Configure keys in `.env.local` (optional):
   ```ini
   # OpenAQ v3 Physical Ground Station Telemetry (Optional, fallback provided)
   OPENAQ_API_KEY=your_openaq_api_key_here

   # Google Gemini API for Multilingual Conversational Guidance (Optional)
   GEMINI_API_KEY=your_gemini_api_key_here

   # Groq API for High-Speed LLM Inference (Optional)
   GROQ_API_KEY=your_groq_api_key_here
   ```

> [!NOTE]
> Even with no API keys configured, Clearhale runs completely:
> * Physical station assimilation uses the built-in OpenAQ community key.
> * If sensors are out of range or unmonitored, it seamlessly falls back to Open-Meteo's high-resolution global atmospheric model.
> * If AI keys are omitted, the conversational assistant uses high-fidelity grounded scientific templates.

---

## 4. Running the Development Server

Start the Next.js development server:
```bash
npm run dev
```

Open [http://localhost:3001](http://localhost:3001) (or [http://localhost:3000](http://localhost:3000)) in your browser.

* The app will request geolocation to fetch live physical air quality readings from the nearest CPCB/DPCC monitoring station.
* If location permission is denied or running on desktop without GPS, select any city from the curated 54+ city Indian catalog (Delhi, Mumbai, Bengaluru, Pune, Kolkata, etc.).

---

## 5. Running Automated Tests

Clearhale includes a comprehensive 120-test validation suite covering physical station calculations, WCAG contrast mathematics, boundary condition consistency, medical emergency triage, and multi-language matrix:

```bash
npm test
```

### Type Checking & Linting
Validate strict TypeScript compile-time safety:
```bash
npm run lint
```

---

## 6. Production Build

To test the optimized production build locally:

```bash
# 1. Compile and bundle Next.js 15 App Router
npm run build

# 2. Start the production server
npm start
```

---

## 7. Troubleshooting

* **Port Conflict**: If port `3001` or `3000` is already in use, run:
  ```bash
  npm run dev -- -p 3005
  ```
* **Microphone Voice Access**: Ensure your browser grants microphone permissions if testing the native voice input (Web Speech API) on the Ask tab.
* **Offline PWA Testing**: Open Chrome DevTools > Application > Service Workers / Network > Toggle "Offline" to experience offline caching and local compute persistence.
