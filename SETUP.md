# Setup

## Structure
    abhishekm000/
    ├── README.md
    ├── SETUP.md
    ├── assets/            (matrix, divider, globe, terminal SVGs)
    └── .github/workflows/ (snake, pacman, 3d, cards)

## Install
1. Create a PUBLIC repo named exactly `abhishekm000`.
2. Unzip, then from inside the folder:

       git init -b main
       git add .
       git commit -m "Add profile"
       git remote add origin https://github.com/abhishekm000/abhishekm000.git
       git push -u origin main

   If the repo already has a README, clone it first and copy these files in.
3. Settings > Actions > General: allow actions, and set Workflow permissions to "Read and write".
4. Actions tab: run Snake, Pacman, 3D contributions and Summary cards once each ("Run workflow"). Images stay broken until then.
5. Replace all `YOUR_...` and `[ADD ...]` text. Delete any tool you have not actually used.

No personal access token or secret is needed. Private contributions may not be counted.

## Customize
- Colors: edit the hex values in the image URLs and SVG files (39ff14 green, 00e5ff cyan, a371f7 purple).
- Typing text: edit `lines=` in the typing URL (`+` = space, `;` = next line).
- Terminal text: edit the `<text>` lines in assets/terminal.svg.
- Animation speed: change `dur` values in the SVGs.

## Troubleshooting
- Broken snake or Pac-Man: check the workflow succeeded and the output-snake / output-pacman branches exist.
- Broken 3D or cards: check the folders were committed to main.
- "Permission denied" or 403: redo step 3.
- Streak, activity graph or trophy not loading: these are free public services that can be rate limited or down. Reload later, or delete that line. The summary cards are the fallback because they live in your repo.
- Schedules stop after long inactivity: re-enable them in the Actions tab.

## Security
The workflows use third-party actions with write access to this repo, and some track a moving branch or tag.
For stronger safety, replace each `@v3`, `@main` etc. with a full commit SHA after reviewing it.
