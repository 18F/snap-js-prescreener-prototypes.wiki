Creating a calculator for your own state or territory has three steps:

1. Add a new state or territory to the SNAP eligibility API prototype
2. Create an HTML page for the calculator
3. Deploy as a static site 

## 1. Add a new state or territory to the SNAP eligibility API prototype

First, we need to add the SNAP rules for the new state or territory to the API that powers the calculators. 

Follow the instructions in the SNAP API documentation: [How to add a new state or territory](https://github.com/18F/snap-js-api-prototype/wiki/How-to-add-a-new-state-or-territory).

Once the API contains the configuration for the new state or territory, run `npm build` to bundle up the API as minified, browser-ready Javascript. Create a PR into this project that updates the `api.js` file to the latest version. 

When `api.js` is merged in, you're ready to turn to the HTML form for your state, which will use the SNAP logic in `api.js`. 

## 2. Create an HTML page for the calculator

The HTML page for each calculator contains a form with household input fields. Many of the fields will be the same between states and territories, but a few will be different. 

You can start by copying [va.html](https://github.com/18F/snap-js-prescreener-prototypes/blob/main/prescreeners/va.html) or [il.html](https://github.com/18F/snap-js-prescreener-prototypes/blob/main/prescreeners/il.html) and substituting in the name of the new state or territory. 

## 3. Deploy as a static site

See: [How to bundle and deploy a calculator site](https://github.com/18F/snap-js-prescreener-prototypes/wiki/How-to-bundle-and-deploy-a-calculator-site).
