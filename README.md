# Morgantown Utility Board — two-page website concept

Open index.html for the homepage and public.html for Customer Service. The original template layout, typefaces, and color styles are retained.

## Review
- Replaced the reconstructed mark with the supplied SVG. Footer uses a white adaptation of that SVG and the favicon uses its original triangular MUB symbol.
- Reviewed static and JavaScript-rendered content and media against the MUB website rebuild RFP (2026-1), with priority on billing, account access, service requests, emergency communication, water quality, projects, public resources and customer support.
- Customer assistance: (304) 292-8443; customer-service@mub.org, corroborated by MUB public service information.
- Day/night and accessibility icons remain display-only. Search, newsletter, service requests and payment journeys are demonstrations, not live integrations; official Paymentus, DocuSign, backflow, careers and other system integration must be validated in production.

## Media
Stock references are illustrative, not photographs of verified MUB premises or personnel. Free Pexels catalog selections are remotely hosted and require internet access. Video source pages: https://www.pexels.com/video/27114635/ (water treatment), https://www.pexels.com/video/12486332/ (water infrastructure fallback), https://www.pexels.com/video/5452807/ (customer support). Media subjects were checked against catalog descriptions; actual image rendering, crops and playback could not be tested because the execution environment cannot reach the media CDN. Confirm licenses, availability and visual quality before presentation.

## QA scope
JavaScript syntax and internal anchors checked. Full browser, accessibility, responsive, performance and production integration testing are not complete. The two-page demo is not an official MUB website.

## Navigation and image refinement
- Centered desktop navigation using balanced side columns; mobile menu retained below 1200px.
- Replaced all six Area card images and removed duplicate stock-photo IDs across both pages (55 unique image placements, including video posters and interactive card thumbnails).
- Selected forward-facing portraits where appropriate and adjusted crop focus/headroom; stock media remains externally hosted and actual browser rendering/face cropping could not be checked in the offline environment.


## Sharp-corner revision
All CSS component corner radii are now 0, including buttons, cards, navigation, chips, image containers and controls. Existing SVG artwork, media, content, typography, colors and layout are unchanged.

## Final sharp-corner refinements
- Increased header vertical padding; removed CTA arrow backgrounds; distinguished chips and filters; forced home hero italic text onto its own line.
- Changed priority task images to triangular masks and pulse lines to flowing water curves.
- Repositioned section 06 and 09 descriptions; removed news image badges; replaced the Water card image with Pexels photo 22431052 (https://www.pexels.com/photo/pouring-water-in-glass-22431052/).
- Increased service request image height and restored original full-color logo on white footer backing.
- Stock media remains externally hosted and requires Internet access.

## Latest refinements
- Slowed the priority-task wave by 80%, with a seamless tile cycle.
- Added a transparent white footer logo variant with original MUB lettering cut out for legibility.
- Aligned Customer Service section descriptions to the right of headings on desktop, with mobile stacking. Left-aligned Explore related resources.


Additional refinement round:
- Replaced the requested homepage and customer-page section images with new utility-relevant stock images.
- Adjusted Public service section so the image stays sticky while the content column scrolls.
- Shortened Public service section description.
- Updated Service requests header layout and copy alignment.
- Left column/static image treatment added to Browse customer services on desktop, with the service cards on the right.


## Photo correction
Changed the screenshot-matched card records directly and corrected duplicate photo references. Restored original SVG brand assets from the previous archive, which were missing in the last ZIP. See IMAGE-SOURCES.md for replacement stock references. Direct image CDN is unreachable in this environment; images remain external and require internet.
