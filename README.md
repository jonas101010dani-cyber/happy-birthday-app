# 🎂 Happy Birthday Selam — Immersive 3D Surprise Memoir 🌸

A breathtaking, highly interactive, and beautiful birthday surprise website dedicated to **Selam (ለሰላምዬ)**. Inspired by `realfinal.html`, this modern React & Tailwind CSS application elevates the original experience into a jaw-dropping **3D Virtual Memoir Book** featuring realistic leaf-turning physics, spatial sound synthesis, and touch-responsive particle stars.

---

## ✨ Immersive "Wow" Key Features

1. **Realistic 3D Double-Page Book spread Leaf System**: 
   - Uses genuine CSS 3D Transforms (`rotateY`, `perspective`, and `transform-style: preserve-3d`) to recreate the physical heft of opening a luxurious memoir.
   - Page coordinates turn together as left/right leaves around a central spine. 

2. **Procedural Web Audio "Music Box" Synth**:
   - Includes a custom browser oscillator bell-chime engine that procedurally synthesizes a ringing, high-fidelity cover of **"Happy Birthday"** out of the box—no external audio files required!

3. **Immersive Custom Media Interconnections**:
   - **Custom MP3 Player**: Directly upload your own favorite song/MP3 track. The procedural synthesizer automatically hands over control to play your custom file seamlessly!
   - **Cover Portrait Frame**: Upload a portrait of Selam. It updates in real-time inside a glowing, rotating gold orbit ring, and saves to browser local storage so it persists over subsequent visits.

4. **Magical Particle Confetti & Stars**:
   - **Click Sparks**: Clicking *anywhere* in the margins of the layout spawns mini cascades of gold stars, pink hearts, and glitter right under your cursor!
   - **Celebration Trigger**: Entering the portal blasts multi-angle professional canvas confetti streams.
   - **Secret Overlays**: Opening any of the 4 surprises card modules (Heart, Gift, Memories, and Wishes) opens a frosted royal gold scroll drawer with specific particle effects (Melting rose-pink hearts for letters, glowing stars for wishes).

5. **Aesthetic Typography & Layout**:
   - Elegant font pairings featuring **Playfair Display** (for displays), **Cormorant Garamond** (for romantic written texts), and **Cinzel Decorative** (for royal monogram headings).
   - Premium layout utilizing deep twilight gradients and rich metallic rose accents.

---

## 🛠️ File Structure

The workspace is organized into highly modular, clean TypeScript files to prevent token limits and promote maintainability:

```text
├── index.html                   # HTML entry point (Document metadata & elegant title)
├── package.json                 # Dependency list (Vite, React, Framer Motion, canvas-confetti)
├── src/
│   ├── App.tsx                  # Landing engine, local persistence state, and uploader syncs
│   ├── main.tsx                 # App react root entry point
│   ├── index.css                # Global Tailwind v4 style variables, custom font imports
│   ├── types.ts                 # Shared typed definitions and interfaces
│   └── components/
│       ├── Book3D.tsx           # Physical 3D dual-sided leaf turning book component
│       ├── SurpriseModal.tsx    # Frosted golden-parchment secret letter scroll drawer
│       ├── AmbientBackground.tsx # Rising procedural background glitter & rose petals
│       ├── ConfettiHelper.ts    # Custom canvas-confetti particle controllers
│       └── ProceduralAudio.ts   # Web Audio oscillator synthesizer & custom MP3 proxy
```

---

## 🚀 How to Run Locally

Get this beautiful birthday app running on your machine in seconds:

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Instructions
1. **Clone the Repository**:
   ```bash
   git clone <your-github-repo-url>
   cd <your-repo-folder>
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Start the Dev Server**:
   ```bash
   npm run dev
   ```

4. **Build for Production**:
   To bundle the app into a blazing-fast static single-page application inside the `dist/` folder:
   ```bash
   npm run build
   ```

---

### ❤️ Sincere Dedication For Selam
> *"ዛሬ ያንቺ ቀን ነው። ከአራት ዓመት ትውውቅ ባሻገር — ቤተሰብ። ምልጃዬና ትልቁ ምኞቴ ሁሉ ለአንቺ ነው።"*
