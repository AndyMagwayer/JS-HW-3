# JS-HW-3

Source: [index.html](index.html).

## Keep page-load dialog initialization composable

The exercise assigns a single `window.onload` property in [script.js](script.js). Assigning that property again when embedding the exercise would replace the welcome/confirmation handler. Use an independent `load` event listener in a future integration, and test both initialization handlers on a fresh page rather than calling the modal exercise twice.
