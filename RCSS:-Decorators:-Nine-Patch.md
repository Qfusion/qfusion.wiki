The 'ninep' decorator works like a ['tiled-box' decorator](../RCSS%3A%20Decorators%3A%20Tiled%20box) but takes a single image as input.

*ninep-src*

Property | Comment |
--- | ---
Value: | \<string\>
Initial: | not defined
Percentages: | N/A

This property defines the name (and, for file sources, the relative path) of the source image.

*ninep-coords-top*, *ninep-coords-right*, *ninep-coords-bottom*, *ninep-coords-left*

Property | Comment |
--- | ---
Value: | \<number\> \| \<px\>
Initial: | not defined
Percentages: | N/A

Offsets to the center part of texture from the corresponding edge. Use 'px' to specify an absolute offset in pixels.

*ninep-size-top*, *ninep-size-right*, *ninep-size-bottom*, *ninep-size-left*

Property | Comment |
--- | ---
Value: | \<number\>
Initial: | auto
Percentages: | N/A

Negative sizes make the dimensions be calculated from the centre, not the edges.

Usage example:

```css
ninep-decorator: ninepatch;
ninep-src: /ui/porkui/gfx/controls/button;

/* offset to the center part of texture from the corresponding edge */
/* ninep-coords-top: 4px; */
ninep-coords-top: 0.125;
ninep-coords-right: 0.125;
ninep-coords-bottom: 0.0625;
ninep-coords-left: 0.25;

/* shortcut */
ninep-coords: 0.125 0.25 0.9375 0.875;

/* size of the border on the element (> 0 - from edges, < 0 - from centre) */
/* ninep-size-top: auto; */
ninep-size-top: 4px;
ninep-size-right: 4px;
ninep-size-bottom: 2px;
ninep-size-left: 8px;

/* shortcut */
ninep-size: 4px 4px 2px 8px;
```