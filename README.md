# Frontend Mentor - NFT preview card component solution

This is a solution to the [NFT preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

<img src="./design/screenshot.png" height="444px">

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

The active state for the nft image was something I don't commonly deal with. Making sure the eye icon and background color matched the example was a nice exercise in relative and absolute positioning as well as smooth transitions. This challenge doesn't contain any different css rules for tablet or web widths, as the design of the card stays the same and requires no additional adjustments.

```css
.card-img {
  position: relative;
  border-radius: 8px;
  overflow: hidden;

  img {
    width: 302px;
    display: block;
  }

  .card-img-overlay {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: rgb(0 255 248 / 0.5);   /* --cyan-400 at 50% */
    opacity: 0;
    transition: opacity 150ms ease;

    img {
      width: 44px;
    }
  }

  &:hover .card-img-overlay {
    opacity: 1;
    cursor: pointer;
  }
}
```