The `term` library largely follows that of http://computercraft.info/wiki/Term_(API)[normal ComputerCraft], though with some notable additions:

== `term` library
 * <<setPaletteColourFloat, `term.setPaletteColour`>>
 * <<getPaletteColour, `term.getPaletteColour`>>

[#setPaletteColourFloat]
=== `term.setPaletteColor(color:number, r:number, g:number, b:number)`
=== `term.setPaletteColour(color:number, r:number, g:number, b:number)`

Set the palette for a terminal colour. All channels (`r`, `g` and `b`) must be between 0 and 1 inclusive.

[source,lua]
----
-- Changes the blue colour to be a shade of purple
term.setPaletteColour(colours.blue, 0.6, 0.3, 0.9)
----

[#setPaletteColourHex]
=== `term.setPaletteColor(color:number, code:number)`
=== `term.setPaletteColour(color:number, code:number)`

Set the palette for a terminal colour. The colour `code` is a 24-bit RGB value, which is best expressed as a 6-digit hexadecimal number (as commonly seen in image editors and CSS colours).

[source,lua]
----
-- Changes the blue colour to be the same shade of purple as seen above
term.setPaletteColour(colours.blue, 0x994ce5)
----


[#getPaletteColour]
=== `term.getPaletteColor(colour:number): number, number, number`
=== `term.getPaletteColour(colour:number): number, number, number`

Returns the current palette colour for a given terminal colour. This returns three numbers between 0 and 1, representing the red, green and blue intensities of this colour. These will be identical to the arguments provided to <<setPaletteColourFloat, `term.setPaletteColour`>>.

If needed, you can use `colours.rgb8` to convert these channels into a single hexadecimal digit.

[source,lua]
----
-- Fetch the palette colour for the blue terminal colour
local r, g, b = term.getPaletteColor(colors.blue)

-- This should display `0.6, 0.3, 0.9`, as that is what we changed it to earlier.
print(r, g, b) 

-- Convert it to a single number and display as hex.
print(("%6x"):format(colours.rgb8(r, g, b)))
----
