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
`screen.clear( byte color )`
The upper color nibble is ignored.

`screen.setPixel( uint x, uint y, byte color )`
The upper color nibble is ignored. Does not take camera offset into consideration.
