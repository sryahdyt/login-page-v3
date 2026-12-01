# Atelier — Member Entry

> An auth landing page with a **card deck / folio** concept — Sign In & Create Account stacked in one deck of cards that can be dragged, shuffled, and has a parallax effect.


![HTML](https://img.shields.io/badge/HTML-5-orange)
![CSS](https://img.shields.io/badge/CSS-3-blue)
![JS](https://img.shields.io/badge/JS-Vanilla-yellow)
![License](https://img.shields.io/badge/License-MIT-green)
---

## ✨ Key Features

### 1. Card Deck / Folio System
- 2 cards in 1 deck: **Folio I (Sign In)** & **Folio II (Create Account)**
- The back card is always slightly visible (offset + rotate + scale) so it feels like a real stack of paper
- A third **Ghost Card** sits behind as a paper layer / shadow
- **Deck Shadow** radial blur under the deck for depth

### 2. Shuffle Animation
- Card switch uses a 3-phase transition:
    1.  **Lift (0-19%)** - Front card lifts up (`translateZ + scale`)
    2.  **Arc / Shuffle (19-79%)** - Card curves to the side + `rotateY` + `rotateZ` like shuffling real cards
    3.  **Settle (79-100%)** - New card lands with a subtle bounce
- Total duration: `580ms` with `easeInOut` easing
- Automatic `z-index swap` in the middle of the animation (at 50%) to avoid depth glitches
- Supports `prefers-reduced-motion` - if the user has reduced motion enabled, animation is disabled and it switches instantly

### 3. Drag to Shuffle (Gesture)
- **Drag horizontally** on the front card to shuffle manually
- Smart threshold:
    - `> 80px` or `velocity > 0.45` = shuffle to the other card
    - Below that = **spring back** to the original position (240ms, easeOut)
- Vertical drag is ignored so it doesn't conflict with scrolling on mobile
- Uses `Pointer Events` + `setPointerCapture`, so it works with mouse, touch, & pen
- Drag is only active on the front card, and disabled when clicking `input / button / label`

### 4. Parallax Effect
- Front card, back card, & ghost card move in opposite directions following the mouse cursor
- Only active on `pointer: fine` (mouse / pen), auto-disabled on touch
- Uses `0.08` lerp for smooth movement, not stiff
- Auto resets when mouse leaves the window / window blur

### 5. Form Validation (Real-time)
- Validation without `alert`, errors appear below the field:
    - **Full Name:** cannot be empty
    - **Email:** must match `name@domain.com` format (regex `^[^\s@]+@[^\s@]+\.[^\s@]+$`)
    - **Sign In Password:** cannot be empty
    - **Sign Up Password:** minimum 8 characters
    - **Confirm Password:** must exactly match the password
- Error fields get special styling: red border + light pink background + `aria-invalid="true"`
- Error clears immediately when the user types again
- If something is wrong, auto-focus goes to the first invalid field

### 6. Password Visibility Toggle
- Eye button inside the password input
- Icon changes: `eye-open` <-> `eye-closed` (with slash)
- `aria-pressed` & `aria-label` change: "Show password" / "Hide password"
- Available on 3 fields: Sign In Password, Sign Up Password, Confirm Password

### 7. Auth Flow (Simulation)
- **Sign In:** After validation passes, button becomes `Signing in…` (disabled + `aria-busy`), after 400ms shows `Signed in as {email}.`
- **Sign Up:** Same flow, shows `Welcome, {name}. Your account is ready.`
- **Forgot Password:** If email is valid -> `Password reset instructions sent to {email}.` If not valid -> asks to fill email first + focuses the email input
- **Remember Me:** Custom checkbox with scale check animation
- **OAuth:** Google & GitHub buttons (UI only, not connected to backend yet)

### 8. Multiple Navigation
- Switch cards in 4 ways:
    1.  Click the **Folio Pill** below (Sign In / Create Account)
    2.  Click the **Link** inside the form ("Create account" / "Sign in")
    3.  Click the **Veil** of the back card (semi-transparent area)
    4.  **Drag** the front card
- Active pill gets red background + `aria-pressed="true"`

### 9. Accessibility (A11y)
- `aria-label`, `aria-describedby`, `aria-live="polite"` on all errors & status messages
- Back card uses `inert` so it can't be tabbed / filled
- Back card veil is a real `<button>`, keyboard accessible (Tab + Enter)
- `focus-visible` outline on all buttons, links, & checkboxes
- Focus automatically moves to the first input of the newly active card after shuffle
- All errors are announced to screen readers via `role="status"`

### 10. Responsive & Theming
- **Desktop:** Deck `440px`, min-height `700px`
- **Mobile (<=480px):** Deck `680px`, smaller padding, tighter back card offset
- **Design Tokens in `:root`:** All colors in one place (`--desk`, `--card-front`, `--accent`, `--gold`, etc.) so theming is easy
- Fonts: **Fraunces** (Serif Heading) + **DM Sans** (Body)
- Colors: Desk Brown `#2E1A05`, Peach `#FFE5DE`, Cream `#FFF5E1`, Atelier Red `#A52E36`, Gold `#A66B2E`

---
## 📄 License

© 2026 Surya Hidayanto. All Rights Reserved.

This project is for **viewing and portfolio purposes only**.

You may NOT:
- Copy, clone, or redistribute this code
- Modify or create derivative works
- Use this code for personal or commercial projects
- Use this code for training AI / datasets

Without prior written permission from the author.

For permission requests, contact: sryahdyt@atelier.co

---

**Made with ❤️ by Surya - Atelier Project**

## 📁 File Structure

```bash
atelier-member-entry/
├── index.html      # All code (HTML + CSS + JS) in 1 file
├── README.md       # This file
