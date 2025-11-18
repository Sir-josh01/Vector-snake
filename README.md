# Snake Game
--Serpent Run is a classic, grid-based arcade game developed using vanilla JavaScript, HTML, and CSS. It offers a nostalgic yet challenging experience where the player controls a growing snake, navigating a bounded arena to consume food and increase score, all while avoiding collisions with the walls and its own tail.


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
- [Acknowledgments](#acknowledgments)

## Overview

-A test of knowledge and trial practical

### The challenge

-Everything was a challenge as this was a trail through a tutorial.
-Understanding and implementing the changes on the window and the snake after collision with each food.

### Screenshot

![](./Screenshots/Screenshot%20(210).png)
![](./Screenshots/Screenshot%20(211).png)
![](./Screenshots/Screenshot%20(212).png)
![](./Screenshots/Screenshot%20(213).png)

### Links

- Solution URL: [@GitHub]( https://github.com/Sir-josh01/rotating-image-gallery.git)
- Live Site URL: [@](https://sir-josh01.github.io/)

## My process
- Structure with HTML, 
- Designs and layout by CSS 
- Handles the functionality and animation   with vanilla Javascript only.

### Built with
- Semantic HTML5 markup
- CSS custom properties
- Javascript for interaction

### What I learned

```html


```css


```

```js
const blockSize = 25;
const rows = 20; 
const cols = 20;
let board;
let context;

// snake Head
let snakeX = blockSize * 5;
let snakeY = blockSize * 5;

let velocityX = 0;
let velocityY = 0;


  context.fillStyle = 'red';
  context.fillRect(foodX, foodY, blockSize, blockSize);

  if (snakeX == foodX && snakeY == foodY) {
    snakeBody.push([foodX, foodY])
    placeFood();
  }

  for (let i = snakeBody.length - 1; i > 0; i--) {
    snakeBody[i] = snakeBody[i - 1];
  }
  if (snakeBody.length){
    snakeBody[0] = [snakeX, snakeY]; 
  }

  context.fillStyle = 'lime'
  snakeX += velocityX * blockSize;
  snakeY += velocityY * blockSize; 
  context.fillRect(snakeX, snakeY, blockSize, blockSize)
  for (let i = 0; i < snakeBody.length; i++) {
    context.fillRect(snakeBody[i][0], snakeBody[i][1], blockSize, blockSize);
  }
```

### Continued development

-Have a start button
-Intergrade different level of difficulty with speed variations
-Stop and exit game button  

### Useful resources

- [Example resource 1](https://www.chatGPT.com) - Acquired some resources from chatGPT.
<!-- - [Example resource 2](https://www.w3school/CSS-animation.com) - An amazing site which helped with giving understanding alittle deeper about the concept of animation. -->


## Author

- Website - [@sir_josh01](https://www.your-site.com)
- Frontend Mentor - [@sir_josh01](https://www.frontendmentor.io/profile/sir_josh01)
- Twitter - [@sir_josh01](https://www.twitter.com/Sir_josh01)
- LinkedIn - [@sir_josh01](https://www.linkedin.com/in/sir-josh01)

