## The Problem

There are many blog tools out there that make it easy to edit long form content, but out of the box, they aren't great for building pages with lots different content types. HTML and CSS frameworks make it easier to build custom User Interfaces, but most require comfort editing HTML. Toybox is a component library and build system that makes it easy to compose and edit complex layouts out of structured data. 

## Benefits

### Separation of concerns

Toybox components keep HTML, CSS and JavaScript completely separate from your content. By storing the content of your pages in YAML or JSON format, non-developers can easily edit or add content without breaking the underlying structure. 

### Pluggable

Use only the components you need. Build components out of other components.

### Themable

Almost all toybox styles can be overridden with your own values. Create custom themes without adding CSS bloat. 

### Designer friendly

Toybox contains several Sass mixins, functions and helper classes to aid with good design principles. 
- The Baseunit function creates consistent spacing for line-heights, margin or padding. Use the same underlying grid for spacing that your designers use. 
- The Typescale component creates a system for consistent font sizes and line heights
- The Breakpoint scale provides customizable breakpoints for media queries
- The Layout component lets you build the number of grid columns you need that can change at custom breakpoints. You aren't stuck with just a 12 or 16 column grid.

### Component types

