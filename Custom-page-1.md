# Description:
Creating a Circular Progress bar using an inline svg and gsap drawSVG plugin

## HTML:

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 90 90" class="circular-progress">
  <circle cx="45" cy="45" r="45" class="circular-progress__progress-background" />
  <circle cx="45" cy="45" r="45" class="js-progress circular-progress__progress" />
</svg>
```

## CSS:

```scss
.circular-progress {
  transform: rotate(-90deg);
  overflow: visible;
  width: 24px;
  height: 24px;
  border-radius: 50%;
}

.circular-progress__progress-background {
  fill: none;
  stroke-width: 16;
  stroke: #DADADA;
}

.circular-progress__progress {
  fill: none;
  stroke: #81B44C;
  stroke-width: 16;
  /* Setting initial 0 progress */
  stroke-dasharray: 0px, 999999px;
}
```

## JS:
```js
gsap.fromTo('.js-progress', {
    drawSVG: '0%',
  }, {
    drawSVG: '100%',
    duration: 10,
    ease: 'none',
  });  
```

### Codepen demo : https://codepen.io/herambnaria/pen/eYMZOOK

