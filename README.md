# HTML5 Canvas Particle Effect

A simple interactive particle animation built with HTML5 Canvas and vanilla JavaScript. Move your mouse or click to create colorful neon particles that connect and fade over time.

## Features

- Interactive particle generation on mouse movement and click
- Neon color palette (pink, cyan, purple, teal)
- Particles connect with lines when close together
- Smooth fade-out animation
- Responsive canvas that adapts to window size

## Getting Started

1. Open `index.html` in a web browser
2. Move your mouse around the canvas to create particles
3. Click to generate multiple particles at once

## Files

- `index.html` - Main HTML file
- `main.js` - Canvas particle animation logic
- `style.css` - Styling
- `app.js` - (empty)

## Technologies Used

- HTML5 Canvas API
- JavaScript ES6
- CSS3

## How It Works

The animation uses the `requestAnimationFrame` loop to continuously update and draw particles. Each particle:
- Spawns at the mouse position
- Moves in a random direction
- Gradually shrinks until removed
- Connects to nearby particles with colored lines
