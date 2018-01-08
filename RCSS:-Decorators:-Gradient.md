The 'gradient' decorator can render a color gradient.

*gradient-dir*

Property | Comment |
--- | ---
Value: | horizontal \| vertical
Initial: | vertical
Percentages: | N/A

*gradient-start*

Starting color (left or top)

Property | Comment |
--- | ---
Value: | \<colour\>
Initial: | N/A
Percentages: | N/A

*gradient-end*

Ending color (right or bottom)

Property | Comment |
--- | ---
Value: | \<colour\>
Initial: | N/A
Percentages: | N/A

*gradient*

A shorthand property for setting gradient-src, gradient-start and gradient-end.

Usage examples:

```css
#header {
    grad-decorator: gradient;
    grad-dir: horizontal;
    grad-start: #ff00ff;
    grad-end: #00ff00;
}
```

```css
#header {
    grad-decorator: gradient;
    grad-gradient: horizontal #ff00ff #00ff00;
}
```