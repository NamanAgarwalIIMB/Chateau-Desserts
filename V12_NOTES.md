# Chateau Desserts V12

Built from the supplied V11 source.

## Changes
- Standalone products remain visible on the customer website; the public-facing “Standalone Items” heading is removed.
- Admin item form includes “Feature this item in Best Sellers”.
- Featured products appear in a Best Sellers section and remain in their normal category. For box-type flavours, the Best Sellers card takes the customer to the corresponding box builder.
- Customer navigation includes a category dropdown generated from active dessert types, plus a link to standalone products when present.
- Added Surat-focused page metadata and Bakery structured data.
- Preserved the V11 Netlify ignore rule unchanged.

## Google Sheets change
The Items tab gains a ninth column, `bestSeller`. Existing rows without a value are treated as not featured. The backend writes this field when an item is saved.

## Important deployment note
Test this package on the `theme-test` branch first. Do not overwrite the production branch. Preserve the existing GitHub `site/assets/products/` folder when copying files; this ZIP contains only the image assets that were present in the supplied V11 archive.

## SEO follow-up
The final production Netlify URL was not included with the source. Add the exact production URL to the canonical URL and sitemap once it is known, then verify the property in Google Search Console and submit the sitemap.
