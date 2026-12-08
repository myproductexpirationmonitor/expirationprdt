Monitoring

A pink-themed expiration-monitoring PWA with Trebuchet MS typography. The app loads 50 demo products with matching real package photos on first launch. These are starter examples, not an inventory limit: users can continue adding as many products as needed.

An internet connection is required on the first launch to retrieve the 50 product records and their matching photos from Open Food Facts. Demo quantities and expiry dates are examples; replace them with actual inventory details.

When adding products, enter a product name and select “Find product by name and photo.” The lookup can find a product record even when no catalog photo exists; a missing photo does not prevent saving the product. The “Choose file” camera/gallery input remains available as an alternative. Product data is saved in this browser. Product photos from Open Food Facts link to their record for credit; its documentation states that product images use a Creative Commons Attribution-ShareAlike license: https://openfoodfacts.github.io/documentation/docs/Product-Opener/api/.

The service worker caches the app and product images as they load so they can be viewed offline after the first online visit. For GitHub Pages, upload the files to the repository root and enable Pages for the main branch/root. Installation requires HTTPS (or localhost).

The Python source remains the original standalone command-line version and is separate from the web app.
