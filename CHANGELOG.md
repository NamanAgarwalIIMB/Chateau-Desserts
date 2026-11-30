# Chateau Desserts V11 changelog

- Added horizontally swipeable/scrollable flavour galleries to Brownies and Cookies menu cards, with left/right controls. All available flavours are included; no longer limited to the first four.
- Added the missing `changeBoxSize()` handler. Changing to a box of 6 or 9 now rebuilds the exact number of piece selectors, preserves existing selections where possible, and recalculates totals.
- Improved GitHub image-upload configuration: accepts `GITHUB_OWNER` + `GITHUB_REPO`, or `GITHUB_REPOSITORY=owner/repository`; gives actionable setup errors; uses Netlify's `BRANCH` as a fallback if `GITHUB_BRANCH` is not set.
- Preserved the original V10 storefront styling and existing catalogue, cart, checkout, admin and Google Sheets workflows.


## V12
- Added admin-managed Best Seller flag and a public Best Sellers section. Featured products remain in their original menu category.
- Added a dynamic category dropdown in the customer navigation.
- Removed the public Standalone Items heading while keeping standalone products visible.
- Added broader Surat-focused SEO metadata and Bakery structured data.
- Preserved the existing Netlify image-only ignore rule for validation in the test branch.
