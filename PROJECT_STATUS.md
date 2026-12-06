# Project status — 2026-12-01

- Repository: a0989281089-arch/real-estate-card-generator
- Public website: https://real-estate-card-generator.onrender.com/
- Render static site: srv-dc763smq1p3s73e4hvk0
- Branch: main; build: true; publish: public; automatic deploys enabled.
- No other services/repositories were modified or connected.

## Implemented
Original two templates and all original form, parsing, persistence, pagination and PNG export features retained. Embedded original images split into unchanged PNG assets. Narrow preview grid corrected. Explicit downloadable PNG anchors added while retaining Download All.
First template QR repaired using the exact distinct invitation URL supplied by the owner; second QR unchanged.

## Validation
- Public HTTPS page opened successfully, no login.
- Both templates rendered with 18 sample records: 3 pages at 6/page; second template 5 pages at 4/page.
- Required-field and malformed-record error messages verified.
- Full-width digits, grouped prices and long titles exercised.
- Browser reload retained contact and approval test values in localStorage.
- Both templates rendered in 320px and 390px iframe viewports; document width equalled client width (no horizontal overflow). These are viewport tests, not physical-device Safari/Android tests.
- First QR original failed ZXing and OpenCV decoding; replacement decoded successfully at its 208px rendered size. Second original QR decoded successfully.
- No JavaScript console errors during initial rendering tests.
- PNG download controls exercised, but the cloud browser download event timed out and direct data-URL download was rejected by browser policy. Actual completed downloads and browser multiple-download permission behavior remain unverified. Do not claim those passed.

## Final production verification
- Application commit 2a6b55b646a66095f5e8df83602b1b88d66f5341 was live in Render deployment dep-dc767eutlv9c73f3vavg.
- Both distinct QR Codes were successfully decoded from screenshots of the actual generated cards on the live site and exactly matched their respective invitation URLs.
- Long-title two-line wrapping and five-digit grouped prices were visually checked on both live templates.
- Temporary public QA page removed; reusable viewport fixture retained under tests/ (not published).
- Remaining limitation: completed PNG downloads cannot be verified in the cloud browser due to its inline-data download policy. No physical iPhone/Android validation performed.


## 2026-12-01 — Extend per-card limit
- Added 7, 8, 9 and 10 to the per-card limit selector; original default remains 6.
- Existing height-based pagination retained, so long records or multiple district headers can cause a page to contain fewer than the selected maximum.

## 2026-12-01 — Optional approval number modes
- Added custom, none, and original-template modes; mode preference is saved locally.
- Custom mode requires a nonempty number. None clears the entire approval label/number (and second-template arrow); original mode leaves each template’s original approval pixels untouched.
- Invalid generation clears outdated previews/downloads to prevent exporting an old approval selection.

## 2026-12-01 — First template replacement
- First template now uses the exact uploaded IMG_9839.jpeg (1086×1448), saved as template-1-v2.jpeg.
- Adjusted listing region, date, advisor details, approval region and QR placement for the new geometry.
- Original approval mode preserves new template number 9628475913. First community QR uses the previously supplied distinct URL. Second template unchanged.

## 2026-12-06 — Restore first-template branding
- Repaint the centered three-line watermark after clearing old listings, with visible contrast and explicit alignment; it remains behind listing text.
- Restore the original template's circular community badge in the generated QR center.
- Added a Q-error-correction QR base for the same LINE community invitation path. Tracking-only UTM parameters are omitted to reduce QR density and preserve scanning with the badge.
- Rendered both templates with 18 listings using the canvas drawing functions; ZXing decoded all six exported PNGs to their respective community links. Second template untouched.

## 2026-12-06 — More listings and standalone notes
- Added 12/15/20 listing limits with compact spacing; 4–10 layouts and default remain unchanged. Height-aware pagination still prevents overflow.
- Standalone parenthetical or upward-arrow notes append to the preceding valid listing. District boundaries and invalid lines reset the association; unmatched notes remain visible errors.
- Validation: node tests/parse.cjs; both templates rendered 80 annotated listings into four 20-record cards without omissions or vertical overflow.

## 2026-12-06 — Larger first-template QR and badge
- Expanded the square QR from 194 to 208 px within the existing white panel, retaining its required quiet zone.
- Enlarged the original community badge from 44×46 to 56×58 px and centered it on the QR.
- ZXing decoded all three first-template sample PNGs to the same community URL after resizing.

## 2026-12-06 — Latest supplied reference as primary template
- First template follows the supplied reference proportions using the existing public template-1-v2.jpeg asset; the newly uploaded original is not published.
- Default is 8 listings, matching reference header height, generous row spacing, bracketed property names, unpadded month/day and underlined contact phone. 12/15/20 options remain available; second-template drawing geometry unchanged.
- Background watermark has a subdued outline. QR badge is larger (70×72 px) while preserving the same community URL and successful decoding.
- Validation: parser regressions; 8 reference properties on one card; all 80 annotated records retained in both templates at 20/card without overflow; first-template QR decoded on three sample cards.
