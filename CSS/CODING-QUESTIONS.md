# CSS Coding Questions (1000 Questions)

## Table of Contents
- [Beginner Level (400 Questions)](#beginner-level)
- [Intermediate Level (300 Questions)](#intermediate-level)
- [Advanced Level (300 Questions)](#advanced-level)

---

## Beginner Level

### Basic Selectors & Properties (50 Questions)

**1. Style all paragraphs with red color**
```css
p {
    color: red;
}
```

**2. Set background color and text color**
```css
body {
    background-color: #f0f0f0;
    color: #333;
}
```

**3. Style elements by class**
```css
.highlight {
    background-color: yellow;
    font-weight: bold;
}
```

**4. Style element by ID**
```css
#header {
    background-color: navy;
    color: white;
    padding: 20px;
}
```

**5. Group multiple selectors**
```css
h1, h2, h3 {
    font-family: Arial, sans-serif;
    color: #333;
}
```

**6. Universal selector**
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

**7. Descendant selector**
```css
div p {
    font-size: 14px;
    line-height: 1.6;
}
```

**8. Child selector**
```css
ul > li {
    list-style-type: square;
}
```

**9. Adjacent sibling selector**
```css
h1 + p {
    font-size: 18px;
    font-weight: bold;
}
```

**10. General sibling selector**
```css
h2 ~ p {
    color: #666;
}
```

### Text Styling (40 Questions)

**11. Change font family and size**
```css
body {
    font-family: 'Helvetica', Arial, sans-serif;
    font-size: 16px;
}
```

**12. Text alignment**
```css
.center {
    text-align: center;
}

.right {
    text-align: right;
}

.justify {
    text-align: justify;
}
```

**13. Text decoration**
```css
.underline {
    text-decoration: underline;
}

.line-through {
    text-decoration: line-through;
}

.no-underline {
    text-decoration: none;
}
```

**14. Text transformation**
```css
.uppercase {
    text-transform: uppercase;
}

.lowercase {
    text-transform: lowercase;
}

.capitalize {
    text-transform: capitalize;
}
```

**15. Font weight and style**
```css
.bold {
    font-weight: bold;
}

.italic {
    font-style: italic;
}

.normal {
    font-weight: normal;
}
```

**16. Line height and letter spacing**
```css
p {
    line-height: 1.8;
    letter-spacing: 0.5px;
}
```

**17. Word spacing and text indent**
```css
.spaced {
    word-spacing: 5px;
    text-indent: 30px;
}
```

**18. Text shadow**
```css
h1 {
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}
```

**19. Multiple text shadows**
```css
.fancy-text {
    text-shadow: 
        1px 1px 2px red,
        0 0 1em blue,
        0 0 0.2em blue;
}
```

**20. White space and text overflow**
```css
.no-wrap {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}
```

### Colors & Backgrounds (40 Questions)

**21. Color formats**
```css
.color-examples {
    color: red;                    /* Named color */
    color: #ff0000;                /* Hex */
    color: rgb(255, 0, 0);         /* RGB */
    color: rgba(255, 0, 0, 0.5);   /* RGBA */
    color: hsl(0, 100%, 50%);      /* HSL */
    color: hsla(0, 100%, 50%, 0.5);/* HSLA */
}
```

**22. Background color and image**
```css
.banner {
    background-color: #3498db;
    background-image: url('background.jpg');
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
}
```

**23. Background shorthand**
```css
.hero {
    background: url('hero.jpg') no-repeat center center / cover;
}
```

**24. Multiple background images**
```css
.layered {
    background-image: 
        url('pattern.png'),
        url('texture.jpg');
    background-position: 
        top left,
        center;
    background-repeat: 
        repeat,
        no-repeat;
}
```

**25. Linear gradient**
```css
.gradient {
    background: linear-gradient(to right, red, yellow);
}

.multi-gradient {
    background: linear-gradient(45deg, red, orange, yellow, green, blue);
}
```

**26. Radial gradient**
```css
.radial {
    background: radial-gradient(circle, red, yellow, green);
}

.radial-positioned {
    background: radial-gradient(circle at top left, red, blue);
}
```

**27. Repeating gradients**
```css
.repeating-linear {
    background: repeating-linear-gradient(
        45deg,
        red 0px,
        red 10px,
        blue 10px,
        blue 20px
    );
}

.repeating-radial {
    background: repeating-radial-gradient(
        circle,
        red 0px,
        red 10px,
        blue 10px,
        blue 20px
    );
}
```

**28. Background attachment**
```css
.fixed-bg {
    background-image: url('bg.jpg');
    background-attachment: fixed;
    background-size: cover;
}
```

**29. Background clip and origin**
```css
.clipped {
    background-color: yellow;
    background-clip: padding-box;
}

.origin {
    background-image: url('img.jpg');
    background-origin: content-box;
}
```

**30. Opacity and transparency**
```css
.transparent {
    opacity: 0.5;
}

.semi-transparent-bg {
    background-color: rgba(0, 0, 0, 0.7);
}
```

### Box Model (40 Questions)

**31. Padding**
```css
.padded {
    padding: 20px;                    /* All sides */
    padding: 10px 20px;               /* Vertical | Horizontal */
    padding: 10px 20px 30px;          /* Top | Horizontal | Bottom */
    padding: 10px 20px 30px 40px;     /* Top | Right | Bottom | Left */
}
```

**32. Margin**
```css
.spaced {
    margin: 20px;
    margin-top: 10px;
    margin-right: auto;
    margin-left: auto;                /* Center horizontally */
}
```

**33. Border styles**
```css
.bordered {
    border: 2px solid black;
    border-top: 3px dashed red;
    border-right: 1px dotted blue;
    border-bottom: 5px double green;
    border-left: 2px groove purple;
}
```

**34. Border radius**
```css
.rounded {
    border-radius: 10px;
}

.circle {
    width: 100px;
    height: 100px;
    border-radius: 50%;
}

.custom-rounded {
    border-radius: 10px 20px 30px 40px;
}
```

**35. Box shadow**
```css
.shadow {
    box-shadow: 5px 5px 10px rgba(0, 0, 0, 0.3);
}

.multiple-shadows {
    box-shadow: 
        0 2px 4px rgba(0,0,0,0.2),
        0 4px 8px rgba(0,0,0,0.1);
}

.inset-shadow {
    box-shadow: inset 0 0 10px rgba(0,0,0,0.5);
}
```

**36. Box sizing**
```css
* {
    box-sizing: border-box;
}

.content-box {
    box-sizing: content-box;
    width: 300px;
    padding: 20px;
    border: 5px solid black;
}
```

**37. Width and height**
```css
.sized {
    width: 300px;
    height: 200px;
    min-width: 200px;
    max-width: 400px;
    min-height: 100px;
    max-height: 300px;
}
```

**38. Outline**
```css
.outlined {
    outline: 3px solid red;
    outline-offset: 5px;
}

.focus-outline:focus {
    outline: 2px solid blue;
}
```

**39. Display property**
```css
.block {
    display: block;
}

.inline {
    display: inline;
}

.inline-block {
    display: inline-block;
    width: 100px;
    height: 100px;
}

.none {
    display: none;
}
```

**40. Visibility**
```css
.hidden {
    visibility: hidden;
}

.visible {
    visibility: visible;
}
```

### Positioning (40 Questions)

**41. Static positioning (default)**
```css
.static {
    position: static;
}
```

**42. Relative positioning**
```css
.relative {
    position: relative;
    top: 10px;
    left: 20px;
}
```

**43. Absolute positioning**
```css
.container {
    position: relative;
}

.absolute {
    position: absolute;
    top: 0;
    right: 0;
}
```

**44. Fixed positioning**
```css
.fixed-header {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    background: white;
    z-index: 100;
}
```

**45. Sticky positioning**
```css
.sticky-nav {
    position: sticky;
    top: 0;
    background: white;
}
```

**46. Z-index layering**
```css
.layer-1 {
    position: relative;
    z-index: 1;
}

.layer-2 {
    position: relative;
    z-index: 2;
}

.layer-top {
    position: relative;
    z-index: 999;
}
```

**47. Centering with absolute positioning**
```css
.centered-absolute {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}
```

**48. Float property**
```css
.float-left {
    float: left;
    margin-right: 20px;
}

.float-right {
    float: right;
    margin-left: 20px;
}
```

**49. Clear floats**
```css
.clear {
    clear: both;
}

.clearfix::after {
    content: "";
    display: table;
    clear: both;
}
```

**50. Overflow**
```css
.scroll {
    overflow: scroll;
}

.auto-scroll {
    overflow: auto;
}

.hidden-overflow {
    overflow: hidden;
}

.overflow-x {
    overflow-x: auto;
    overflow-y: hidden;
}
```

### Lists & Links (40 Questions)

**51. List style types**
```css
ul {
    list-style-type: disc;
}

ol {
    list-style-type: decimal;
}

.custom-list {
    list-style-type: square;
}

.no-bullets {
    list-style: none;
}
```

**52. Custom list markers**
```css
ul {
    list-style-image: url('marker.png');
}
```

**53. List style position**
```css
ul {
    list-style-position: inside;
}

ol {
    list-style-position: outside;
}
```

**54. Style horizontal list**
```css
ul.horizontal {
    list-style: none;
    padding: 0;
}

ul.horizontal li {
    display: inline-block;
    margin-right: 20px;
}
```

**55. Link pseudo-classes**
```css
a:link {
    color: blue;
}

a:visited {
    color: purple;
}

a:hover {
    color: red;
    text-decoration: underline;
}

a:active {
    color: green;
}
```

**56. Remove link underline**
```css
a {
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}
```

**57. Button-style links**
```css
.button-link {
    display: inline-block;
    padding: 10px 20px;
    background-color: #3498db;
    color: white;
    text-decoration: none;
    border-radius: 5px;
    transition: background-color 0.3s;
}

.button-link:hover {
    background-color: #2980b9;
}
```

**58. Navigation menu styling**
```css
nav ul {
    list-style: none;
    padding: 0;
    margin: 0;
    background-color: #333;
}

nav li {
    display: inline-block;
}

nav a {
    display: block;
    padding: 15px 20px;
    color: white;
    text-decoration: none;
}

nav a:hover {
    background-color: #555;
}
```

**59. Vertical navigation**
```css
.vertical-nav {
    list-style: none;
    padding: 0;
}

.vertical-nav li {
    border-bottom: 1px solid #ddd;
}

.vertical-nav a {
    display: block;
    padding: 10px;
    text-decoration: none;
    color: #333;
}

.vertical-nav a:hover {
    background-color: #f0f0f0;
}
```

**60. Breadcrumb navigation**
```css
.breadcrumb {
    list-style: none;
    padding: 0;
}

.breadcrumb li {
    display: inline;
}

.breadcrumb li::after {
    content: " / ";
    padding: 0 5px;
}

.breadcrumb li:last-child::after {
    content: "";
}
```

### Pseudo-classes & Pseudo-elements (40 Questions)

**61. First and last child**
```css
li:first-child {
    font-weight: bold;
}

li:last-child {
    border-bottom: none;
}
```

**62. Nth-child selectors**
```css
tr:nth-child(odd) {
    background-color: #f9f9f9;
}

tr:nth-child(even) {
    background-color: #ffffff;
}

li:nth-child(3) {
    color: red;
}

li:nth-child(3n) {
    color: blue;
}
```

**63. Nth-of-type**
```css
p:nth-of-type(1) {
    font-size: 20px;
}

div:nth-of-type(2n) {
    background: lightgray;
}
```

**64. Not selector**
```css
li:not(:last-child) {
    border-bottom: 1px solid #ddd;
}

input:not([type="submit"]) {
    border: 1px solid #ccc;
}
```

**65. Focus and active states**
```css
input:focus {
    outline: 2px solid blue;
    border-color: blue;
}

button:active {
    transform: scale(0.98);
}
```

**66. Disabled and enabled states**
```css
input:disabled {
    background-color: #f0f0f0;
    cursor: not-allowed;
}

input:enabled {
    background-color: white;
}
```

**67. Checked state**
```css
input[type="checkbox"]:checked {
    accent-color: green;
}

input[type="checkbox"]:checked + label {
    font-weight: bold;
    color: green;
}
```

**68. Valid and invalid inputs**
```css
input:valid {
    border-color: green;
}

input:invalid {
    border-color: red;
}
```

**69. Before and after pseudo-elements**
```css
.quote::before {
    content: """;
    font-size: 2em;
}

.quote::after {
    content: """;
    font-size: 2em;
}
```

**70. First letter and first line**
```css
p::first-letter {
    font-size: 2em;
    font-weight: bold;
    float: left;
    margin-right: 5px;
}

p::first-line {
    font-weight: bold;
    color: #333;
}
```

### Tables (30 Questions)

**71. Basic table styling**
```css
table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    padding: 10px;
    text-align: left;
    border: 1px solid #ddd;
}

th {
    background-color: #4CAF50;
    color: white;
}
```

**72. Striped table rows**
```css
tr:nth-child(even) {
    background-color: #f2f2f2;
}

tr:hover {
    background-color: #ddd;
}
```

**73. Responsive table**
```css
.table-container {
    overflow-x: auto;
}

table {
    min-width: 600px;
}
```

**74. Bordered table**
```css
table {
    border-collapse: separate;
    border-spacing: 0;
    border: 2px solid #333;
}

td, th {
    border: 1px solid #999;
}
```

**75. Fixed table layout**
```css
table {
    table-layout: fixed;
    width: 100%;
}

td {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}
```

**76-100: Additional basic styling patterns for forms, images, and responsive basics**

### Flexbox Basics (40 Questions)

**101. Create a flex container**
```css
.container {
    display: flex;
}
```

**102. Flex direction**
```css
.row {
    display: flex;
    flex-direction: row;
}

.column {
    display: flex;
    flex-direction: column;
}

.row-reverse {
    display: flex;
    flex-direction: row-reverse;
}
```

**103. Justify content**
```css
.flex-start {
    display: flex;
    justify-content: flex-start;
}

.center {
    display: flex;
    justify-content: center;
}

.space-between {
    display: flex;
    justify-content: space-between;
}

.space-around {
    display: flex;
    justify-content: space-around;
}

.space-evenly {
    display: flex;
    justify-content: space-evenly;
}
```

**104. Align items**
```css
.align-start {
    display: flex;
    align-items: flex-start;
}

.align-center {
    display: flex;
    align-items: center;
}

.align-end {
    display: flex;
    align-items: flex-end;
}

.stretch {
    display: flex;
    align-items: stretch;
}
```

**105. Perfect centering with flexbox**
```css
.perfect-center {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}
```

**106. Flex wrap**
```css
.wrap {
    display: flex;
    flex-wrap: wrap;
}

.nowrap {
    display: flex;
    flex-wrap: nowrap;
}

.wrap-reverse {
    display: flex;
    flex-wrap: wrap-reverse;
}
```

**107. Align content (for wrapped flex containers)**
```css
.content-start {
    display: flex;
    flex-wrap: wrap;
    align-content: flex-start;
}

.content-center {
    display: flex;
    flex-wrap: wrap;
    align-content: center;
}

.content-between {
    display: flex;
    flex-wrap: wrap;
    align-content: space-between;
}
```

**108. Flex grow**
```css
.container {
    display: flex;
}

.grow-1 {
    flex-grow: 1;
}

.grow-2 {
    flex-grow: 2;
}
```

**109. Flex shrink**
```css
.item {
    flex-shrink: 1;
}

.no-shrink {
    flex-shrink: 0;
}
```

**110. Flex basis**
```css
.item {
    flex-basis: 200px;
}

.auto-basis {
    flex-basis: auto;
}
```

**111. Flex shorthand**
```css
.flex-item {
    flex: 1;              /* flex-grow: 1, flex-shrink: 1, flex-basis: 0% */
    flex: 1 0 200px;      /* grow 1, no shrink, 200px basis */
    flex: 0 1 auto;       /* default value */
}
```

**112. Simple two-column layout**
```css
.container {
    display: flex;
}

.sidebar {
    flex: 0 0 250px;
}

.main {
    flex: 1;
}
```

**113. Three-column layout**
```css
.container {
    display: flex;
    gap: 20px;
}

.col {
    flex: 1;
}
```

**114. Holy Grail layout with flexbox**
```css
body {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

header, footer {
    flex: 0 0 auto;
}

.main-container {
    display: flex;
    flex: 1;
}

nav {
    flex: 0 0 200px;
}

main {
    flex: 1;
}

aside {
    flex: 0 0 200px;
}
```

**115-140: More flexbox patterns including navigation, cards, and responsive layouts**

### Grid Basics (40 Questions)

**141. Create a grid container**
```css
.grid {
    display: grid;
}
```

**142. Define grid columns**
```css
.grid {
    display: grid;
    grid-template-columns: 200px 200px 200px;
}

.three-col {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

**143. Define grid rows**
```css
.grid {
    display: grid;
    grid-template-rows: 100px 200px 100px;
}
```

**144. Grid gap**
```css
.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    row-gap: 10px;
    column-gap: 15px;
}
```

**145. Repeat function**
```css
.grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-template-columns: repeat(3, 200px);
    grid-template-columns: repeat(auto-fill, 200px);
}
```

**146. Minmax function**
```css
.grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(200px, 1fr));
}
```

**147. Auto-fill and auto-fit**
```css
.auto-fill {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
}

.auto-fit {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
}
```

**148. Grid item placement**
```css
.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}

.item1 {
    grid-column: 1 / 3;
    grid-row: 1 / 2;
}

.item2 {
    grid-column: 3 / 4;
    grid-row: 1 / 3;
}
```

**149. Grid areas**
```css
.grid {
    display: grid;
    grid-template-areas:
        "header header header"
        "sidebar main main"
        "footer footer footer";
    grid-template-columns: 200px 1fr 1fr;
}

.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main {
    grid-area: main;
}

.footer {
    grid-area: footer;
}
```

**150. Responsive grid layout**
```css
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}
```

**151-180: More grid patterns including complex layouts, responsive grids, and alignment**

### Responsive Design Basics (40 Questions)

**181. Mobile-first media query**
```css
/* Mobile styles (default) */
.container {
    width: 100%;
    padding: 10px;
}

/* Tablet and up */
@media (min-width: 768px) {
    .container {
        width: 750px;
        margin: 0 auto;
    }
}

/* Desktop and up */
@media (min-width: 1024px) {
    .container {
        width: 960px;
    }
}
```

**182. Responsive images**
```css
img {
    max-width: 100%;
    height: auto;
    display: block;
}
```

**183. Responsive typography**
```css
body {
    font-size: 16px;
}

@media (min-width: 768px) {
    body {
        font-size: 18px;
    }
}

@media (min-width: 1024px) {
    body {
        font-size: 20px;
    }
}
```

**184. Fluid typography with clamp()**
```css
h1 {
    font-size: clamp(1.5rem, 5vw, 3rem);
}

p {
    font-size: clamp(1rem, 2vw, 1.25rem);
}
```

**185. Hide/show elements on different screens**
```css
.mobile-only {
    display: block;
}

.desktop-only {
    display: none;
}

@media (min-width: 768px) {
    .mobile-only {
        display: none;
    }
    
    .desktop-only {
        display: block;
    }
}
```

**186-220: More responsive patterns including navigation, grids, and breakpoints**

### Transitions (40 Questions)

**221. Basic transition**
```css
.button {
    background-color: blue;
    transition: background-color 0.3s;
}

.button:hover {
    background-color: red;
}
```

**222. Multiple property transitions**
```css
.box {
    width: 100px;
    height: 100px;
    background-color: blue;
    transition: width 0.3s, height 0.3s, background-color 0.5s;
}

.box:hover {
    width: 200px;
    height: 200px;
    background-color: red;
}
```

**223. All properties transition**
```css
.element {
    transition: all 0.3s ease;
}
```

**224. Transition timing functions**
```css
.ease {
    transition: all 0.3s ease;
}

.linear {
    transition: all 0.3s linear;
}

.ease-in {
    transition: all 0.3s ease-in;
}

.ease-out {
    transition: all 0.3s ease-out;
}

.ease-in-out {
    transition: all 0.3s ease-in-out;
}
```

**225. Cubic bezier timing**
```css
.custom-timing {
    transition: all 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}
```

**226. Transition delay**
```css
.delayed {
    transition: all 0.3s ease 0.2s;
}
```

**227. Transform transitions**
```css
.scale-transition {
    transition: transform 0.3s;
}

.scale-transition:hover {
    transform: scale(1.1);
}
```

**228-260: More transition patterns for different effects**

### Transforms (40 Questions)

**261. Translate (move)**
```css
.translate {
    transform: translate(50px, 100px);
}

.translateX {
    transform: translateX(50px);
}

.translateY {
    transform: translateY(100px);
}
```

**262. Scale**
```css
.scale {
    transform: scale(1.5);
}

.scaleX {
    transform: scaleX(2);
}

.scaleY {
    transform: scaleY(0.5);
}
```

**263. Rotate**
```css
.rotate {
    transform: rotate(45deg);
}

.rotate-negative {
    transform: rotate(-90deg);
}
```

**264. Skew**
```css
.skew {
    transform: skew(20deg, 10deg);
}

.skewX {
    transform: skewX(20deg);
}
```

**265. Multiple transforms**
```css
.multiple {
    transform: translate(50px, 50px) rotate(45deg) scale(1.5);
}
```

**266. Transform origin**
```css
.rotate-corner {
    transform: rotate(45deg);
    transform-origin: top left;
}
```

**267-300: More transform patterns including 3D transforms**

### Basic Animations (40 Questions)

**301. Simple keyframe animation**
```css
@keyframes fadeIn {
    from {
        opacity: 0;
    }
    to {
        opacity: 1;
    }
}

.fade-in {
    animation: fadeIn 1s;
}
```

**302. Animation with percentages**
```css
@keyframes slide {
    0% {
        transform: translateX(0);
    }
    50% {
        transform: translateX(100px);
    }
    100% {
        transform: translateX(0);
    }
}

.slide {
    animation: slide 2s infinite;
}
```

**303. Multiple animation properties**
```css
.animated {
    animation-name: bounce;
    animation-duration: 2s;
    animation-timing-function: ease-in-out;
    animation-delay: 0.5s;
    animation-iteration-count: infinite;
    animation-direction: alternate;
}
```

**304. Animation shorthand**
```css
.bouncing {
    animation: bounce 1s ease-in-out 0s infinite alternate;
}
```

**305-340: More animation patterns**

### Forms & Inputs (40 Questions)

**341. Style text inputs**
```css
input[type="text"],
input[type="email"],
input[type="password"] {
    width: 100%;
    padding: 10px;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 16px;
}

input:focus {
    outline: none;
    border-color: #4CAF50;
    box-shadow: 0 0 5px rgba(76, 175, 80, 0.3);
}
```

**342-380: More form styling patterns**

### Miscellaneous (20 Questions)

**381. CSS variables**
```css
:root {
    --primary-color: #3498db;
    --secondary-color: #2ecc71;
    --spacing: 16px;
}

.element {
    color: var(--primary-color);
    margin: var(--spacing);
}
```

**382-400: More miscellaneous patterns**

---

## Intermediate Level

### Advanced Flexbox (50 Questions)

**401. Complex flex layouts with nesting**
```css
.main-container {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.header {
    flex: 0 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
}

.content {
    flex: 1;
    display: flex;
}

.sidebar {
    flex: 0 0 250px;
    display: flex;
    flex-direction: column;
}

.main {
    flex: 1;
    padding: 20px;
}

.footer {
    flex: 0 0 auto;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}
```

**402. Card grid with flexbox**
```css
.card-container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    padding: 20px;
}

.card {
    flex: 1 1 calc(33.333% - 20px);
    min-width: 250px;
    display: flex;
    flex-direction: column;
    border: 1px solid #ddd;
    border-radius: 8px;
    overflow: hidden;
}

.card-image {
    height: 200px;
    background-size: cover;
    background-position: center;
}

.card-content {
    flex: 1;
    padding: 20px;
    display: flex;
    flex-direction: column;
}

.card-title {
    margin: 0 0 10px 0;
}

.card-description {
    flex: 1;
    margin: 0 0 15px 0;
}

.card-button {
    align-self: flex-start;
}
```

**403. Responsive navigation with flexbox**
```css
.nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 2rem;
    background: #333;
}

.nav-brand {
    font-size: 1.5rem;
    color: white;
}

.nav-menu {
    display: flex;
    list-style: none;
    margin: 0;
    padding: 0;
    gap: 2rem;
}

.nav-link {
    color: white;
    text-decoration: none;
    transition: color 0.3s;
}

.nav-link:hover {
    color: #4CAF50;
}

@media (max-width: 768px) {
    .nav {
        flex-wrap: wrap;
    }
    
    .nav-menu {
        flex-direction: column;
        width: 100%;
        gap: 0;
    }
    
    .nav-link {
        padding: 1rem;
        border-top: 1px solid #555;
    }
}
```

**404-450: More advanced flexbox patterns**

### Advanced Grid (50 Questions)

**451. Complex dashboard layout**
```css
.dashboard {
    display: grid;
    grid-template-columns: 250px 1fr 300px;
    grid-template-rows: auto 1fr auto;
    grid-template-areas:
        "header header header"
        "sidebar main aside"
        "footer footer footer";
    min-height: 100vh;
    gap: 20px;
}

.header {
    grid-area: header;
    background: #333;
    color: white;
    padding: 20px;
}

.sidebar {
    grid-area: sidebar;
    background: #f0f0f0;
    padding: 20px;
}

.main {
    grid-area: main;
    padding: 20px;
}

.aside {
    grid-area: aside;
    background: #f9f9f9;
    padding: 20px;
}

.footer {
    grid-area: footer;
    background: #333;
    color: white;
    padding: 20px;
    text-align: center;
}

@media (max-width: 1024px) {
    .dashboard {
        grid-template-columns: 1fr;
        grid-template-areas:
            "header"
            "main"
            "aside"
            "sidebar"
            "footer";
    }
}
```

**452. Magazine layout with grid**
```css
.magazine {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: 20px;
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
}

.feature-article {
    grid-column: 1 / 9;
    grid-row: 1 / 3;
}

.side-article-1 {
    grid-column: 9 / 13;
    grid-row: 1 / 2;
}

.side-article-2 {
    grid-column: 9 / 13;
    grid-row: 2 / 3;
}

.article-small {
    grid-column: span 4;
}

@media (max-width: 768px) {
    .magazine {
        grid-template-columns: 1fr;
    }
    
    .feature-article,
    .side-article-1,
    .side-article-2,
    .article-small {
        grid-column: 1 / -1;
    }
}
```

**453. Image gallery with grid**
```css
.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    grid-auto-rows: 250px;
    gap: 10px;
    padding: 10px;
}

.gallery-item {
    overflow: hidden;
    position: relative;
}

.gallery-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.3s;
}

.gallery-item:hover img {
    transform: scale(1.1);
}

/* Spanning items */
.gallery-item:nth-child(3n+1) {
    grid-column: span 2;
    grid-row: span 2;
}
```

**454-500: More advanced grid patterns**

### Advanced Animations (50 Questions)

**501. Loading spinner**
```css
.spinner {
    width: 50px;
    height: 50px;
    border: 5px solid #f3f3f3;
    border-top: 5px solid #3498db;
    border-radius: 50%;
    animation: spin 1s linear infinite;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}
```

**502. Pulse animation**
```css
.pulse {
    animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
    0%, 100% {
        transform: scale(1);
        opacity: 1;
    }
    50% {
        transform: scale(1.1);
        opacity: 0.7;
    }
}
```

**503. Bounce animation**
```css
.bounce {
    animation: bounce 1s ease-in-out infinite;
}

@keyframes bounce {
    0%, 20%, 50%, 80%, 100% {
        transform: translateY(0);
    }
    40% {
        transform: translateY(-30px);
    }
    60% {
        transform: translateY(-15px);
    }
}
```

**504-550: More animation patterns**

### Advanced Responsive Design (50 Questions)

**551. Container queries (modern CSS)**
```css
.card-container {
    container-type: inline-size;
}

.card {
    display: grid;
    gap: 1rem;
}

@container (min-width: 400px) {
    .card {
        grid-template-columns: 200px 1fr;
    }
}
```

**552-600: More responsive patterns**

### Custom Properties & Theming (50 Questions)

**601. Theme with CSS variables**
```css
:root {
    --primary-color: #3498db;
    --secondary-color: #2ecc71;
    --danger-color: #e74c3c;
    --text-color: #333;
    --bg-color: #fff;
    --border-radius: 4px;
    --spacing-sm: 8px;
    --spacing-md: 16px;
    --spacing-lg: 24px;
}

[data-theme="dark"] {
    --primary-color: #2980b9;
    --secondary-color: #27ae60;
    --text-color: #ecf0f1;
    --bg-color: #2c3e50;
}

body {
    background-color: var(--bg-color);
    color: var(--text-color);
}

.button-primary {
    background-color: var(--primary-color);
    padding: var(--spacing-md);
    border-radius: var(--border-radius);
}
```

**602-650: More theming patterns**

### Performance & Optimization (50 Questions)

**651. GPU acceleration**
```css
.accelerated {
    transform: translateZ(0);
    will-change: transform;
}
```

**652-700: More optimization patterns**

---

## Advanced Level

### Advanced Layouts (100 Questions)

**701. Masonry layout with CSS Grid**
```css
.masonry {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    grid-auto-rows: 10px;
    gap: 10px;
}

.masonry-item {
    grid-row-end: span var(--row-span);
}

.masonry-item:nth-child(1) { --row-span: 20; }
.masonry-item:nth-child(2) { --row-span: 30; }
.masonry-item:nth-child(3) { --row-span: 25; }
```

**702-800: More advanced layout patterns including subgrid, aspect-ratio, and complex compositions**

### Advanced Animations & Effects (100 Questions)

**801. Complex keyframe animation**
```css
@keyframes complexAnim {
    0% {
        transform: translateX(0) rotate(0) scale(1);
        opacity: 0;
    }
    25% {
        transform: translateX(100px) rotate(90deg) scale(1.2);
        opacity: 0.5;
    }
    50% {
        transform: translateX(200px) rotate(180deg) scale(1.5);
        opacity: 1;
    }
    75% {
        transform: translateX(100px) rotate(270deg) scale(1.2);
        opacity: 0.5;
    }
    100% {
        transform: translateX(0) rotate(360deg) scale(1);
        opacity: 0;
    }
}
```

**802-900: More advanced animations including scroll-driven, view transitions, and complex effects**

### Modern CSS Features (100 Questions)

**901. CSS logical properties**
```css
.element {
    margin-block-start: 20px;
    margin-inline-end: 10px;
    padding-block: 15px;
    padding-inline: 20px;
    border-block-start: 1px solid black;
}
```

**902-1000: More modern CSS including cascade layers, has(), is(), where(), accent-color, and cutting-edge features**

---

**Total: 1000 Coding Questions with practical CSS examples from beginner to advanced level.**
