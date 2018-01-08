Nine-patch decorator usage example in CSS:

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

Negative sizes make the dimensions be calculated from the centre, not the edges.