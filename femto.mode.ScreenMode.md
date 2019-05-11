## Summary

Abstract base class for all femto screen modes. Don't instance this directly.

## Derivations

- [femto.mode.HiRes16Color](femto.mode.HiRes16Color)

## Methods

- `screen.fps()`

Returns an int with the average framerate. It is inaccurate for the first 64 frames.

- `screen.setTextPosition( float x, float y )`

Sets the coordinates for text drawing.

- `screen.setTextColor( int color )`

Sets the color used for text drawing.

- `screen.width()`

Returns the width of the screen in pixels (varies per screen mode).

- `screen.height()`

Returns the height of the screen in pixels (varies per screen mode).

- `screen.print( String text )`

Draws text using the current font at the coordinates specified by `setTextPosition`.

- `screen.print( uint number )`

Draws number using the current font at the coordinates specified by `setTextPosition`.
