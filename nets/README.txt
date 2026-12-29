ONE SHEET, SIX BOXES

Each PDF shows the complete polyomino and an enlarged detail on page 1.
The remaining pages are numbered strips for a template. All drawings
are vectors. The same grid scale is used on every template page.

Print the strips single-sided on landscape US Letter or A4 at actual
size (100%). Turn off "Fit" or "Shrink to printable area". Measure
the 50 mm line on a test page. Each square should be 3 mm wide.
Trim each strip on all four dashed edges. Work from START to END. The right
end of each strip overlaps the left end of the next. Align the matching
pair of crosses above and below the net at each numbered join. Holding
both pieces up to a light helps. The outline repeats over 18 mm at the
join. Trace onto a single sheet and cut the dark boundary. The faint
lines are a reference grid. Creases depend on which box you choose.
Use the viewer links below to see the individual foldings.

COORDINATES

Each file is UTF-8 CSV, with header x,y. The coordinates are signed
integers in the viewer's flat grid. One unit is the side of a square.
Use x to the right and y upward. The PDF rotates the entire sheet
to run lengthwise across the page, without stretching or reflecting it.

*-squares.csv lists one row for every occupied square. The row x,y
represents the square [x,x+1] by [y,y+1]. These are the same coordinates
as in the viewer. For the 5032 sheet add (420,162) to obtain the coordinates
in the companion Lean archive.

*-boundary.csv gives the closed outline as a counterclockwise walk.
Connect consecutive rows with straight segments. Each step goes one
grid unit. The last row repeats the first vertex. There are no internal
cuts. The two 5038 outlines are different sheets for the same six boxes.

VIEWER LINKS

5032-joined-runs
https://galenpickard.github.io/six-box-nets/six-box-explorer.html?net=deep

5038-joined-runs
https://galenpickard.github.io/six-box-nets/six-box-explorer.html?net=thin&outline=joined

5038-turning-tabs
https://galenpickard.github.io/six-box-nets/six-box-explorer.html?net=thin

10258-long-strip
https://galenpickard.github.io/six-box-nets/six-box-explorer.html?net=long

Generated with GPT-Ada, the first model available through OpenAI Voyager.
