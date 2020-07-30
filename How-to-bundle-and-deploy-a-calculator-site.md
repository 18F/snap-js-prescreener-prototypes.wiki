You want to add a SNAP Benefit Calculator to your own website: here's how.

Note: If the Calculator is for a state not currently covered by this project, you'll need to add a state to the SNAP prescreener first. This guide assumes that you have a version of the calculator for your state working, tested, and QA'ed.

## 1. Update the page HTML for production

Each state has it's own HTML page within the `prescreeners` folder. If you look at [prescreeners/va.html](https://github.com/18F/snap-js-prescreener-prototypes/blob/main/prescreeners/va.html), you will see HTML elements marked with `"FOR A PROD SITE"` code comments. Each `"FOR A PROD SITE"` code comment has an instruction for what to do before deploying: 

1. Remove the 'noindex' tag so search engines can crawl the site.
2. Remove the 'demonstration website only' language.
3. Replace `{{HOTLINE NUMBER}}` with a real SNAP assistance hotline number users can call. (In two locations.)

## 2. Create a release 

Create a release that includes only the HTML, JS, and CSS needed to run the calculator site. This release can consist of:

1. The HTML page for your calculator
2. A `shared` folder containing CSS and JS assets

You can create this release by starting in the `/prescreeners` folder locally, and removing all files and folders besides your Benefit Calculator's HTML page and the `shared` folder. 

See the [VA-v0.0.1-alpha](https://github.com/18F/snap-js-prescreener-prototypes/releases/tag/VA-v0.0.1-alpha) release as an example. 

Verify that you have all the files necessary to run a calculator by opening the HTML file and testing it out -- it should work and look as expected. 

Bundle the HTML page and `shared` folder into one ZIP file and send to the person who manages your website. You can say:

> "Here is the HTML, CSS, and Javascript for the SNAP Benefit Calculator tool -- do we have the ability to add these to a page on our website?"

## 3. Communicate about the deployment

If a person or team other than yourself manages your website, you may want to ask questions about the following topics: 

+ **Analytics**: The calculator tool does not include any analytics code; your website team will need to add analytics manually. 