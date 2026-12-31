# JS-HW-3

Source: [index.html](index.html).

## Keep welcome dialogs optional when embedding

The load handler in [script.js](script.js) calls `alert()` and `confirm()` synchronously before doing anything else. A portfolio iframe can restrict modal dialogs, so this exercise should not be used as the only entry point to a larger page. If embedding the example, offer a deliberate Start control and test that surrounding page content remains usable even when dialogs are blocked.
