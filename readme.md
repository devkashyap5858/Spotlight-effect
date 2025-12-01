# Spotlight Effect Project

A fun interactive project that creates a **spotlight effect** using **HTML, CSS, and JavaScript**.
The spotlight follows your mouse cursor in real-time, highlighting parts of the background image.

---

## Features

- Real-time **mouse-tracking spotlight**
- Smooth **radial gradient** effect
- **CSS custom properties** for dynamic positioning
- Fully interactive **DOM manipulation**
- Easy to customize: change spotlight size, colors, or background image

---

## What I Learned

- Using **CSS custom properties** (`--x`, `--y`) to dynamically control styles
- **Radial gradients** in CSS
- Updating CSS variables with JavaScript: `document.documentElement.style.setProperty()`
- **DOM events**: `mousemove` for interactive effects
- Combining CSS + JS to create dynamic UI effects

---

## 🛠 How It Works

1. CSS variables `--x` and `--y` store the mouse coordinates.
2. JavaScript listens to the `mousemove` event.
3. On every movement, JS updates the CSS variables.
4. Radial gradient uses these variables to create a moving spotlight over the background.

