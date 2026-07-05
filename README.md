# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Links

- Solution URL: [https://www.frontendmentor.io/solutions/recipe-page-built-with-mobilefirst-flexbox-and-semantic-tables-Y202](https://www.frontendmentor.io/solutions/recipe-page-built-with-mobilefirst-flexbox-and-semantic-tables-Y202)
- Live Site URL: [https://kiandavey.github.io/recipe-page/](https://kiandavey.github.io/recipe-page/)

## My process

### Built with

- Semantic HTML5 markup (including data tables and structural lists)
- CSS Custom Properties (Variables)
- Flexbox layouts
- Mobile-first workflow

### What I learned

This project provided excellent practice in separating presentation concerns between mobile views and desktop cards. I learned how to isolate content containers so an image can span completely edge-to-edge on phone viewports while snapping safely into standard card gutters on larger desktop viewports.

I structured a distinct text content wrapper to maintain safe alignment borders without restricting the media block:

```html
<div class="container">
  <img src="./assets/images/image-omelette.jpeg" alt="Omelette with vegetable toppings on a plate">
  <div class="recipe-content">
    <h1>Simple Omelette Recipe</h1>
    <!-- Nested recipe details go here -->
  </div>
</div>
```
```css
body {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

main {
    flex: 1; 
    display: flex;
    flex-direction: column;
    width: 100%;
}
```

## Continued development
In future front-end tasks, I intend to continue practicing adaptive content structures using cleaner container patterns to avoid overlapping layout rules on global parent elements like the body tag. I also want to explore complex custom list styling rules to manage number and marker alignments.

## AI Collaboration
Tools Used: Gemini

Usage Strategy: Assisted in refactoring conflicting flexbox alignment rules across the global viewport structure, clearing nested layout padding blocks to support edge-to-edge mobile graphics, and defining clean CSS variable names.

## Author
Frontend Mentor - @kiandavey