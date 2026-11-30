# KDP Drawing Books --- Image Generation Guidelines

**Example project:** *My Jungle & Wild Animal Friends: A Fun Jungle
Animal Coloring Adventure for Kids Ages 4--8*

This reusable guide records image-generation standards and lessons
learned from a KDP drawing-book project. Use it alongside the companion
**Image Generation Prompt Library**, which contains copy-ready prompts
for animal pages, introductory pages, cover panels, and cover edits.

## 1. Fixed interior format used for the first book

  Setting                                                   Value
  ------------------ --------------------------------------------
  Trim width                                           8.5 inches
  Trim height                                            6 inches
  Orientation                                           Landscape
  Resolution                                              300 DPI
  Pixel dimensions                             **2550 × 1800 px**
  Interior                                         Standard color
  Paper                                                     White
  Binding                                               Paperback
  Bleed                No bleed for the interior artwork workflow

Calculate pixels as inches × 300. These dimensions apply to this
landscape format only. Recalculate for any different trim size or
orientation.

## 2. Animal illustration generation

Generate each animal as a separate image and keep a consistent style
throughout the book.

### Style requirements

-   Cute, friendly, child-appropriate animal, suitable for ages 4--8.
-   Clean, bold, smooth black outlines.
-   Large open white areas for coloring.
-   Pure white background and black line art.
-   Simple habitat details that complement, rather than overwhelm, the
    animal.
-   Animal and important scene details fully inside the canvas.
-   Consistent line weight, proportions, and complexity across the book.
-   No gray shading, hatching, gradients, or large filled black areas.
-   No text, labels, watermark, logo, signature, frame, or page number.
-   Avoid accidental cropping of ears, tails, feet, trees, or other
    important details.

Use the copy-ready **Animal Coloring Page Prompt** in the companion
prompt library. Replace the animal and habitat placeholders, but keep
the style and production requirements consistent.

### Image QA

1.  Confirm landscape aspect ratio and 2550 × 1800 px output.
2.  Inspect every image; do not assume the generator followed the
    prompt.
3.  Check that the animal is large enough to color.
4.  Check that lines are dark and clean at 100% zoom.
5.  Check that open areas are not cluttered.
6.  Keep stable filenames, e.g. `03_baby_elephant.png`.
7.  Use a two-digit sequence number plus animal name.

The first batch included small colored reference thumbnails in some
images. Decide intentionally whether future books should include them;
do not let this feature appear inconsistently.

## 3. Do not add margins twice

A major lesson from the first book: the original 2550 × 1800 images
already contained substantial white space around the actual drawings.
The margin-processing script added another white canvas and made the
illustrations look too small.

**For future books, start with the original images and do not add
another margin canvas by default.**

-   Do not automatically apply the old 0.625, 0.25, 0.20, or 0.30 inch
    margin values.
-   Do not blindly crop the source image either.
-   Inspect the original image and the actual artwork area first.
-   Create a one-image PDF test before processing the batch.
-   Preserve aspect ratio. Never stretch width and height independently.
-   Adjust only after checking the PDF and KDP Print Previewer.
-   Keep important artwork inside KDP's safe area; full-page artwork
    should not mean critical details touch the trim edge.

### One-image test

1.  Select one representative image.
2.  Place it on an exact 8.5 × 6 inch PDF page.
3.  Start without adding another white margin canvas.
4.  Inspect the PDF at normal and high zoom.
5.  If needed, test it in KDP Print Previewer.
6.  Adjust the placement only after seeing the actual result.
7.  Apply the verified settings to the batch.

## 4. Introductory pages

The first book used two separate, colorful landscape images.

### Page 1 --- ownership page

-   Use a colorful, child-friendly jungle theme.
-   Include "This Book Belongs To" and a clear writing line/name area.
-   Keep the writing area unobstructed.
-   Keep decorative borders away from the trim edges.
-   Generate it as a separate page, not as part of a two-page spread.

### Page 2 --- welcome/preface page

Approved wording for the first book:

> Welcome to My Jungle & Wild Animal Friends!
>
> Get ready for a fun coloring adventure with amazing animals from
> jungles, forests and the wild. Inside this book, you will find
> friendly animal illustrations waiting for your imagination and
> favorite colors.
>
> Choose your colors, enjoy each picture, and have fun bringing these
> animal friends to life!

For another title, update the title, theme, animal count, and wording.

### Intro-page generation rules

-   Generate each page separately, not as a two-page spread.
-   Use the same 8.5 × 6 inch landscape ratio.
-   Keep all text and decorative borders within a safe inset.
-   Supply exact wording and request no paraphrasing.
-   Proofread every word manually; image generators can misspell or
    invent text.
-   If exact typography is critical, generate the artwork without text
    and add text later in a layout tool.
-   Make the two pages visually related but not identical.

Use the **Ownership Page Prompt** and **Welcome Page Prompt** in the
companion prompt library. Keep a copy of the exact final wording in the
project folder.

## 5. Full-wrap cover guidelines

The first book's KDP Cover Calculator returned:

  Measurement                       Value
  ------------------- -------------------
  Full-wrap width       **17.457 inches**
  Full-wrap height        **6.25 inches**
  Spine width                0.207 inches
  Front cover panel        8.5 × 6 inches
  Page count                           92
  Resolution target               300 DPI

Approximate raster size at 300 DPI: 5237 × 1875 px. Use the exact
current KDP template dimensions and rounding when exporting.

**These cover dimensions are specific to the first book's 92-page,
standard-color, white-paper settings. Recalculate for every new book
after the manuscript page count is final.** Spine width changes with
page count and paper type.

### Full-wrap layout

A single full-wrap landscape file contains:

1.  Back cover on the left.
2.  Spine in the center.
3.  Front cover on the right.

Use the current KDP template to determine exact panel boundaries. Do not
guess spine width or panel positions.

### Generate/prepare separate panels

-   Front cover: separate 8.5 × 6 inch panel.
-   Back cover: separate 8.5 × 6 inch panel.
-   Spine: use the exact width returned by the current KDP calculator.
-   Assemble the three panels using the current template.
-   Preserve proportions. Do not stretch the full image or individual
    panels to force a fit.
-   Keep title and essential details away from trim, fold, and spine
    boundaries.
-   Check front/back orientation carefully.

Use the **Front Cover Prompt**, **Back Cover Prompt**, and **Spine
Prompt** in the companion prompt library. Image generation is for the
artwork; final panel geometry must come from the KDP template and be
assembled in the production workflow.

### Barcode

-   Do not generate a barcode or ISBN box if KDP will add its own
    barcode.
-   Leave the lower-right back-cover barcode area clear.
-   If a placeholder already exists, remove the white box, ISBN text,
    barcode lines, digits, and border.
-   Reconstruct the background naturally; avoid an obvious patch.
-   Do not add a fake barcode or placeholder ISBN.
-   Confirm the ISBN/barcode option in KDP.

The companion prompt library includes a **Barcode Removal Edit Prompt**
for artwork that already contains a placeholder.

## 6. Suggested project folders

Keep source and edited assets separate:

-   `01_Source_Animal_Images/` --- untouched generated animal images.
-   `02_Selected_Animals/` --- selected images for the current title.
-   `03_Intro_Pages/` --- ownership and welcome-page images.
-   `04_Cover_Assets/` --- front, back, and spine artwork.
-   `05_KDP_Templates/` --- current KDP cover templates.
-   `06_Manuscript_Output/` --- final interior manuscript PDF.
-   `07_Cover_Output/` --- final full-wrap cover PDF.
-   `08_Prompts/` --- prompt versions used for this title.

Keep original generated files untouched. Store edited files separately.

## 7. Final image checklist

-   [ ] Correct landscape aspect ratio.
-   [ ] Animal images are 2550 × 1800 px at 300 DPI where applicable.
-   [ ] No stretching or distortion.
-   [ ] No accidental cropping.
-   [ ] Clear line art and usable coloring areas.
-   [ ] No unexpected text, logo, watermark, or border.
-   [ ] No unnecessary second margin canvas.
-   [ ] Intro-page text manually proofread.
-   [ ] Intro-page borders inside safe area.
-   [ ] Cover dimensions match the current KDP template.
-   [ ] Barcode placeholder removed if KDP supplies the barcode.
-   [ ] Exact prompts used for the final images are saved in
    `08_Prompts/`.

## 8. Lessons to retain

1.  Lock trim size, orientation, paper, interior type, and estimated
    page count before cover creation.
2.  Image dimensions do not tell you how much of the canvas the actual
    drawing occupies.
3.  Do not add margins twice.
4.  Test one image before batch processing.
5.  Preserve aspect ratio at every stage.
6.  Proofread all generated text.
7.  Treat cover production as a separate task from interior production.
8.  Recalculate the spine and full-wrap dimensions for each new book.
9.  Leave the barcode area clear when KDP supplies the barcode.
10. Use KDP Print Previewer before approval.
11. Save the final prompts alongside the final image assets so the style
    can be reproduced for the next title.
