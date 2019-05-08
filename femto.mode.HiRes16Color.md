# HiRes16Color

## Summary

A framebuffer-based mode with a 220x176 resolution and a 16-color palette.

## Initialization
`HiRes16Color screen = new HiRes16Color( font );`
** Draft API - Constructor signature might change to `HiRes16Color( pointer font, pointer palette )` **

When instancing a screen, it's best to set references to whatever other screen modes to null first, as there might not be enough RAM to store both framebuffers simultaneously:

```cpp
HiRes16Color screen = new HiRes16Color( font );
screen = null;
screen = new HiRes16Color( font );
```

## Operations
In all operations, unless stated otherwise, the upper nibble of a color byte is ignored.

- `screen.clear( byte color )` 

Fills the entire screen with the specified color.

- `screen.setPixel( uint x, uint y, byte color )` 

Plots a pixel in the framebuffer. Does not take camera offset into consideration.

- `screen.fillTriangle( int x0, int y0,
                        int x1, int y1,
                        int x2, int y2,
                        byte color )` 

Draws a filled triangle.

- `screen.drawHLine( uint x, uint y, uint w, byte color )` 

Draws a horizontal line `w` pixels wide.

- `screen.flush()`

Copies the framebuffer data to the LCD.