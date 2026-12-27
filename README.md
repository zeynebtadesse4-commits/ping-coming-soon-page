# Frontend Mentor - Ping coming soon page solution

This is my solution to the [Ping coming soon page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/ping-single-column-coming-soon-page-5cadd051fec04111f7b848da). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size
- See hover states for all interactive elements on the page
- Submit their email address using an input field
- Receive an error message when the form is submitted if:
  - The input field is empty. The message says *"Whoops! It looks like you forgot to add your email"*
  - The email address is not formatted correctly. The message says *"Please provide a valid email address"*

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: [Add solution URL here](https://github.com/zeynebtadesse4-commits/ping-coming-soon-page)
- Live Site URL: [Add live site URL here](https://zeynebtadesse4-commits.github.io/ping-coming-soon-page/)

## My process

### Built with

- Semantic HTML5 markup
- [Tailwind CSS](https://tailwindcss.com/) - utility-first CSS framework
- Custom theme colors and font (@theme)
- Flexbox
- Mobile-first workflow
- Vanilla JavaScript - for the form validation
- [Libre Franklin](https://fonts.google.com/specimen/Libre+Franklin) - Google Font

### What I learned

- How to switch a layout from column (mobile) to row (desktop) with flex-col md:flex-row.
- How to turn off the browser's built-in form errors with novalidate, so I can show my own messages.
- How to check an email with a simple pattern and show or hide an error by adding and removing Tailwind classes with JavaScript:

function showError(message) {
  error.textContent = message;
  error.classList.remove("hidden");
  input.classList.add("border-brand-red");
}
- How to make a round hover button with rounded-full transition-colors hover:bg-brand-blue hover:text-white.

### Continued development

- Writing stronger email validation.
- Using Tailwind responsive prefixes (md:, lg:) with more confidence.
- Setting up Tailwind with the CLI or Vite instead of the CDN script.

### Useful resources

- [Tailwind CSS documentation](https://tailwindcss.com/docs) - I searched this whenever I forgot a class name.
- [MDN: Regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions) - It helped me understand the email pattern.

## Author

- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
- GitHub - [@yourusername](https://github.com/zeynebtadesse4-commits)
