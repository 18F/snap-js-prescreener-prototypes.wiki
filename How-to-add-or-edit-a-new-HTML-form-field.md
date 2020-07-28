You may need to add or edit fields in the HTML form for an existing state, or a new state. 

To make sure that form field interacts successfully with other components (test suite, API), here is a list of places you may want to check when you add or edit a form field.

1. **The JS API**: Take a look at [the SNAP JS API documentation](https://github.com/18F/snap-js-api-prototype/wiki/How-to-use-the-API-(the-docs!)). Does your field send a new input to the API? If so, you may need to update the API to accept the new input. If not, make sure the form field sends data in a way that matches the API spec.

2. **The JS test suite**: This project contains JS integration tests that verify form functionality end-to-end. You may need to add or update an integration test in the `test` directory. Additionally, you may need to add to `test/helpers.js`, which includes shortcut helper functions for filling out the form -- if you add a new form field, make sure it the integration tests can reach it by including it in `test/helpers.js`.

3. **The form controls JS**: The form controls Javascript (`prescreeners/form-controls.js`) includes code that gathers inputs from the form and sends them to the SNAP API to determine an estimated eligibility result. See `FORM_SUBMIT_FUNCS#sendData` in particular. This function gathers up data from select-one inputs, text inputs, and radio buttons and sends to the API. If your change introduces a new form field type -- like checkbox or select-multiple -- you'll have to handle it here.

🌟 Thank you for adding a new calculator form field to the project, or for updating an existing field! 🌟 