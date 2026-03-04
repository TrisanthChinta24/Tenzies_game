## Tenzies 🎲

**Tenzies** is a simple dice game built with React and Vite. Roll the dice until all of them show the same number. You can "hold" individual dice to keep their current value between rolls.

### How to Play

- **Step 1**: Click **Roll** to roll all 10 dice(initially).
- **Step 2**: Click on any die to **hold** it (it will be highlighted).
- **Step 3**: Keep rolling until all dice are held and show the **same value**.

### Tech Stack

- **React** (functional components + hooks)
- **Vite** (build tool / dev server)
- **react-confetti** (win animation)
- **nanoid** (unique IDs for dice)

### Scripts

- **Install dependencies**: `npm install`
- **Start dev server**: `npm run dev`
- **Build for production**: `npm run build`
- **Preview production build**: `npm run preview`

### Project Structure (simplified)

- `src/App.jsx` – Main game logic and layout.
- `src/Die.jsx` – Single die component.
- `src/main.jsx` – React entry point.
- `src/index.css` – Global styles and layout.
