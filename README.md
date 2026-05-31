# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Frontend Mentor - Product preview card component solution](#frontend-mentor---product-preview-card-component-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Useful resources](#useful-resources)
  - [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![Product preview card screenshot](./design/mobile-design.jpg)
![Product preview card screenshot](./design/desktop-design.jpg)

### Links

- Solution URL: [Add your Frontend Mentor solution URL here](https://your-solution-url.com)
- Live Site URL: [Add your live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<picture>`, `<h1>`, `<button>`)
- CSS Flexbox for layout
- CSS `gap` for consistent spacing
- Responsive image swapping with the `<picture>` element
- Self-hosted fonts via `@font-face` (Montserrat & Fraunces)
- Modern CSS nesting inside the media query
- `@media (hover: hover)` to apply the hover state only on devices that support it
- Mobile-first workflow

### What I learned

A few techniques from this build I want to remember:

**Swapping the image based on screen size with `<picture>`** instead of one fixed image. The browser loads the desktop image once the viewport is wide enough:

```html
<picture>
  <source srcset="./images/image-product-desktop.jpg" media="(width >= 768px)" />
  <img src="./images/image-product-mobile.jpg" alt="gabrielle chanel perfume product" />
</picture>
```

**Only applying hover styles where hover actually exists**, so touch devices don't get a "stuck" hover state:

```css
@media (hover: hover) {
  .card__btn:hover {
    background-color: hsl(158, 42%, 18%);
    cursor: pointer;
  }
}
```

### Useful resources

- [MDN Web Docs](https://developer.mozilla.org) - Reference for the `<picture>` element and media queries.

## Author

- Frontend Mentor - [@dev-rome](https://www.frontendmentor.io/profile/dev-rome)
- X - [@rome-dev](https://x.com/rome_dev)
- Linkedin - [Jerome-Haynes](https://www.linkedin.com/in/jerome-haynes/)
