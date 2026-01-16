# iOS-style Toggle Switches (Pure HTML & CSS)

## Short Overview

This project demonstrates how to build modern, animated iOS-style toggle switches using **only HTML and CSS**, without any JavaScript. It focuses on clean structure, reusable components, smooth animations, and modern UI effects such as **glassmorphism**, **gradient motion**, and **CSS-driven state management**.

---

## Table of Contents

* Overview
* Project Structure
* How the Toggle Works (Step by Step)
* What This Project Demonstrates
* Technologies Used
* How to Run the Project

---

## Overview

This project contains three visually different toggle switch variants inspired by iOS design principles:

1. **Smooth Gradient Toggle**
2. **Glow + Glass Toggle**
3. **Liquid Glass Toggle**

All variants share the same HTML structure and logic. Only CSS changes their appearance and behavior.

The goal of the project is to show beginners how interactive UI components can be created with semantic HTML and advanced CSS techniques.

---

## Project Structure

```
project/
│
├── index.html   # Page structure and toggle markup
├── style.css    # All styles, animations, and effects
```

There is no JavaScript in this project. The toggle logic is fully controlled by CSS.

---

## How the Toggle Works (Step by Step)

### 1. HTML Structure

Each toggle is built using the following structure:

* `<label>` — wraps the entire toggle and makes it clickable
* `<input type="checkbox">` — stores the toggle state (on/off)
* `<span class="slider">` — the visual part of the switch

Because the checkbox is inside a label, clicking anywhere on the toggle changes its state.

---

### 2. Hiding the Native Checkbox

The default checkbox is hidden using CSS:

* `display: none;`

This allows us to fully customize the appearance while keeping the native checkbox behavior.

---

### 3. CSS State Control (`:checked`)

The key selector used throughout the project is:

```
input:checked + .slider
```

This means:

* If the checkbox is checked
* Apply styles to the adjacent `.slider` element

This is how color changes, animations, and knob movement are triggered — without JavaScript.

---

### 4. Slider Base

The `.slider` element forms the track of the toggle:

* Rounded shape using `border-radius`
* Gradient background
* Glass effect using `backdrop-filter`
* Animated gradient movement

CSS variables are used to control colors dynamically.

---

### 5. Knob and Effects (`::before` and `::after`)

The toggle uses pseudo-elements:

* `::before` — the circular knob that slides left and right
* `::after` — a blurred color layer that appears when the toggle is on

These elements are animated using `transform`, `opacity`, and custom easing functions.

---

### 6. Variants

Each toggle variant is defined by an additional class:

* `.ios-basic`
* `.ios-glow`
* `.ios-liquid`

All variants reuse the same markup but apply different:

* Color schemes
* Shadows and glow
* Animation intensity

This approach keeps the code modular and scalable.

---

## What This Project Demonstrates

* How to build interactive UI components **without JavaScript**
* Using semantic HTML for accessibility and structure
* Leveraging `:checked` and sibling selectors for state management
* Creating reusable components with shared markup
* Using CSS variables for smooth color transitions
* Implementing glassmorphism with `backdrop-filter`
* Animating gradients and transforms for modern UI effects
* Structuring CSS for scalability and readability

---

## Technologies Used

* HTML5
* CSS3 (Flexbox, Pseudo-elements, Animations, Variables)

No external libraries or frameworks are required.

---

## How to Run the Project

1. Download or clone the repository
2. Open `index.html` in any modern browser
3. Click on the toggles to see the animations

---

## Learning Purpose

This project is intended for beginners who want to understand how modern UI components work under the hood, as well as for developers who want a clean reference for CSS-only toggle switches.

Feel free to modify, extend, or reuse this code in your own projects.

---

## License
Free to use for both educational and commercial projects.

---

## Author
Tony Sapp

Frontend / UI Developer

If you are reading this README — the code is already doing its job