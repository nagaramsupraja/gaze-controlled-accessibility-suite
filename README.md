# Gaze Controlled Suite: Virtual Keyboard, Snake Game & Sentence Builder

A comprehensive suite of accessibility tools and games designed to be controlled entirely using **eye-gaze tracking** (via MediaPipe Face Mesh and webcam).

## 🚀 Live Demo
Deploy this project to Vercel to see it in action!

## 📂 Included Applications

### 1. Activities Center (Sentence Builder)
*   Learn and practice building sentences.
*   **Dynamic Sizing:** Word boxes scale based on the level (Level 1 has larger targets).
*   **Visual Feedback:** Shake animations and color changes for correct/incorrect selections.

### 2. Snake Game
*   Classic Snake game controlled by your gaze.
*   Eat food to grow and avoid hitting the walls or yourself.

### 3. Virtual Keyboard
*   A full-screen virtual keyboard for communication.
*   Type using dwell-time selection (staring at a key to click it).

## 🛠️ Technology Stack
*   **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
*   **Tracking:** MediaPipe Face Mesh & Camera Utils
*   **Deployment:** Optimized for Vercel

## 📦 Vercel Deployment Instructions

1.  **Clone this repository** (or your forked version).
2.  Install the Vercel CLI: `npm install -g vercel`.
3.  Run `vercel` in the project root.
4.  Follow the prompts to deploy.

## ⚙️ Configuration
*   **Dwell Time:** Default selection delay is set in `script.js` for each app.
*   **Sensitivity:** Adjust the `SENSITIVITY` constant in `script.js` to tune the eye-tracking responsiveness.

---
Created for **Neurogati** accessibility projects.
