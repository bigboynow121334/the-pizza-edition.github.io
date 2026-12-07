The Pizza Edition
A static browser-game portal featuring a large collection of embeddable HTML5 games, category pages, search, recommendations, and fullscreen playback.

Features
Hundreds of game pages organized into categories
Popular and newly added game sections
Responsive Bootstrap-based interface
Fullscreen game playback
Separate embedded game assets and metadata
DMCA information page
Category browsing for racing, sports, puzzle, action, multiplayer, and more
Technology
HTML5
CSS3
JavaScript
Bootstrap
jQuery
GitHub Pages
Repository Structure
Text
├── category/        # Game category pages
├── css/             # Stylesheets
├── go/              # Individual game pages
├── images/          # Shared images and backgrounds
├── js/              # Search, UI, analytics, and supporting scripts
├── tomb-of-the-mask/
├── dmca.html
└── index.html       # Main site page
Running Locally
Because this is a static site, no build process is required.

bash
git clone https://github.com/bigboynow121334/the-pizza-edition.github.io.git
cd the-pizza-edition.github.io
python3 -m http.server 8000
Then open http://localhost:8000.

Deployment
The repository is structured for deployment with GitHub Pages. Push changes to the configured Pages branch to publish the site.

Content Note
This repository contains third-party game pages and externally hosted resources. Verify ownership and distribution rights for every game and asset before redeploying or redistributing the site.
