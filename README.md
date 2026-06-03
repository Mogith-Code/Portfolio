# Interactive 3D Cube Portfolio

A visually stunning, high-performance personal portfolio website built with semantic HTML5, modern CSS3 (featuring 3D transforms), and vanilla JavaScript. The application represents sections as the faces of a virtual 3D cube, offering users a unique and engaging spatial navigation experience.

---

## 🚀 Key Features

* **3D Cube Rotation Navigation:** Utilizes advanced CSS 3D Transforms (`preserve-3d`, custom perspective origins, and Y-axis rotation transitions) to slide/rotate the interface seamlessly between sections (Home, About, Resume, Portfolio, Contact).
* **Dynamic Typing Effects:** Integrates [Typed.js](https://github.com/mattboldt/typed.js/) to deliver clean, modern typing animations on the landing page header.
* **Asynchronous Tab Panel States:** Vanilla JavaScript DOM event listeners manage sub-tab switches (Experience, Skills, Education, Work, Service) efficiently by toggling class tokens (`active`) and updating display grids asynchronously.
* **Modern CSS Styling:** Employs CSS Variables (custom properties) for theming, smooth transition micro-animations, linear/radial gradient overlays, glow shadows (`box-shadow`), and customized WebKit scrollbars.
* **Vector Iconography:** Styled using [Boxicons](https://boxicons.com/) via CDN to ensure crisp, scalable vector graphics across all screen resolutions.
* **Responsive Layout & Media Breakpoints:** Fully optimized across different viewport widths using relative sizing (`rem`, `vw`) and strategic `@media` queries for seamless desktop and mobile rendering.

---

## 🛠️ Technical Stack

* **Structure:** HTML5 (Semantic elements)
* **Styling & Layout:** CSS3 (Flexbox, CSS Grid, 3D Transforms, Custom Variables)
* **Logic & DOM Manipulation:** Vanilla JavaScript (ES6+)
* **Third-Party Libraries:** Typed.js (CDN-delivered typing animation)
* **Icon Set:** Boxicons

---

## 📁 Project Structure

```text
├── Images/               # Local asset folder for design elements and user visuals
│   ├── img1.png          # Avatar for the Home section
│   ├── img2.png          # Profile picture for the About section
│   └── img3.png          # Cover image for the Calculator project
├── index.html            # Core entry point defining the DOM hierarchy and CDN connections
├── index.js              # Script coordinating navigation, tab switches, and custom animations
├── style.css             # Main stylesheet configuring layout, theming, and 3D space parameters
├── resume.pdf            # PDF copy of the curriculum vitae (available for direct download)
└── README.md             # Technical overview and documentation (this file)
```

---

## ⚙️ Core Architecture & Technical Highlights

### 1. CSS 3D Spatial Environment
The navigation rotation relies on setting up a 3D perspective field on the container, enabling three-dimensional transform rendering on its children:
```css
.container {
    perspective: 1500px;
    perspective-origin: 50%;
}

.box {
    transform-style: preserve-3d;
    transform-origin: 50% 50% -50vw;
    transition: 2s; /* Governs the smooth rotation transition speed */
}
```
Each individual section is positioned in the 3D space by translating and rotating it along the Z and Y axes:
```css
.section.about {
    transform: translateX(50vw) translateZ(-50vw) rotateY(90deg);
}
.section.resume {
    transform: translateZ(-100vw) rotateY(-180deg);
}
```

### 2. State-Driven Rotation Handling
When a user interacts with the navigation bar, JavaScript updates the active classes and applies a dynamically calculated rotation to the parent cube (`.box`):
```javascript
navs.forEach((nav, idx) => {
    nav.addEventListener('click', () => {
        // Rotates the cube on Y-axis by intervals of -90deg based on index
        cube.style.transform = `rotateY(${idx * -90}deg)`;
        
        // Updates active states in DOM
        document.querySelector('.section.active').classList.remove('active');
        sections[idx].classList.add('active');
    });
});
```

---

## 📦 Local Setup & Deployment

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Mogith-Code/Portfolio.git
   cd Portfolio
   ```

2. **Run Locally:**
   Since the project consists of static files (HTML, CSS, JS), you can open it directly in a web browser:
   * Double-click `index.html` to open in your default web browser, OR
   * Use an extension like **Live Server** in VS Code to host it on a local development server (`http://127.0.0.1:5500`).

---

## 👤 Author

* **Mogith Chandrakumar**
* Undergraduate Software Engineer - Sabaragamuwa University of Sri Lanka
* [LinkedIn](https://www.linkedin.com/in/mogith-chandrakumar) | [GitHub](https://github.com/Mogith-Chandrakumar)
