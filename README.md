# Primality Testing Educational Dashboard

An interactive dashboard designed for CS648 Randomised Algorithms. The platform visualizes complex primality testing algorithms, highlighting mathematical edge cases and proofs.

## Features

*   **The Fermat Liar Map (Density and Deception):**
    An interactive scatter plot visualizing the distribution of Fermat liars. Features rich hover tooltips detailing precise liar densities and elegantly highlights **Carmichael numbers** to visually demonstrate their 100% deception density against the Fermat primality test.
*   **Miller-Rabin Deconstructor (The Square Root Trap):**
    A step-by-step mathematical decomposition of the Miller-Rabin test sequence ($n-1 = 2^s \cdot d$). By exposing sequence iterations and non-trivial square roots of 1, it illustrates exactly how the Miller-Rabin test mathematically outsmarts Fermat liars.

## Tech Stack

This project is built natively for absolute maximum performance and zero-headache portability:

*   **HTML5 & Vanilla JS:** Zero frameworks, zero Node.js setups, and zero dependencies required.
*   **Native BigInt Logic:** All modular exponentiation and large integer math runs securely in JavaScript's `BigInt` to guarantee precision without 64-bit float losses.
*   **HTML5 Canvas:** Generates high-density scatter plots natively, cleanly rendering tens of thousands of coordinate calculations in milliseconds.
*   **Vanilla CSS:** Features modern algorithmic glows, a pristine adademic dark mode, and sleek glassmorphism panels.

## Running Locally

Because there are no dependencies or build configurations, no development server is needed!

1. Clone or download this repository.
2. Double-click `index.html` to open it locally right in your web browser.


