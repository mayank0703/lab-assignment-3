# Web Dev I Lab Assignment 3 – Responsive Personal Portfolio Website (CSS Advanced)

**Student Name:** Mayank Bodwal  
**Program:** B.Tech CSE (AI/ML) – 1st Year, Semester 1, Section F  
**Roll Number:** 2601730239  

## Description
An upgraded, fully responsive one-page personal portfolio website built upon Lab 2 using modern CSS features: **Flexbox**, **CSS Grid**, **relative units** (`rem`, `%`, `vw`, `vh`, `clamp()`), **CSS keyframe animations**, **transitions/transforms**, and **mobile-first responsive media queries** (`min-width`).

## Folder Structure
```text
lab-assignment-3/
├── index.html
├── style.css
├── images/
│   └── profile.png
└── README.md
```

## Steps to View Responsive Behavior
1. Open `index.html` in a modern web browser (Chrome, Brave, Edge, or Firefox).
2. Press `F12` (or `Ctrl + Shift + I`) to open **Developer Tools**.
3. Click the **Toggle Device Toolbar** icon (`Ctrl + Shift + M`) to enter Responsive Design Mode.
4. Resize the viewport or switch between preset devices to inspect each breakpoint listed below.

## Breakpoints Tested
| Device Category | Viewport Width | Layout Behavior |
| :--- | :--- | :--- |
| **Desktop** | `> 960px` (`60rem`) | Two-column Flexbox hero (intro left, avatar right); 3-column CSS Grid for Skills and Projects. |
| **Tablet** | `769px – 960px` (`48rem – 60rem`) | 2-column CSS Grid for Skills and Projects; balanced spacing and typography scaling. |
| **Mobile** | `<= 768px` (`48rem`) | Centered stacked header; Hero stacks intro text above profile avatar; Skills and Projects collapse to 1 column. |
| **Small Mobile** | `<= 480px` (`30rem`) | Compact card padding and resized floating `"Back to Top"` button for small viewports. |

## CSS Features Implemented
- **Flexbox:** Header bar, Hero layout, CTA button row, and Footer alignment.
- **CSS Grid:** Responsive Skills cards and Project cards.
- **Animations:** `@keyframes colorShift` on the main developer title, `@keyframes fadeInUp` on load, and `@keyframes floatAvatar` on the hero avatar.
- **Hover Effects:** Smooth `transition` and `transform` (`translateY`, `scale`) on navigation links, buttons, skill cards, and project cards.
