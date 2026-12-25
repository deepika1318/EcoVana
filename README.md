# EcoVana – Sustainable Packaging Concept Website

## Folder structure
```
ecovana/
├── index.html      page structure
├── style.css       design (colours are variables at the top)
├── script.js       calculators, customiser, tabs, form
├── assets/
│   └── logo.svg    replace to change the logo
└── README.md
```

## Run on Windows with VS Code
1. Install VS Code from code.visualstudio.com and unzip/copy the `ecovana` folder.
2. VS Code → File → Open Folder → choose `ecovana`.
3. Easiest: double-click `index.html` to open in your browser.
4. Optional live reload: Extensions (Ctrl+Shift+X) → install "Live Server" → right-click `index.html` → Open with Live Server.

## Change the logo and images
- Logo: replace `assets/logo.svg` with your own file (keep the name, or edit the `<img src>` in `index.html` and the `href` in `script.js`).
- Bottle visuals (bamboo, bagasse and banana finishes) are drawn by the `bottle()` function and `FIN` table in `script.js`; the logo is also embedded inline in `index.html` so it never shows as broken. For photos, add files to `assets/` and swap the `bottle(...)` call inside the `#productGrid` template for `<img src="assets/yourfile.jpg" alt="...">`.
- Colours: edit the `:root` values at the top of `style.css`.

## Abstract
EcoVana is a concept website for a startup proposing paper-based drinking-water bottles made from agricultural waste (sugarcane bagasse, banana fibre, bamboo). It presents the idea, materials, process, cost and impact calculators, a bottle customiser and a roadmap. It is a proposal that needs laboratory validation, not a finished product.

## Objectives
- Present a credible plastic-alternative startup concept.
- Compare agricultural-waste materials honestly, with limitations.
- Let users estimate plastic avoided and business economics in ₹.
- Demonstrate branded customisation for hotels and events.
- Lay out a staged path from research to launch.

## Technology stack
HTML5, CSS3 (variables, grid, flexbox), vanilla JavaScript, inline SVG. No frameworks, APIs or database.

## Future scope
Material lab trials and certification, real product photography, a backend for the contact form and orders, quote generator, farmer-supplier portal, life-cycle assessment study, food-packaging range.

## Presenting to faculty
Open with the problem (single-use plastic and burned farm residue), then show the proposed fix and the process flowchart. Demonstrate both calculators live and the customiser. Be explicit that barrier performance, food safety, biodegradability claims and costs are unproven and are the focus of the testing phases. Position it as a feasibility concept with a clear validation roadmap.

## Navigation
Each menu item is its own page (hash routing: `#about`, `#products`, ...). Only the selected page is shown, the browser Back/Forward buttons work, and the logo returns to Home.

## Product images
- `assets/product-basic.jpg` and `assets/product-premium.jpg` are the Basic and Premium bottles cut out of the supplied reference image and placed on a neutral studio background. The Premium bottle (with its hang tag) is also the homepage image.
- `assets/bottle-basic.png` and `assets/bottle-premium.png` are the same bottles with transparent backgrounds. The Custom Branding preview draws on these (tint and label are added in the browser).
- `assets/product-food.jpg` (bowl, takeaway container and lid) is a 3D concept render made with the scripts in `tools/`.
- To use new photos, replace the files and keep the names. Product images are 4:5 portrait (about 1000×1250). If a replacement bottle has a different label area, adjust the `BOT` table at the top of the Custom Branding section in `script.js`.
- The bottle images were enlarged from a small reference image (the bottles were roughly 150×440 px), so they are softer than a real photo shoot. Real product photos will look sharper.
