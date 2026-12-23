<img src="docs/banner.svg" alt="Calculator. A pocket calculator with no libraries at all." width="100%">

A pocket calculator for the browser, in plain HTML, CSS and JavaScript.

**[Try it](https://calculator-ten-lilac-72.vercel.app)**

It adds, subtracts, multiplies and divides, and works with decimals and percentages. **DEL** removes the last character and **C** clears everything.

## Run it

Open `Desktop/Calculator/index.html` in a browser. There's nothing to install.

| File | What it does |
|---|---|
| `index.html` | The display and the buttons |
| `style.css` | How it looks |
| `script.js` | What the buttons do |

The result comes from JavaScript's `eval`. That's fine for a small page that only runs in your own browser, but a parser would be the safer choice in a bigger project.
