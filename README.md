# Maze_Mini_Project

<p align="center">
  <img src="images/maze_logo.png" alt="Maze Logo" width="260">
</p>

New Year Message Maze (2027)
A retro-styled, multi-page HTML/CSS/JS web maze built as a New Year surprise for friends. Navigate through 10 distinct rooms, choose wisely between two buttons in every room, memorize the path, and unlock the final Happy New Year 2027 celebration page.
---
Live Preview & How It Works
Start at `index.html` and read the quick rules (or visit `htp.html` for the dedicated How to Play page).
Click Start to enter Room 1 (`p1.html`).
In each room (`p1.html` – `p10.html`), choose between Option 1 (`opt1.png`) and Option 2 (`opt2.png`):
One button moves you forward to the next room.
The other button sends you to the return/reset page (`rtn_page.html`) so you have to try again and memorize the path.
Make it through all 10 rooms to unlock `surprise.html`, complete with confetti, a New Year 2027 note for friends, social links, and a Save this moment keepsake download button.
---
Features
10 Unique Rooms (`p1`–`p10`): Each room has its own dedicated stylesheet, custom button sprites (`opt1.png`, `opt2.png`), and matching room cursor (`cursor_p1.svg`–`cursor_p10.svg`).
Custom Cursors: Pixel-style sparkle pointers, star maze icon, letter-A cursor, and per-room arrow cursors.
Retro Visual Identity: Geometric grid backgrounds, custom Google Fonts (`Silkscreen`, `Kumar One`, `Dekko`, `Federant`, `Paprika`), responsive navbar with mobile hamburger menu, and cohesive footer.
Author Page (`auth.html`): Dedicated "About the Author" page featuring a custom pixel portrait (`image_of_azeem.png`).
Celebratory Finale (`surprise.html`): Confetti animation, a warm/reflective New Year 2027 message, GitHub/LinkedIn links, and a downloadable keepsake button.
Pure Frontend: Built with vanilla HTML, CSS, and lightweight JavaScript—no frameworks or build tools required.
---
Project Structure
```text
├── cursors/
│   ├── p_cursors/
│   │   ├── cursor_p1.svg ... cursor_p10.svg   # Unique cursor per maze room
│   ├── letter-a.svg
│   ├── sparkle_pointer.svg
│   ├── sparkle_pointer2.svg
│   └── star_maze.svg
│
├── images/
│   ├── auth/
│   │   └── image_of_azeem.png                 # Author portrait
│   ├── p1/ ... p10/
│   │   ├── opt1.png                           # Option 1 button sprite
│   │   ├── opt2.png                           # Option 2 button sprite
│   │   └── (p2/stk_star.png)                  # Extra room asset
│   ├── icon.png                               # Browser favicon
│   ├── maze_logo.png                          # Centered navbar logo
│   ├── menu.svg                               # Mobile hamburger icon
│   └── start_btn.png                          # Landing page Start button
│
├── index.html & style.css                     # Main landing page
├── auth.html & auth.css                       # Author page
├── htp.html & htp.css                         # How to Play page
├── p1.html ... p10.html                       # Maze rooms 1–10
├── p1.css ... p10.css                         # Styles per room
├── rtn_page.html & rtn_page.css               # Wrong-choice / return page
└── surprise.html & surprise.css               # Final New Year 2027 surprise page
```
---

<p align="center">
  <img src="images/pages_path.png" alt="pages path" width="260">
</p>
---
Tech Stack
HTML5 — Semantic multi-page architecture
CSS3 — CSS Grid, Flexbox, layered gradient grid backgrounds, custom cursors, responsive media queries, and animations
JavaScript — Mobile hamburger menu toggle and confetti effect on the finale page
Google Fonts — `Silkscreen`, `Kumar One`, `Dekko`, `Federant`, `Paprika`
---
Running Locally
No installation or build step is needed:
Clone or download this repository:
```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
Open `index.html` in any modern web browser.
---
Customization Checklist
If you fork or deploy this project on GitHub Pages, double-check:
GitHub Link: Update the empty `href=""` on the GitHub button inside `surprise.html` with your repository URL.
Download Asset: Replace `/images/photo.jpg` and `download="my-photo.jpg"` on the Save button in `surprise.html` with your actual keepsake image path.
File Paths: Use relative paths (e.g. `images/...` instead of `/images/...`) if hosting inside a GitHub Pages subfolder.
---
Author
Azeem Ahamed  
Full-time Graphic Designer · Full-Stack Web Development Student  
Made with ❤︎ in Finland
LinkedIn: Azeem Ahamed Rilwan
Project: © 2026 Maze Surprise. All rights reserved.
