# Link audit: old mentaloman site (checked 4 Nov 2026)

Checked from a sandbox with no direct web access, using fetch/oEmbed lookups. No real browser was available.

## Working
| Link | Result |
|---|---|
| YouTube `tF1xYcMj0Tk`, `EbMWfKS0W6Q`, `vTIxOw2XMe8` | All 3 exist (oEmbed OK). All are Arabic-language videos; titles did not match the old labels (fixed). |
| Google My Maps embed `1frkJr2A…` | Loads. Titled "المؤسسات الصحية بمحافظة ظفار". |
| `maps.app.goo.gl/Nxb3UMQ…` | Resolves to "Directorate General of Health Services in Dhofar" (17.00485, 54.03810). (Only used to be shown on the Contact page, which has since been removed.) |
| Drive `12xrXO9…` | "NPO in mental health.pdf" |
| Drive `1HyGzNk…` | "SOP and Checklist for Mental Health Services 2021.pdf" |
| Drive `11pE22m…` | "Mental health integration workshop 3-4-05-2025.pdf" |
| Drive `1yeH0Q0…` | "integration of mental health at primary care (materials) 2024.pdf" |

Drive pages returned a title but only "Loading… / Sign in", so confirm "Anyone with the link" in a private window.

## Could NOT be verified (failed twice)
| Link | Used for | Action |
|---|---|---|
| Drive `1FG_zjDF…` | Educational Materials | Kept. Please open it while logged out. |
| Drive `1Yoy7bQ…` | Services directory PDF | Kept. Please open it while logged out. |
| Drive `1cRkUlE…` | Guideline for Management of Mental Disorders in PHC 2020 | Kept. A public copy exists on Scribd (unofficial); I did not substitute it. |
| Drive `1f45YGu…` | "NPO in Mental Health" (duplicate) | Dropped; `12xrXO9…` is the same document and is verified. |

## Broken or placeholder in the old site (fixed or removed)
- **Mislabelled:** the SOP and NPO download links were swapped. Now corrected.
- **Dead `href="#"`:** footer links for Crisis Helpline, Mental Health Articles, Wellness Programs, Support Groups, Training Opportunities, Facebook, Twitter, Instagram, YouTube, LinkedIn and Cookie Policy. Removed. Removed. Send me the real social URLs and I'll add them.
- **News:** 8 "Read more" links and 3 share icons per card went nowhere. Removed. Items are dated 2023 and have no source links.
- **Training:** "Coming soon" buttons used `alert()`. Now disabled cards.
- **Pixabay hotlinks (11):** could not be tested from here. Replaced by your own local photos.
- **External dependencies:** Font Awesome and ScrollReveal CDNs removed (no longer needed).
- **PHQ-4:** had no Arabic text. Added.
- **Durations** on the meditation videos (15/20/30 min) could not be verified. Removed.

## Update (4 Nov, 08:30)
As requested, the Contact page, all contact details (email, address, phone, form), the emergency/helpline numbers and the Help page, and the three testimonials were removed. Contact sections in the privacy/terms text and the "call 9999" sentence in the terms were removed too. The PHQ-9 safety notice now gives no numbers.
