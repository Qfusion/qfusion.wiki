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
#header-top {
    position: fixed;
    top: 0dp; left: 0dp;
    width: 100%;
    height: 64dp;
    ninep-decorator: ninepatch;
    ninep-src: /ui/baseui/gfx/logo;
    ninep-coords: 0 0 0 1;
    ninep-size: 0 0 0 512dp;
}
```