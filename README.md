# Lotus Portfolio

Sample author persona — Mira Santos. Illustrative data and AI-assisted demos only. Replace all sample details, profile artwork, email, social destinations and work with your own before submission. Lotus background generated with OpenAI.

## Local Preview

Serve this directory with `python3 -m http.server 3000`, then visit
<http://localhost:3000/>.

HTML5, responsive CSS Grid and Flexbox, and vanilla JavaScript power the menu,
active section highlighting, project filters, email copying, and smooth
navigation.

## Portfolio Data

The script fetches `data/portfolio.json`, checks the response, and renders each
array into semantic sections. Duplicate a project object, change its title,
save, and reload to test. Use trusted data only.

GitHub repository and live Pages links pending. Publish these files at the root of main, enable Pages from main (root), then record both URLs here and capture desktop and mobile screenshots.

## Creative Work
The homepage navigation links to `creative.html`. To add a piece, save an approved
image under `images/` and add an object to the `creativeWork.artwork` or
`creativeWork.cosplay` array in `data/portfolio.json` with `title`, relative
`image` path, and descriptive `alt` text. Use `caption` for the medium,
character, or details of the work, and `credit` for photographer or collaborator
credit when applicable. Empty collections show a coming-soon note.
