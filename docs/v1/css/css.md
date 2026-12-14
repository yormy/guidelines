# Hardcoded color values
Do not use hardcoded color values in scss/css
only use variable names (--name)

# Color Variable Names
Do not use defined color names as variables names. This makes it really confusing when changing the colors
Name the colors based on their usage, not based on the color
```
// BAD
--blue-100: blue

.sea {
 color: var(--blue-100)
}
// GOOD
--sea-100: navy
--air-100: blue

.sea {
 color: var(--sea-100)
}
```

# Color Tones
use -100 for the base color, and then a lightness percentage down.
so -100 is always the darkest color and --10 is always a lighter version
```
--blue-100: #003366; /* 100% (Base color) */
--blue-90: #334d80;  /* 90% */
--blue-80: #667fb3;  /* 80% */
--blue-70: #99b3cc;  /* 70% */
--blue-60: #cce0e6;  /* 60% */
```


# Precompiler
Always use SCSS files to allow for inheritance and scoping

# Variables (snake casing)
Use -- Variables When:
Dynamic, Runtime Styling: CSS variables are better when you need styles that can change at runtime. For example, switching themes (like dark/light mode) or adjusting based on JavaScript without recompiling.
Especially for colors
```
:root {
  --main-bg-color: white;
}
.dark {
  --main-bg-color: black;
}
```

Use $ Variables When:
Static and Unchanging Styles: Use $ for values that are unlikely to change at runtime, like breakpoints, fonts, and sizes.

```
$main-bg-color: white;

body {
  background-color: $main-bg-color;
}
```

# Naming
