Creating a calculator for your own state or territory has four steps:

1. Add a new state or territory to the SNAP eligibility API prototype
2. Create an HTML page for the calculator'
3. Add next steps that households can take after receiving their results
4. Deploy as a static site 🚀 

## 1. Add a new state or territory to the SNAP eligibility API prototype

First, we need to add the SNAP rules for the new state or territory to the API that powers the calculators. 

Follow the instructions in the SNAP API documentation: [How to add a new state or territory](https://github.com/18F/snap-js-api-prototype/wiki/How-to-add-a-new-state-or-territory).

Once the API contains the configuration for the new state or territory, run `npm build` to bundle up the API as minified, browser-ready Javascript. Create a PR into this project that updates the `api.js` file to the latest version. 

When `api.js` is merged in, you're ready to turn to the HTML form for your state, which will use the SNAP logic in `api.js`. 

## 2. Create an HTML page for the calculator

The HTML page for each calculator contains a form with household input fields. Many of the fields will be the same between states and territories, but a few will be different. 

You can start by copying [va.html](https://github.com/18F/snap-js-prescreener-prototypes/blob/main/prescreeners/va.html) or [il.html](https://github.com/18F/snap-js-prescreener-prototypes/blob/main/prescreeners/il.html) and substituting in the name of the new state or territory. 

The below fields are the most likely to change on state-by-state basis. Consult with a state or local SNAP expert about rules in the new state or territory to determine which fields should change. 

* `Total resources`: Some states have a resource limit for SNAP eligibility; others do not. 
* `Utilities`: States and territories handle utilities differently. For example, the sample IL calculator HTML uses a dropdown, whereas the sample VA calculator uses a radio button.

If you find you need to add or edit an HTML form field, see [How to add or edit a new HTML form field](https://github.com/18F/snap-js-prescreener-prototypes/wiki/How-to-add-or-edit-a-new-HTML-form-field) for notes on areas of the project you may need to update, such as the integration tests.

## 3. Add next steps that households can take

The calculator uses a [form-controls.js](https://github.com/18F/snap-js-prescreener-prototypes/blob/main/prescreeners/form-controls.js) file to handle front-end interactions like validation, calling the API, and displaying next steps to users after they submit the form. 

The form controls file includes a `STATE_OPTIONS` object, which stores data on what next steps households can take after they receive their results. Add a new object with data for the new state or territory, working with a state or local hunger advocate or expert. 

## 4. Deploy as a static site

See: [How to bundle and deploy a calculator site](https://github.com/18F/snap-js-prescreener-prototypes/wiki/How-to-bundle-and-deploy-a-calculator-site).
