# Creative Portfolio — Responsive Layout Systems Build

This project continues my existing capstone portfolio and Module 2
CSS architecture. The responsive-layout work extends the existing
design rather than replacing it.

## Pages and shared structure

The portfolio includes:

- Home
- Portfolio
- About
- Contact
- Digital Illustration project details

The pages reuse the existing design tokens, header, navigation,
footer, typography, and component styles.

The Digital Illustration page provides a reusable structure for
future project-detail pages. Its project-specific text, images,
captions, and metadata can be replaced without changing the
underlying layout classes.

## CSS architecture and token decisions

My layer order is reset, base, layout, components, utilities,
and overrides.

My three token decisions were:

1. Purpose-based color tokens for consistent backgrounds, text,
   links, and borders.
2. A shared spacing scale for section spacing, gaps, and
   component padding.
3. Shared focus tokens for outline color, width, and offset.

My CSS is easier to maintain because the Home page's featured
projects and the Portfolio gallery share one project-card
component, while a separate grid controls their placement.

Each preview-and-content project card has a project-slot wrapper
so its internal layout can respond to its available container width.

## Cascade strategy and component scope

The layer order separates foundational styles from layout,
components, utilities, and intentional overrides. This allows later layers to adjust earlier styles without requiring increasingly complicated selectors.

Global tokens are defined on :root. Component-specific properties,
such as --card-padding and the button color and padding variables,
control local component decisions.

Page-specific Contact and project-detail rules use the same named
layers and existing design tokens.

## Naming approach

I use descriptive class names for layouts and components.

Double underscores identify component parts, such as
project-card**content and project-detail**gallery.

Double hyphens identify variations, such as button--secondary.

The u- prefix identifies small utilities.

## Responsive foundation

The page container uses a flexible inline size with a maximum
width. Logical properties control spacing, sizing, and alignment.

Examples include:

- inline-size and max-inline-size
- min-inline-size
- margin-inline
- margin-block-start and margin-block-end
- padding-block
- Logical border and corner-radius properties

Responsive heading sizes, wrapping navigation, and flexible grids
help the layout adapt to available space.

## Grid layouts and intrinsic sizing

### Project grid

The project grid uses:

repeat(auto-fit, minmax(min(100%, 18rem), 1fr))

This lets the grid determine how many columns fit its available
width instead of requiring fixed column counts at viewport
breakpoints.

The 18rem minimum gives the cards room for their content, while
min(100%, 18rem) allows a column to fit a narrower container.
The 1fr maximum lets columns share the remaining space.

### Hero layout

The hero uses one flexible column at narrow widths and two
minmax(0, 1fr) columns at wider widths.

The stacked arrangement keeps the text and visual together when
space is limited. The two-column arrangement allows them to share
the available width on larger layouts.

### Project-detail layout

The Digital Illustration page uses a single-column layout at
narrow and medium widths.

At wide widths, the page changes to two columns. The title, main
image, and additional images occupy the left column, while the
project information occupies the right column.

The wide layout uses:

minmax(0, 1.25fr) minmax(0, 1fr)

The additional-image gallery uses an auto-fit pattern so its items
can adapt to the available gallery width.

## Breakpoints and capstone fit

The layout follows the capstone's intended content arrangements:
project previews remain above their text in the normal card grid,
Contact content stays centered, and project details use a
gallery-and-information arrangement only at wide widths.

### Header and hero: 42rem

The 42rem breakpoint changes the header from a column to a wrapping row and changes the hero from one column to two columns.

Checks immediately below and above the breakpoint confirmed that
the arrangements worked without crowding, clipping, or overlapping
content. The breakpoint was retained to support the content rather
than to target a named device category.

### Project details: 64rem

The 64rem breakpoint changes the project-detail page from one
column to a two-column gallery-and-information layout.

The single-column arrangement is retained at narrow and medium
widths so the visual content and project information do not have
to share a restricted horizontal space.

The new page was reviewed in DevTools at different widths, and
the intended wide, medium, and narrow arrangements appeared
as expected.

### Contact layout

The Contact page keeps its main text centered at all widths.
Its content has a reading-width constraint and automatic inline
margins. Its action links are centered and can wrap as needed.

## Container-responsive project cards

Each preview-and-content project card is nested inside a
project-slot wrapper.

The wrapper establishes a named inline-size container. The card's
internal arrangement therefore responds to the width of its container rather than the viewport.

Below 32rem of container width, the preview sits above the text.
At or above 32rem, the existing container query changes the card
to a side-by-side arrangement.

In the normal multi-column project grid, individual cards remain
narrow enough to preserve the intended preview-above-text design.

## User preference: reduced motion

Buttons normally shift downward by 1px while pressed.

A prefers-reduced-motion: reduce query removes that transform
when reduced motion is requested.

The rule changes only the pressed-state movement. Other button
styles, including hover and keyboard-focus styles, remain available.

## Fallback strategy

Project cards use a stacked layout by default, with the preview
above the text. This base layout is defined outside the
container query.

In browsers that support container queries, the card can gain
a side-by-side arrangement when its container is at least 32rem wide.

If container queries are unsupported, the base stacked arrangement
remains. The preview, heading, description, and project link do not depend on the enhancement.

This is a progressive-enhancement strategy: the default layout
provides the content, while the advanced feature adds an alternate
arrangement when supported and when sufficient space is available.

This fallback explanation is based on the stylesheet structure.
The temporary wide-container test verified the enhancement; it
was not a test in a browser without container-query support.

## Browser checks

### Responsive layouts

The Home and Portfolio layouts were checked at narrow, medium,
and wide widths. No horizontal scrolling, overflow, clipping,
or overlapping text was observed.

The new About, Contact, and Digital Illustration pages were also
reviewed in browser DevTools at different widths. Their layouts
appeared as intended during those checks.

### Zoom and interaction checks

Earlier checks included normal zoom and actual 200% browser zoom.
Content remained readable and usable without horizontal scrolling,
clipping, or overlapping elements.

Keyboard checks confirmed that links and buttons could be reached
using Tab and Shift+Tab and that focus indicators remained visible.

Hover and current-page states were also checked.

These completed checks describe the pages and versions reviewed
during testing; they do not automatically establish separate zoom,
keyboard, or print results for newly added pages.

### Container-query checks

Project cards were tested below and at or above the 32rem
container-query threshold.

Cards displayed a stacked preview-and-content arrangement in narrow containers and a side-by-side arrangement in wider containers.

Resizing confirmed that the same component switched between both
arrangements without clipping, overlap, or unwanted horizontal
scrolling.

A temporary full-width grid placement was used to expose the
wider state and was removed after testing.

### Reduced-motion checks

With reduced motion off, buttons shifted downward when pressed.

With reduced motion enabled, that movement was removed.

Both preference states were checked in the browser.

### Print checks

I checked the Home page's print output using the browser's
Print → Save as PDF option.

The checked output used a single-column layout, hid navigation
and placeholder previews, and preserved readable project,
About, Contact, and footer content.

This print result applies to the Home page output that was checked,
not automatically to the separate About, Contact, or project-detail
pages added afterward.

## Refactoring evidence

Before the final architecture pass, the logo and project headings
used repeated 1.25rem values, and button padding included a literal
0.75rem value.

I replaced these with named typography and spacing tokens and
extended the button's component-specific custom properties.

I also changed:

.project-card\_\_content a

to:

.project-card :where(a)

This reduced selector specificity and allowed the wrapping rule
to apply consistently to links within the card.

State rules remain beside their components, with comments
identifying hover, active, current-page, and shared
keyboard-focus styles.

The project grid was also refactored from breakpoint-controlled
column counts to an intrinsic auto-fit pattern. The old project-grid column declarations were removed from the viewport media queries.

## Subgrid decision

I did not use subgrid because the current layouts do not require
shared internal row or column alignment across neighboring cards.

Each project card keeps its preview above its text in the normal
project grid, and its internal content flows independently.

The project-detail page also allows its image gallery and
information column to flow independently rather than requiring
their internal sections to share row tracks.

Instead, the layouts use flexible parent grids and independent
internal layouts. This supports the current design without
introducing shared tracks that the content does not need.

Subgrid could be reconsidered if a future design requires headings, descriptions, or project links to align across corresponding rows in neighboring cards.

## Responsive image optimization

I created 480px-wide and 960px-wide WebP and JPG (used if necessary) variants of the six
portfolio images. From Another World uses a 953px-wide larger
variant to avoid upscaling its original image.

The exports preserve the complete compositions without cropping.
I reviewed their appearance and found the quality acceptable.

Image markup uses srcset and sizes to provide responsive source
options. Intrinsic width and height attributes reserve image
space, while CSS preserves proportions.

All images (original, WebP and JPG variants) are listed in the 'assets' folder. Not all images are used in the portfolio site.

## Art direction

The same composition is used at all viewport widths because
the images present complete artwork and website designs.
Cropping could remove lettering, artwork, or interface details.

Images scale proportionally, and Portfolio preview frames use
'object-fit: contain' to keep the complete image visible.
Alternate crops and picture-based art direction are not needed.

## Slow-network testing and layout stability

Tested Home, Portfolio, and project details with 3G throttling
and cache disabled before and after image optimization.

| Page            |                    Before |         After |
| --------------- | ------------------------: | ------------: |
| Home            | Approximately 1.1 minutes | 12.58 seconds |
| Portfolio       | Approximately 4.2 minutes | 10.85 seconds |
| Project details |              9.80 seconds |  5.55 seconds |

All displayed page, stylesheet, and image requests returned 200.
The final tests confirmed that the optimized WebP images loaded
successfully. The Home-page SVG also loaded successfully.

During the final loading checks, I observed no visible content
jumping or broken layouts. This was a manual observation, not
a measured Cumulative Layout Shift score.

The results are individual local test runs rather than averaged
benchmarks. Improvements reflect resized and compressed assets,
not the image format alone.

### Implementation decisions

- Media: Added descriptive image alt text and a decorative SVG with an empty alt attribute. Responsive image variants are documented in the plan above.
- Typography: Used a system-font stack and shared tokens for body text, headings, line height, reading width, and spacing. Heading sizes use clamp().
- Layout stability: Added intrinsic image dimensions and reserved preview space. Images remain proportional without stretching or cropping.

### Current browser checks

Completed browser testing of the updated layouts. The actual 200% browser zoom test worked well, and images retained their proportions without stretching or warping. Other browser checks passed as well, when the browser window's size was changed, the website didn't have any issues, the layout remained intact based on the set layout for the window size. There was no layout shifts, jumps, breaking, stretching or warping when the browser window's size was changed. 

Slow-network results are recorded in the section above.

## AI Assistance Disclosure

### General AI Assistance

I used AI for debugging, code feedback, and guidance while developing my Portfolio Site.

I reviewed and adapted any generated code, personalized the content, and asked follow-up questions to understand the techniques. I compared recommendations with MDN and other course provided documentation.

### Module 4 Deliverable: Media and Typography Optimization Build

AI was used trouble shoot syntax. Sources, licenses, accessibility decision, and browser behavior were verified by myself.
