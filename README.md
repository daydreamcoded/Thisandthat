# THIS & THAT — K-pop Edition

A static K-pop This-or-That game built for GitHub Pages.

- Opens directly into a matchup, without a landing-page menu.
- Groups, songs, and albums categories.
- Includes major 3rd-generation groups and 4th-/5th-generation acts.
- Orange-and-black editorial design.
- Responsive layout for phones and tablets.
- Immediate personal result after a choice.

## Community voting
Community percentages are not enabled. GitHub Pages hosts static files and cannot securely store shared votes by itself. Shared voting requires an external backend/database or third-party service, which this project intentionally does not use.

## Audio
The sound button plays original synthesized interface tones. Browser autoplay restrictions prevent forced playback, and copyrighted K-pop instrumentals are not included.

## Publish
Open Settings → Pages. Under Build and deployment, select Deploy from a branch, choose main and /(root), then Save. GitHub will show the live site URL on that page.

## Add matchup entries
Edit game-data.js and add entries to groups, songs, or albums. Each item uses {name, meta}.