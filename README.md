# MedPulse 3D — AI-Powered Medicine Supply Intelligence Platform

[![Live Demo on Netlify](https://img.shields.io/badge/Live%20Demo-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://medpulse-3d.netlify.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](./LICENSE)

**Live Public Interactive 3D Website:** **https://medpulse-3d.netlify.app**

MedPulse 3D is an interactive 3D digital twin and supply-chain decision intelligence platform built with **React 19**, **TypeScript**, **Vite**, and **Three.js**. It predicts essential medicine stockouts before they occur, detects batches at risk of expiring unused, recommends constraint-verified stock redistributions across healthcare facilities, optimizes vendor procurement, and explains every decision transparently in real time.

---

## 1. The Real-World Problem

Healthcare facilities frequently face critical medicine shortages—even when surplus stock sits unused at another nearby clinic or hospital—due to fragmented inventory visibility, reactive ordering, and lack of predictive expiry planning.

MedPulse 3D demonstrates the complete AI decision-making workflow using deterministic 30-day FEFO (First-Expired, First-Out) inventory simulation and simulated supply-chain data—no backend or physical intervention required.

---

## 2. Core Features

1. **Interactive 3D Facility Network Twin (`Three.js` + WebGL)**
   - Three distinct 3D hospital/depot campuses (**Facility A — Metro General**, **Facility B — Northside Clinic**, **Facility C — Harbor Community**) with `OrbitControls`, click-to-focus camera tweening, **Twin View / Layer View**, and **Fullscreen 3D** mode.
   - Nine translucent 3D medicine silos (**Medicine X**, **Medicine Y**, **Medicine Z** per facility) that dynamically scale with inventory, pulse red on critical stockout risk (`<= 5 days`), spin amber expiry halos when batches risk expiring unused, and emit 3D cargo pod animations with arrival shockwaves when transfers are dispatched.
2. **Predictive Stockout Intelligence**
   - 30-day FEFO depletion forecast comparing **Status Quo** vs. **With AI Plan** trajectories, 14-day historical consumption spark bars, supplier lead-time thresholds, and a per-facility **Demand Surge What-If** slider (`-30%` to `+100%`).
3. **Medicine Expiry Intelligence**
   - Batch-level shelf-life analyzer comparing remaining expiry days against local consumption velocity to quantify exact units and capital at risk of avoidable wastage, with editable expiry horizons and 1-click transfer matching.
4. **Smart Resource Redistribution**
   - Fair-share, anti-oscillation redistribution engine matching surplus/expiring donors to deficit facilities while validating:
     - **Donor Safety Buffer** (adjustable floor, default `14 days`)
     - **FEFO Shelf-Life Fit** (transit time + recipient burn window)
     - **Cold-Chain & Corridor Integrity** (with simulated route blockages)
   - Includes a **Manual Transfer Builder**, **Dispatched Transfer Ledger**, and copyable **Authorised Transfer Order Manifests**.
5. **Intelligent Procurement Planning**
   - Computes dynamic **Reorder Points (ROP)**, target inventory levels, and purchase order quantities, with a toggle comparing spend **with vs. without** intra-network redistribution and a supplier **Lead-Time Shock** slider.
6. **AI Decision Intelligence & Copilot**
   - Causal natural-language diagnosis explaining *why* shortages arise, *which* batches risk wastage, a **30-Day Do Nothing vs. AI Plan** comparison, and an interactive **AI Supply Copilot** grounded in live network state.

---

## 3. Realistic 3×3 Example Preloaded

| Medicine | Facility A | Facility B | Facility C |
| :--- | :---: | :---: | :---: |
| **Medicine X** *(Ceftriaxone 1g IV)* | `5 units` *(4.0d runway)* | `100 units` *(18u expiring unused)* | `20 units` *(13.3d)* |
| **Medicine Y** *(Insulin Glargine 2–8°C)* | `80 units` *(10u expiring unused)* | `10 units` *(4.0d runway)* | `15 units` *(7.5d)* |
| **Medicine Z** *(Epinephrine 1mg/mL)* | `20 units` *(10.0d)* | `15 units` *(5.0d runway)* | `120 units` *(15u expiring unused)* |

### Quick Demo Walkthrough
1. Open **[https://medpulse-3d.netlify.app](https://medpulse-3d.netlify.app)** and press **Play Sim** to observe **Facility A** run out of **Medicine X** on Day 4 while **Facility B** loses unused units to expiry.
2. Press **Reset**, open **3. Transfers**, and click **Authorise & Dispatch All** to launch 3D cargo pods across corridors—preventing all short-term stockouts and eliminating `100%` of predicted expiry wastage.
3. Switch presets (**Seasonal Respiratory Surge** or **Supplier Delay Crisis**) or edit any stock/burn/expiry cell directly to test live re-optimization.

---

## 4. Tech Stack

- **Frontend:** React 19, TypeScript, Vite 6
- **3D Rendering:** Three.js (`OrbitControls`, `ACESFilmicToneMapping`, `CatmullRomCurve3`, raycasting)
- **Icons:** Lucide React

---

## 5. Run Locally

```bash
git clone https://github.com/dhodhalabhuvan27-alt/medpulse-3d.git
cd medpulse-3d
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

---

## 6. Deployment (Netlify)

Configured via [`netlify.toml`](./netlify.toml) (`npm run build` → `dist/` with SPA history fallback) and published publicly at **[https://medpulse-3d.netlify.app](https://medpulse-3d.netlify.app)**.

---

## License

Licensed under the [MIT License](./LICENSE).
