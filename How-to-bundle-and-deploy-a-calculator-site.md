You want to add a SNAP Benefit Calculator to your own website -- here's how. (If the Calculator is for a state not currently covered by this project, you'll need to add a state to the SNAP prescreener first. This guide assumes that you have a version of the calculator for your state working, tested, and QA'ed.)

Steps:

## 1. Update the page HTML for production

Each state has it's own HTML page within the `prescreeners` folder. If you look at [prescreeners/va.html](https://github.com/18F/snap-js-prescreener-prototypes/blob/main/prescreeners/va.html), you will see HTML elements marked with `"FOR A PROD SITE"` code comments. Each `"FOR A PROD SITE"` code comment has an instruction for what to do before deploying: 

1. Remove the 'noindex' tag so search engines can crawl the site.
2. Remove the 'demonstration website only' language.
3. Replace {{HOTLINE NUMBER}} with a real SNAP assistance hotline number users can call. (In two locations.)

## 2.  