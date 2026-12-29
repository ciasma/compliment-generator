# Compliment & Joke Card Generator ✨😂

A cheerful, responsive web application built with vanilla HTML, CSS, and JavaScript. Designed like a playing card, it delivers a daily dose of positivity with **100 unique compliments** and **50 family-friendly jokes**—complete with animated delayed punchlines and celebratory sparkle bursts.

## Features

- **Playing-Card Layout**: Fixed `2.5 : 3.5` aspect ratio (`320px × 448px` on desktop, scaling cleanly to `290px × 406px` on smaller screens) so the card never jumps or resizes.
- **100 Unique Compliments**: A mix of warm encouragement and lighthearted, family-friendly humor. Tracks seen items so none repeat until you've cycled through all 100.
- **50 Family-Friendly Jokes**: Displays the setup immediately and animates in the punchline after a **2-second** delay.
- **Visual Polish & Animations**:
  - Animated pastel gradient background with drifting blurred blobs and floating emojis.
  - Glassmorphic card styling with a decorative top gradient accent bar.
  - Dynamic emoji badge and celebratory sparkle-burst particles on every click.
  - Live counter tracking how many compliments or jokes you've drawn.
- **GitHub Pages Ready**: Single self-contained `index.html` file with a relative favicon path (`./favicon.png`).

## Tech Stack

- **HTML5**
- **CSS3** (Flexbox, CSS Variables, Keyframe Animations, Backdrop Filter)
- **Vanilla JavaScript** (ES6+)
- **Google Fonts**: [Nunito](https://fonts.google.com/specimen/Nunito) & [Lato](https://fonts.google.com/specimen/Lato)

## Project Structure

```text
├── index.html      # Complete self-contained application (HTML, CSS & JS)
├── favicon.png     # Project favicon (optional, referenced relatively)
└── README.md       # Project documentation