# Smear lab site

The site is live at <https://smear-lab.github.io/>. GitHub Pages serves the `main`
branch from the repository root. As a result, the content that you commit to `main`
is the site.

## How it works

The site is seven hand-written HTML files and one stylesheet. It has no framework,
no build step, and no `npm install`. To change a word, open the file and change
the word.

    index.html          home
    research.html       the four research areas
    people.html         PI, lab members, alumni
    publications.html   full list, DOI links
    outreach.html       NICE in Neuro
    join.html           openings
    contact.html        address, links
    style.css           every rule for every page

`static/media/` contains the images. The other files below `static/` remain from
the previous React version of the site. At this time, nothing refers to them.
You can delete them at any time.

## Logos and image sources

The two affiliation logos are in the footer of each page. The two logos use the
same method: black artwork on a transparent ground, which CSS inverts for night
mode.

    static/media/uo-logo.svg    UO's own file, the one ion.uoregon.edu serves.
                                It ships white for the UO green bar, so the
                                fill was changed to near-black. That is a
                                one-colour treatment, not a redraw.
    static/media/ion-logo.png   From Matt's ion_logo.png, which is white
                                artwork on opaque black. Converted so the
                                black box becomes transparent.

To replace one of the logos, put a new file at the same path. The CSS continues to
work. If UO Communications asks for a specific approved lockup, replace the file
with that lockup.

The repository keeps the originals adjacent to these files. `riley.mat` (the
palette) and `ion_logo.png` are committed, because they record the sources and are
very small. `matt_wyoming.png` is 7.5 MB, and git ignores it. The site uses the
64 KB crop, `static/media/matt_wyoming.jpg`.

## The one thing to watch

The masthead and the `<nav class="main">` block are **duplicated in all seven
pages**. If you add a page or rename a nav item, edit all seven. That is the
cost of a site with no build step. This cost is less than the cost of the
alternative. The alternative was a compiled React bundle, and its source does not
exist anywhere at this time.

In the nav, `aria-current="page"` on the link of a page marks that page as the
current page. CSS draws the brackets around the link, so do not type them in the
HTML.

## Editing

This is the easy method to edit words, not markup:

    python3 edit.py

That command opens <http://localhost:8787>. Click into a text and type. You see
the real page with the real stylesheet, because the server serves the real page.
Cmd+S writes the page back to the HTML file. Use the bar at the bottom to go to a
different page.

The tool has some deliberate limits. You can edit only the contents of `<main>`.
The masthead, nav and footer are duplicated in all seven pages. An edit to one
copy here would make the copies different, with no message.

The tool injects the editing chrome into the HTTP response and never writes it
into the files. As a result, no part of the tool can get to the live site. When
you save, the tool sanitises the posted markup:

- It strips inline styles.
- It unwraps disallowed tags.
- It keeps the comments in the files.

A save with no edits does not change the seven pages. A check confirms this, so it
is not an assumption.

**Images.** To add a photo, drag it onto the page. If you drop it on the entry of
a person, it replaces the photo of that person, square-cropped to 500px. If you
drop it in a different location, it becomes a figure with a caption. The maximum
size of the long side of the figure is 1200px. In the two cases, the tool resizes
the photo on input. As a result, a 1.7 MB phone photo becomes about 76 KB and is
not published at full size. During this step, the tool asks you for alt text. This is
not optional politeness: the accessibility standard UO applies is WCAG 2.1 AA.

An image goes **where you drop it**, between the blocks on the two sides of that
location, not at the end of the page.

Click an image to see its toolbar. With the toolbar, you can:

- move the image up or down
- put it left (text wraps right), right, or on its own line
- set its size to small, medium or large
- replace it
- edit the alt text
- remove it

**Site-wide.** The masthead glyphs, the tagline and the affiliation line are
identical on all seven pages. Thus they are outside the editable area on purpose.
The "Site-wide" button edits all seven at the same time. This includes the meta
description, which contains the tagline again.

To undo, use git. `git diff` shows what a save did, and `git checkout -- <file>`
discards it.

**What the editor still does not reach**, by design: the nav labels, the
colour-bar caption, the footer logos, and all content in `style.css`. These items
are structural, or the pages share them in such a way that a deliberate edit of
all seven files is necessary.

To preview the site without the editing chrome:

    python3 -m http.server 8123

Then open <http://localhost:8123>. If you open the files directly with `file://`,
this also works in most cases. But a real server operates as GitHub Pages does.

To publish, use only this command:

    git add -A && git commit -m "..." && git push

The live site updates in approximately one minute.

## Design notes

Each chromatic value comes from `riley.mat`, which contains seven colours:

    #0195c3 cyan      #a983b4 muted violet   #3167d1 blue
    #c990d4 orchid    #6bb36a green          #395a7d slate    #fee098 gold

Day mode has these colours:

- a white ground
- a lavender title
- blue headings and links
- slate for secondary text and the current-page nav marker
- gold note boxes

Night mode has a black ground, a gold title and gold links, cyan headings, and
violet secondary text. The site deliberately does not use the green.

Matt selected the lavender for the day title. Its contrast on white is 3.2:1.
This is more than the 3:1 minimum for large text, but less than the 4.5:1 minimum
for all other text. Thus use it on the 2.1em h1 and not on smaller text. Links in
the gold note boxes have their own colour (`--panellink`). The reason is that the
usual blue gets only 4.1:1 against that background.

No colour other than these seven must appear. The top of `style.css` declares the
neutral grounds and each colour role as custom properties. Thus, to change the
scheme, edit that one block. The contrast values come from measurements, not from
assumptions. If you change a colour, measure its contrast again.

The button in the header changes the mode and keeps the selection in
`localStorage`. A first-time visitor gets the mode that the operating system of
the visitor prefers.

The gradient bar under the header is Matt's own ramp, from `mycubehelix.mat`:

    1 - CubeHelix(256, 0.5, -1, 1.5, 1.0)

The CSS stops are samples at 25 points directly from that file. Thus they are the
colormap itself, not an approximation of it. A check of the formula against the
file came first, and the formula reproduces the file exactly.

Because the ramp is the inverse, it goes from white to black, not from black to
white. For this reason, the bar has a hairline border. Without the border, the
left end would disappear on the white page, and the right end would disappear on
the black page. The border shows where the bar starts and stops, and it does not
change a colour in the bar.

The bar is also the only location on the site where green and pink appear,
because a cubehelix ramp goes through the hues by construction. That is the
scheme. It is a deliberate choice, not an oversight.

All text is Arial, by house rule. The full stylesheet has exactly one
`font-family` declaration, on `body`. Do not add a different one. The contrast
between serif and monospace is not available. As a result, small labels use
letter-spacing, weight, and small caps to be different. Small labels are the nav,
the role line below a name, publication years, and tags.

The house style for all text here is: no em-dashes, sentence case, "by mice"
rather than "in mice". The paper titles on `publications.html` agree exactly with
the printed titles, and they are deliberately exempt.

## Still to fill in

Search the HTML for `TODO` and for `class="todo"`. The style of the `todo` spans
makes unfinished text visible on the page, so it is not hidden in a comment. These
are the current gaps:

- alumni years and destinations
- the project line of Lila Kaye
- the credit for the Huestis Hall painting
- postdoc openings
- journal club details
- news items
