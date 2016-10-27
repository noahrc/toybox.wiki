## The Problem

There are many blog tools that make it easy to edit long form content, but out of the box, they aren't great for pages with many different content types. HTML and CSS frameworks make it easier to build custom User Interfaces, but most require familiarity with editing HTML and add extra bloat to your CSS and JavaScript. Toybox is a component library and build system that makes it easy to compose and edit complex layouts out of structured data. 

## Benefits

### Separation of concerns

Toybox components keep HTML separate from your content and logic separate from HTML. By storing the content of your pages in YAML or JSON format, non-developers can easily edit or add content without breaking the underlying structure. 

### Pluggable

Use only the components you need. Build components out of other components.

### Themeable

Almost all toybox styles can be overridden with your own values. Create custom themes without adding CSS bloat. 

### Enforceable

Toybox block components have schema files to ensure that only valid data can be passed to them. Prevent errors in your structured data.

### Designer friendly

Toybox contains several Sass mixins, functions and helper classes to aid with good design principles. 
- The Baseunit function creates consistent spacing for line-heights, margin or padding. Use the same underlying grid for spacing that your designers use. 
- The Typescale component creates a system for consistent font sizes and line heights
- The Breakpoint scale provides customizable breakpoints for media queries
- The Layout component lets you build the number of grid columns you need that can change at custom breakpoints. You aren't stuck with just a 12 or 16 column grid.

### Client or server

Render your components on the server the front-end, or both. 

## Component types

### Core
Core components are mostly Sass mixins and functions that provide the basics needed for other Toybox components.

### Blocks
Blocks contain HTML in the logic-less Mustache format and (optionally) JavaScript CSS in Sass format and 

### JS
JS components contain only JavaScript.

### Sass
Sass components contain only CSS in Sass format.

## Import from npm, bundle with Webpack

Toybox components are available as separate components on npm so you can import what you need and easily share your own components with the world. Toybox is meant to be bundled with the powerful webpack module bundler. Optimize your assets by creating separate bundles for different sections or pages. 
