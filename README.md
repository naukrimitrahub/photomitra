# PhotoMitra

Free English/Hindi image utilities. Live: https://photomitra.netlify.app/

## Tools
Compress (quality or target KB), exam photo/signature resizer (exact pixels and KB), batch resize, batch JPG/PNG/WebP conversion, draggable crop, rotate/flip and text watermark.

## Privacy and zero-cost architecture
All image processing runs on the visitor's device using Canvas and vanilla JavaScript. No backend, API keys, paid dependencies, image uploads, analytics or accounts. Native ZIP generation uses stored entries and CRC32, with no external library. The language preference alone uses localStorage. Hosting remains subject to the Netlify free-tier limits.

## Deployment
Netlify project photomitra on team kunalkolte24 is connected to this repository's main branch. No build command. Publish directory: .

## Editing
Each tool has its own HTML page. Shared presentation is in style.css and browser logic is in app.js. Maintain English/Hindi labels together. sitemap.txt lists all public pages. Contact details are a placeholder.

## Exam requirements
IBPS PO/MT XIII Annexure III provides the historic 200x230 px / 20-50 KB photo and 140x60 px / 10-20 KB signature starters. UPSC and SSC examples are clearly labelled source-dependent helpers, not a guarantee of current requirements. Source links and caveats appear on govt-form-resizer.html. Always verify the current notification, live capture, photo age, framing and name/date rules. Generic cm conversions do not set DPI metadata. JPEG comment padding may be used to reach a minimum KB without changing pixels; users must review portal acceptance.

## Resource limits
Up to 30 files per batch, 30 MB per file, 24 megapixels. Very small target sizes can be impossible at fixed dimensions and are reported as errors. JPG output flattens transparency onto white.

## Manual regression checklist
Test both languages, target compression, valid and impossible exam ranges, batch aspect ratios, JPG/PNG/WebP conversion and ZIP extraction, locked crop and drag, rotations/flips, all watermark positions, and mobile overflow.
