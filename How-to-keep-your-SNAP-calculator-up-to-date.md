Most of the annual updates to SNAP limits, allotments, and deductions will need to take place on the SNAP API side, rather than the calculator tool. 

See **["How to update SNAP rules annually"](https://github.com/18F/snap-js-api-prototype/wiki/How-to-update-SNAP-rules-annually)** in the API documentation.

For a SNAP calculator site, the two steps in applying an annual update should involve: 

+ Using a new `api.js` file with the latest data.
+ Using a new `form-controls.bundle.js` file that increments the `targetYear` to ask for the latest data. 