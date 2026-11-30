# KDP Drawing Books --- Manuscript and Cover PDF Production Workflow

This reusable guide records the workflow and lessons learned while
preparing drawing books for Amazon KDP paperback publication. The
first-book settings below are retained as a worked example; recalculate
dimensions, page count, spine width, and pricing for each new project.

There are two separate deliverables:

1.  Interior manuscript PDF.
2.  One-page full-wrap cover PDF.

**Do not combine the cover PDF with the manuscript PDF.** Upload them
separately in KDP.

## 1. First book's production record

  ---------------------------------------------------------------------
  Setting                            First book
  ---------------------------------- ----------------------------------
  Title                              My Jungle & Wild Animal Friends: A
                                     Fun Jungle Animal Coloring
                                     Adventure for Kids Ages 4--8

  Series                             Animal Drawing Books

  Author                             Soumya Basu

  Binding                            Paperback

  Trim size                          8.5 × 6 inches, landscape

  Interior                           Standard color

  Paper                              White

  Reading direction                  Left to right

  Final page count                   92

  Animal illustrations               45

  Intro pages                        2

  Blank reverse pages                45

  Amazon.com list price              \$14.99 USD

  Printing cost shown                \$4.70

  Royalty rate shown                 60%

  Estimated royalty shown            \$4.30 per sale
  ---------------------------------------------------------------------

The KDP Bookshelf screenshot showed the paperback priced at **\$14.99
USD** and series status **In review** on November 30, 2026. This is a
historical screenshot status; check the live Bookshelf for current
status.

## 2. Manuscript page order and count

Interior order:

1.  Page 1 --- ownership page ("This Book Belongs To").
2.  Page 2 --- welcome/preface page.
3.  Animal illustration 1.
4.  Blank reverse page.
5.  Animal illustration 2.
6.  Blank reverse page.
7.  Continue alternating until all 45 illustrations are included.

Count:

-   2 intro pages
-   45 animal pages
-   45 blank reverse pages
-   **Total = 92 pages**

Blank reverse pages are intentional and count toward the page count and
printing cost.

## 3. Files and paths in Google Colab

The first workflow used files already present in `/content`; no
real-time upload dialog is required if the files are already there.

Example paths:

``` python
ORIGINAL_ZIP = "/content/90_animal_coloring_pages_2250x1350.zip"
NAME_PAGE = "/content/1st name page.png"
WELCOME_PAGE = "/content/2nd description page.png"

FRONT_COVER = "/content/front_cover.png"
BACK_COVER = "/content/back_cover.png"
SPINE_IMAGE = "/content/spine.png"
```

Change these strings to the exact filenames in your Colab environment.

### Avoid upload-order errors

Do not assume the first file returned by `files.upload()` is the name
page and the second is the welcome page. Upload order may differ.

Use explicit paths or filename matching:

-   `1st name page.png` → manuscript page 1.
-   `2nd description page.png` → manuscript page 2.

Colab may rename duplicates, e.g. `1st name page (1).png`. Verify the
exact path selected.

### Validate files

``` python
from pathlib import Path

required_files = [
    ORIGINAL_ZIP,
    NAME_PAGE,
    WELCOME_PAGE
]

for file_path in required_files:
    if not Path(file_path).is_file():
        raise FileNotFoundError(f"File not found: {file_path}")
```

## 4. Manuscript PDF page size

For this landscape book:

``` python
from reportlab.lib.units import inch

PAGE_W = 8.5 * inch
PAGE_H = 6.0 * inch
```

This is 8.5 × 6 inches. At 300 DPI, the equivalent raster dimensions are
2550 × 1800 px.

Create the PDF at the exact physical page size. Do not create arbitrary
PDF page dimensions and expect KDP to correct them.

## 5. Image placement --- lessons from the margin problem

### What went wrong

The original animal images were already 2550 × 1800 pixels and contained
substantial white space around the line art. The first margin-processing
script created another white canvas and placed the original image inside
it with additional margins. The visible drawing therefore became too
small, with too much white space around it.

Changing the margin values did not solve the underlying issue: the
original image already had white margins.

### Correct future approach

-   Start with original image files.
-   Do not run the old margin-adding ZIP script by default.
-   Do not create a second white canvas around images that already match
    the page.
-   Inspect the actual drawing area, not only the overall image
    dimensions.
-   Create a one-image PDF test before batch processing.
-   Preserve aspect ratio.
-   Do not blindly crop the original either.
-   Adjust placement only after checking the actual PDF and KDP Print
    Previewer.
-   Do not automatically apply a rightward shift to every animal; test
    the position visually.
-   Do not add page numbers unless intentionally required. Page numbers
    were removed from the first book's coloring pages.

### Proportional placement formula

``` python
scale = min(PAGE_W / img_w, PAGE_H / img_h)

draw_w = img_w * scale
draw_h = img_h * scale

x = (PAGE_W - draw_w) / 2
y = (PAGE_H - draw_h) / 2
```

This preserves aspect ratio and centers the image. It does not stretch
the artwork.

If the source image already matches the page ratio and dimensions, it
can be drawn at page dimensions without additional scaling.

## 6. Intro pages need separate handling

The two intro pages are colorful images with decorative borders and
text. Handle them separately from the animal pages.

A proportional fit with a 0.25-inch inset was used as a starting point:

``` python
INTRO_INSET = 0.25 * inch

max_w = PAGE_W - 2 * INTRO_INSET
max_h = PAGE_H - 2 * INTRO_INSET

scale = min(max_w / img.width, max_h / img.height)

draw_w = img.width * scale
draw_h = img.height * scale

x = (PAGE_W - draw_w) / 2
y = (PAGE_H - draw_h) / 2
```

The 0.25-inch inset is **not a guarantee** of KDP acceptance. Inspect
the borders in Print Previewer. If flagged, test a slightly larger inset
such as 0.30 or 0.35 inches.

## 7. Example manuscript-generation script

This is a reusable starting point for the first book's page structure.
Update paths, animal list, and output name for future books.

``` python
from pathlib import Path
from PIL import Image, ImageOps
from reportlab.pdfgen import canvas
from reportlab.lib.utils import ImageReader
from reportlab.lib.units import inch
import zipfile
import tempfile

# File paths: files must already exist in /content
ORIGINAL_ZIP = "/content/90_animal_coloring_pages_2250x1350.zip"
NAME_PAGE = "/content/1st name page.png"
WELCOME_PAGE = "/content/2nd description page.png"

OUTPUT_PDF = "/content/My_Jungle_and_Wild_Animal_Friends_Manuscript.pdf"

# Exact interior page size
PAGE_W = 8.5 * inch
PAGE_H = 6.0 * inch

# Intro pages only; verify in KDP Previewer
INTRO_INSET = 0.25 * inch

# Start centered. Change only after checking a sample.
ANIMAL_SHIFT_X = 0.0 * inch

ANIMALS = [
    "01_lion_cub",
    "03_baby_elephant",
    "04_giant_panda",
    "05_kangaroo",
    "07_red_fox",
    "08_baby_giraffe",
    "09_koala",
    "10_tiger_cub",
    "11_polar_bear_cub",
    "12_monkey",
    "13_baby_zebra",
    "15_brown_bear_cub",
    "17_baby_camel",
    "19_sloth",
    "20_baby_deer_fawn",
    "22_hedgehog",
    "24_raccoon",
    "26_squirrel",
    "27_baby_rhino",
    "28_frog",
    "31_wolf_pup",
    "33_cheetah_cub",
    "35_red_panda",
    "39_meerkat",
    "42_chameleon",
    "43_baby_gorilla",
    "45_armadillo",
    "46_reindeer_calf",
    "50_skunk",
    "51_ring_tailed_lemur",
    "60_baby_bison_calf",
    "64_baby_moose",
    "66_fennec_fox",
    "67_baby_land_tortoise",
    "70_snow_leopard_cub",
    "71_wombat",
    "75_chipmunk",
    "80_porcupine",
    "81_badger",
    "82_arctic_fox",
    "84_baby_orangutan",
    "87_baby_jaguar",
    "88_quokka",
    "89_ferret",
    "32_llama"
]

for path in [ORIGINAL_ZIP, NAME_PAGE, WELCOME_PAGE]:
    if not Path(path).is_file():
        raise FileNotFoundError(f"Missing file: {path}")

def draw_intro_page(pdf, image_path):
    with Image.open(image_path) as im:
        im = ImageOps.exif_transpose(im).convert("RGB")

        max_w = PAGE_W - 2 * INTRO_INSET
        max_h = PAGE_H - 2 * INTRO_INSET

        scale = min(max_w / im.width, max_h / im.height)
        draw_w = im.width * scale
        draw_h = im.height * scale

        x = (PAGE_W - draw_w) / 2
        y = (PAGE_H - draw_h) / 2

        pdf.drawImage(
            ImageReader(im),
            x, y,
            width=draw_w,
            height=draw_h
        )

    pdf.showPage()

def draw_animal_page(pdf, image_path):
    with Image.open(image_path) as im:
        im = ImageOps.exif_transpose(im).convert("RGB")

        scale = min(PAGE_W / im.width, PAGE_H / im.height)
        draw_w = im.width * scale
        draw_h = im.height * scale

        x = (PAGE_W - draw_w) / 2 + ANIMAL_SHIFT_X
        y = (PAGE_H - draw_h) / 2

        pdf.drawImage(
            ImageReader(im),
            x, y,
            width=draw_w,
            height=draw_h
        )

    # No page number.
    pdf.showPage()

pdf = canvas.Canvas(
    OUTPUT_PDF,
    pagesize=(PAGE_W, PAGE_H)
)

with tempfile.TemporaryDirectory() as temp_dir:
    temp_dir = Path(temp_dir)

    with zipfile.ZipFile(ORIGINAL_ZIP, "r") as archive:
        archive.extractall(temp_dir)

    image_lookup = {}
    for path in temp_dir.rglob("*"):
        if path.suffix.lower() in [".png", ".jpg", ".jpeg"]:
            image_lookup[path.stem] = path

    # Page 1: ownership page
    draw_intro_page(pdf, NAME_PAGE)

    # Page 2: welcome page
    draw_intro_page(pdf, WELCOME_PAGE)

    # Animal page followed by a completely blank reverse page
    for index, animal in enumerate(ANIMALS, start=1):
        if animal not in image_lookup:
            raise FileNotFoundError(f"Animal image not found: {animal}")

        print(f"Processing {index}/{len(ANIMALS)}: {animal}")

        draw_animal_page(pdf, image_lookup[animal])
        pdf.showPage()  # intentionally blank reverse page

pdf.save()

expected_pages = 2 + (len(ANIMALS) * 2)
print("Manuscript created:", OUTPUT_PDF)
print("Expected page count:", expected_pages)
```

Expected page count for the first book: 92. For future books, ensure the
animal list and intended page structure match the printed count.

## 8. KDP cover dimensions --- first book

The first book's calculator returned:

  Setting                            Value
  ------------------ ---------------------
  Binding                        Paperback
  Interior                  Standard color
  Paper                              White
  Trim size                 8.5 × 6 inches
  Page count                            92
  Full-wrap width        **17.457 inches**
  Full-wrap height         **6.25 inches**
  Spine width             **0.207 inches**
  Spine safe area      0.082 × 5.75 inches
  Bleed                       0.125 inches
  Margin                      0.125 inches
  Barcode margin               0.25 inches

These dimensions belong to the first book's settings. **Never assume
they apply to another title.**

For every new book:

1.  Finalize the interior PDF.
2.  Confirm the exact final page count.
3.  Open the current KDP Cover Calculator.
4.  Select binding, interior type, paper, trim size, and reading
    direction.
5.  Enter the final page count.
6.  Calculate dimensions.
7.  Download the current PDF/PNG template.
8.  Use the template for assembly and validation.

Spine width changes with page count and paper type.

## 9. Assemble the full-wrap cover from three panels

The cover may be prepared as three separate images:

-   Back cover.
-   Spine.
-   Front cover.

The assembled order is:

``` text
LEFT                  CENTER            RIGHT
Back cover            Spine             Front cover
```

Use the current KDP template to get exact boundaries. Do not guess the
spine position.

### Avoid the distortion problem

The first cover attempts were stretched because artwork was forced into
incorrect dimensions or panel regions.

-   Preserve each panel's aspect ratio.
-   Use exact template-derived panel boundaries.
-   Do not stretch the complete cover to an arbitrary aspect ratio.
-   Do not place front artwork in the back panel.
-   Do not guess spine width.
-   If an image's aspect ratio does not fit its panel, revise the
    artwork or layout instead of stretching it.
-   Keep the template as a guide layer during assembly, but do not
    include visible guide lines in the exported PDF.

Conceptual assembly:

``` python
# Pseudocode: dimensions and coordinates must come from current KDP template.
full_cover = Image.new("RGB", (FULL_WIDTH_PX, FULL_HEIGHT_PX))

full_cover.paste(back_cover, (BACK_X, BACK_Y))
full_cover.paste(spine, (SPINE_X, SPINE_Y))
full_cover.paste(front_cover, (FRONT_X, FRONT_Y))
```

Do not use guessed coordinate values.

## 10. Barcode handling

The first cover design had a barcode/ISBN placeholder. KDP can add its
own barcode when the applicable KDP ISBN option is selected.

For future projects:

-   Do not generate a barcode in the cover artwork if KDP supplies it.
-   Leave the lower-right back-cover barcode area clear.
-   If a placeholder exists, remove the full white rectangle, ISBN text,
    barcode lines, digits, and border.
-   Reconstruct the background naturally.
-   Do not add a fake barcode or placeholder ISBN.
-   Check the ISBN/barcode option in KDP before export.

## 11. Exporting the full-wrap cover as a one-page PDF

The cover PDF must be one page at the exact physical dimensions returned
by the current KDP calculator.

Example for the first book only:

``` python
from reportlab.pdfgen import canvas
from reportlab.lib.utils import ImageReader
from reportlab.lib.units import inch
from PIL import Image

COVER_IMAGE = "/content/full_wrap_cover.png"
COVER_PDF = "/content/My_Jungle_Wild_Animal_Friends_Cover.pdf"

# First book values only. Recalculate for each new title.
COVER_WIDTH_IN = 17.457
COVER_HEIGHT_IN = 6.25

page_w = COVER_WIDTH_IN * inch
page_h = COVER_HEIGHT_IN * inch

with Image.open(COVER_IMAGE) as im:
    im = im.convert("RGB")

    expected_w = round(COVER_WIDTH_IN * 300)
    expected_h = round(COVER_HEIGHT_IN * 300)

    if im.size != (expected_w, expected_h):
        raise ValueError(
            f"Cover image is {im.size}; expected "
            f"{(expected_w, expected_h)} pixels at 300 DPI. "
            "Do not stretch automatically. Check the KDP template."
        )

    pdf = canvas.Canvas(COVER_PDF, pagesize=(page_w, page_h))
    pdf.drawImage(
        ImageReader(im),
        0, 0,
        width=page_w,
        height=page_h
    )
    pdf.showPage()
    pdf.save()

print("Cover PDF created:", COVER_PDF)
```

This example intentionally stops if the image dimensions do not match.
Do not silently stretch a cover to force it into the PDF.

## 12. KDP Print Previewer checks

A PDF opening successfully does not mean KDP will accept it. Use Print
Previewer for both uploads.

### Interior checklist

-   [ ] Trim size is correct.
-   [ ] Every page has identical dimensions.
-   [ ] Page 1 is ownership page.
-   [ ] Page 2 is welcome page.
-   [ ] Animal pages are in the intended order.
-   [ ] Every animal illustration has a blank reverse page.
-   [ ] Blank pages contain no accidental content.
-   [ ] Images are not stretched.
-   [ ] Important artwork is not cut off.
-   [ ] Intro borders are inside safe margins.
-   [ ] No unwanted page numbers.
-   [ ] No unnecessary extra white margins.
-   [ ] Check beginning, middle, and end pages.

### Cover checklist

-   [ ] Cover is uploaded separately from manuscript.
-   [ ] Back, spine, and front are in the correct order.
-   [ ] Spine width matches current calculator.
-   [ ] Front title is inside safe area.
-   [ ] Back-cover text is inside safe area.
-   [ ] Background extends to required bleed.
-   [ ] No critical details cross trim/fold lines.
-   [ ] Barcode area is clear if KDP supplies barcode.
-   [ ] No barcode placeholder or fake ISBN.
-   [ ] No stretching or distortion.
-   [ ] No visible template guides.
-   [ ] Cover PDF has one page and exact dimensions.

### Common warning meanings

-   **"This image is outside the margins."** Some image content extends
    beyond a safe area. Inspect the actual page and adjust only that
    content; do not blindly shrink every page.
-   **Fonts not embedded.** KDP may embed fonts during processing.
    Inspect the rendered proof to confirm appearance.
-   **Different page sizes.** Make every manuscript page the same exact
    trim dimensions.
-   **Cover/spine dimension errors.** Recalculate using final page count
    and current paper/interior settings.

## 13. Pricing record

The first book's Amazon.com pricing screen showed:

  Item                           Amount
  ------------------- -----------------
  List price                \$14.99 USD
  Printing cost                  \$4.70
  Royalty rate                      60%
  Estimated royalty     \$4.30 per sale

Calculation: `$14.99 × 60% − $4.70 = $4.294`, approximately `$4.30`.

This is the first book's displayed estimate for Amazon.com. Other
marketplaces may have converted prices, local print costs, tax/VAT
treatment, and different royalty amounts. Recheck the live KDP pricing
page for every new book.

## 14. Mistakes and prevention

  -----------------------------------------------------------------------
  Mistake                 Cause                   Prevention
  ----------------------- ----------------------- -----------------------
  Artwork looked too      Extra white canvas      Start from original
  small                   added to source images  image; test one page

  Image was stretched     Width and height forced Preserve aspect ratio
                          independently           

  Intro pages triggered   Decorative border too   Use safe inset and
  margin warning          close to trim           inspect preview

  Intro pages were        Code relied on upload   Use explicit filenames
  reversed                order                   

  Cover was distorted     Wrong dimensions or     Use current KDP
                          forced scaling          template

  Spine did not align     Spine width guessed or  Recalculate after final
                          reused                  page count

  Barcode box appeared on Placeholder generated   Leave KDP barcode area
  cover                   in artwork              clear

  Page numbers were       Numbers added to        Omit unless required
  intrusive               coloring pages          

  PDF passed local        KDP checks safe         Always use Print
  inspection but failed   margins, trim, bleed,   Previewer
  KDP                     cover geometry          

  Page count was wrong    Blank reverse pages not Calculate structure
                          counted                 before cover design
  -----------------------------------------------------------------------

## 15. Recommended sequence for every future book

1.  Choose theme and target age.
2.  Curate and finalize animal list.
3.  Generate consistent animal illustrations.
4.  Inspect every original image.
5.  Generate two intro pages and proofread their text.
6.  Create a one-image PDF test with no extra margin canvas.
7.  Inspect the test PDF and KDP preview.
8.  Build the complete manuscript.
9.  Verify page count and blank reverse pages.
10. Upload manuscript and resolve Print Previewer errors.
11. Calculate cover dimensions using the final page count.
12. Prepare back, spine, and front panels.
13. Remove barcode placeholder if KDP supplies its barcode.
14. Assemble full wrap using exact template boundaries.
15. Export a single-page cover PDF at exact dimensions.
16. Upload cover separately and inspect Print Previewer.
17. Confirm list price, print cost, and royalty.
18. Approve only after both previews are correct.
19. Archive source images, scripts, templates, and final PDFs.

## 16. Reusable final sign-off

### Manuscript

-   [ ] Correct trim size and orientation.
-   [ ] Identical page dimensions throughout.
-   [ ] Correct intro-page order.
-   [ ] Correct animal order.
-   [ ] Blank reverse pages correctly placed.
-   [ ] Correct total page count.
-   [ ] No accidental stretch or crop.
-   [ ] No unnecessary added margins.
-   [ ] No page numbers unless intended.
-   [ ] No unresolved KDP Previewer errors.

### Cover

-   [ ] Current KDP calculator used.
-   [ ] Final page count used for spine calculation.
-   [ ] Exact full-wrap dimensions.
-   [ ] Back/spine/front in correct order.
-   [ ] No stretching.
-   [ ] Correct bleed and safe areas.
-   [ ] Barcode area handled correctly.
-   [ ] One-page PDF.
-   [ ] No unresolved KDP Previewer errors.

### Archive

-   [ ] Original animal images.
-   [ ] Selected animal list.
-   [ ] Intro-page source images.
-   [ ] Cover panel source images.
-   [ ] KDP template.
-   [ ] Manuscript-generation script.
-   [ ] Cover-assembly/export script.
-   [ ] Final manuscript PDF.
-   [ ] Final cover PDF.
-   [ ] Page count and pricing record.

## 17. Most important lesson

**Do not batch-process before validating a sample.**

Test the complete path with one animal image, one intro page, and one
cover assembly. Confirm dimensions and placement in the PDF and KDP
Print Previewer first. Only then apply the verified settings to the full
book.
