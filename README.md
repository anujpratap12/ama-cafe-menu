# AMA Café — Interactive 3D Menu

An interactive 3D stand-up digital menu concept for **AMA Café (Rajpur Road, Dehradun)**, built as a single self-contained web application with **Three.js**, **GSAP**, and custom HTML5 Canvas textures.

🔗 **Live Demo:** [https://anujpratap12.github.io/ama-cafe-menu/](https://anujpratap12.github.io/ama-cafe-menu/)

## Highlights
- **3D Stand-Up Carousel:** Spin through five signature menu categories (**All-Day Breakfast**, **Small Plates**, **Pasta & Pizza**, **Platters & Burgers**, and **Bakery & Coffee**) with smooth GSAP camera and rotation animations.
- **Flippable Full-Category Menus:** Click any front card (or press `Space` / `Enter`) to flip it 180° and read the complete category menu styled after AMA Café's Rajpur Road 2026 typewriter-slab typography.
- **Live Café Ambience Backdrops:** Switch between three real AMA Café Dehradun interior scenes (**Espresso Counter**, **Bakery Hall**, and **Terracotta Dining Lounge**) or upload any custom backdrop photo on the fly.
- **Quick Menu & Order Basket:** Customize featured dishes, add items from the Quick Menu modal, and review an itemized receipt drawer with synthesized Web Audio UI feedback.

## Tech Stack
- **3D & Animation:** Three.js (`r128`), GSAP (`3.12`)
- **Typography & Rendering:** Dynamic high-DPI HTML5 Canvas textures, Roboto Slab & DM Sans
- **Architecture:** Zero-dependency static single-file deployment (`index.html`)

## Run Locally
Clone the repository and open `index.html` directly in any modern browser, or serve it locally:

```bash
git clone [https://github.com/anujpratap12/ama-cafe-menu.git](https://github.com/anujpratap12/ama-cafe-menu.git)
cd ama-cafe-menu
python3 -m http.server 8000
