# KDP Drawing Books

A reusable workflow for creating illustrated drawing and coloring books for Amazon Kindle Direct Publishing (KDP). This project documents the image-generation standards, reusable prompts, interior-manuscript workflow, and full-wrap cover production process developed while publishing the first book.

The goal is to make future books repeatable while avoiding the production issues encountered in the first project—especially oversized white margins, distorted images, incorrect page ordering, cover-dimension errors, and barcode placeholders.

---

## Project documentation

| File | Purpose |
|---|---|
| `KDP_Drawing_Books_Image_Generation_Guidelines.md` | General image-generation standards, interior image requirements, cover-panel guidance, safe-area considerations, quality checks, and lessons learned. |
| `KDP_Drawing_Books_Manuscript_and_Cover_PDF_Production_Workflow.md` | Detailed production workflow and Python code for creating the interior manuscript PDF and the separate full-wrap cover PDF. |
| `Animal_Drawing_Books_Image_Generation_Prompt_Library.md` | Copy-ready prompts for animal coloring pages, ownership and welcome pages, front/back/spine panels, barcode removal, and visual consistency. |

Read the image-generation guidelines and prompt library before generating assets. Use the PDF production workflow when assembling and exporting the final KDP files.

---

## Typical production pipeline

1. **Plan the book**
   - Choose the subject, target age range, title, and trim size.
   - Curate the animal or drawing list.
   - Decide the interior type, paper, binding, reading direction, and bleed setting.
   - Estimate the final page count.

2. **Generate the artwork**
   - Generate each drawing as a separate image.
   - Keep a consistent illustration style, line weight, and level of detail.
   - Generate the ownership page and welcome/preface page separately.
   - Generate front-cover, back-cover, and spine artwork as separate panels when using the panel-based cover workflow.
   - Save the exact prompts used for the final assets.

3. **Inspect and prepare the images**
   - Check dimensions, aspect ratio, spelling, cropping, line quality, and composition.
   - Preserve the original generated files.
   - Do not automatically add another white margin canvas: the source images may already contain substantial white space.
   - Test one representative image in a PDF before batch processing.
   - Preserve aspect ratio. Never stretch an image to force it into a page or cover panel.

4. **Create the interior manuscript PDF**
   - Use the final page order and exact trim dimensions.
   - Add blank reverse pages where required by the book design.
   - Verify the total page count.
   - Keep the manuscript PDF separate from the cover PDF.

5. **Calculate and assemble the cover**
   - Finalize the manuscript page count first.
   - Use the current KDP Cover Calculator and download its cover template.
   - Use the template for the exact full-wrap dimensions, spine width, panel boundaries, bleed, and safe areas.
   - Assemble the back cover, spine, and front cover in the correct order.
   - Leave the barcode area clear when KDP will add its own barcode.
   - Export a one-page PDF at the exact template dimensions without stretching.

6. **Validate in KDP**
   - Upload the manuscript and cover as separate files.
   - Review every warning in KDP Print Previewer.
   - Inspect the beginning, middle, and end of the interior.
   - Check the cover, spine alignment, trim, bleed, safe areas, and barcode placement.
   - Approve only after all errors are resolved and the rendered result looks correct.

---

## First published book: reference configuration

The following values describe the first book, **My Jungle & Wild Animal Friends**. They are a worked example, not universal settings for every project.

| Setting | First-book configuration |
|---|---|
| Format | Paperback |
| Trim size | 8.5 × 6 inches |
| Orientation | Landscape |
| Interior | Standard color |
| Paper | White |
| Reading direction | Left to right |
| Resolution target for raster artwork | 300 DPI |
| Raster page dimensions | 2550 × 1800 px |
| Interior page count | 92 |
| Animal illustrations | 45 |
| Introductory pages | 2 |
| Blank reverse pages | 45 |
| Amazon.com list price recorded | $14.99 USD |

### First-book page structure

- Page 1: ownership page.
- Page 2: welcome/preface page.
- Then 45 animal illustration pages, each followed by a blank reverse page.
- Total: 2 + 45 + 45 = **92 pages**.

Blank reverse pages are intentional. They count toward the manuscript page count and affect printing cost and spine width.

### First-book cover dimensions

The KDP Cover Calculator returned these dimensions for the first book's 92-page, standard-color, white-paper configuration:

- Full-wrap width: **17.457 inches**
- Full-wrap height: **6.25 inches**
- Spine width: **0.207 inches**
- Front panel: 8.5 × 6 inches

These values must **not** be reused blindly. Recalculate the cover after finalizing each new manuscript's page count and print settings. KDP's current template is the source of truth.

---

## Important lessons learned

### 1. Do not add margins twice

The original animal images already had white space around the drawings. Adding another white canvas made the visible artwork too small. Start with the original images, inspect the actual artwork area, and create a one-image PDF test before deciding whether any placement adjustment is needed.

### 2. Preserve image proportions

Never independently force an image's width and height. Fit it proportionally, and inspect the result. A cover image stretched to match the full-wrap dimensions can look badly distorted even if the file passes a basic dimension check.

### 3. Test before batch processing

Validate one animal page, one introductory page, and one cover assembly first. Confirm the PDF dimensions and placement, then inspect them in KDP Print Previewer. Apply the verified settings to the rest of the book only afterward.

### 4. Treat introductory pages separately

Decorative borders and text can extend beyond KDP's safe area. Fit ownership and welcome-page images proportionally and inspect their borders in Print Previewer. Do not assume that a particular inset guarantees acceptance.

### 5. Do not rely on upload order

In Colab, select introductory pages using explicit filenames or paths. Do not assume that the first uploaded image is the ownership page and the second is the welcome page. Colab may also rename duplicate uploads.

### 6. Calculate the cover only after the manuscript is final

Page count affects spine width. Use the current KDP Cover Calculator and template for every new book. Never guess the spine width or use a previous book's full-wrap dimensions.

### 7. Leave barcode placement to KDP when applicable

Do not generate a fake barcode or ISBN placeholder. Keep the designated barcode area clear when KDP is expected to add the barcode, and verify the relevant KDP setting.

### 8. Always use KDP Print Previewer

A PDF that opens correctly on a computer can still fail KDP checks. Print Previewer is essential for identifying margin, trim, bleed, spine, and placement issues.

---

## Suggested repository structure

Keep source assets, working files, and final outputs separate. A possible structure is:

```text
KDP-Drawing-Books/
│
├── README.md
│
├── Documentation/
│   ├── KDP_Drawing_Books_Image_Generation_Guidelines.md
│   ├── KDP_Drawing_Books_Manuscript_and_Cover_PDF_Production_Workflow.md
│   └── Animal_Drawing_Books_Image_Generation_Prompt_Library.md
│
├── Projects/
│   └── My_Jungle_and_Wild_Animal_Friends/
│       ├── 01_Source_Images/
│       ├── 02_Selected_Images/
│       ├── 03_Intro_Pages/
│       ├── 04_Cover_Assets/
│       ├── 05_KDP_Templates/
│       ├── 06_Manuscript_Output/
│       ├── 07_Cover_Output/
│       └── 08_Prompts/
│
└── Scripts/
    └── manuscript_and_cover_workflow.py
```

This is a suggested organization. The Colab workflow may be run from `/content`; update file paths in the scripts to match the actual environment.

---

## Tools and services

- **Image-generation tool:** Create animal illustrations, introductory pages, and cover artwork.
- **Google Colab:** Run the Python image and PDF production workflow.
- **Python libraries:** Pillow for image handling and ReportLab for PDF generation. The workflow may also use Python's built-in `zipfile`, `tempfile`, and `pathlib` modules.
- **Amazon KDP Cover Calculator:** Obtain current full-wrap cover dimensions and templates.
- **KDP Print Previewer:** Validate the interior and cover before publication.
- **GitHub:** Version-control prompts, documentation, scripts, and project metadata.

Check the production workflow for the exact code, paths, and implementation details.

---

## Before starting a new book

- [ ] Decide the title, subject, target age range, and trim size.
- [ ] Confirm binding, paper, interior type, reading direction, and bleed.
- [ ] Finalize the image list and intended page structure.
- [ ] Generate and inspect a small sample before creating the full batch.
- [ ] Keep original source images unchanged.
- [ ] Save prompts and generated assets with clear filenames.
- [ ] Test image placement without adding unnecessary margins.
- [ ] Create the manuscript and confirm its final page count.
- [ ] Recalculate the cover using the current KDP calculator.
- [ ] Export the cover as a separate, one-page PDF.
- [ ] Validate both files in KDP Print Previewer.
- [ ] Record the final print cost, list price, and estimated royalty.

---

## Scope and reuse

This repository is intended as a reusable production reference for KDP drawing and coloring books. The first project uses an 8.5 × 6 inch landscape interior, but future projects may use different trim sizes, orientations, page counts, paper types, and cover dimensions.

Treat first-book values as examples only. Recalculate all project-dependent specifications and verify them against the current KDP calculator, template, and Print Previewer before publication.
