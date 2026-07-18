# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)



## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Desktop view](./assets/images/Desktopview.PNG)

![](./assets/images/Hoverstate.PNG)
![](./assets/images/Mobile%20view.PNG)
![](./assets/images/mobile%20view%20active.PNG)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox


### What I learned

This is  revision on HTML CSS CSS flexbox, using global CSS properties, 
To see how you can add code snippets, see below:

```html
 <main>
          <div class="intro-text">
            <p>Learning</p>
          </div>
          <div class="date">
            <p class="date-text">Published 21 Dec 2023</p>
          </div>

          <div class="heading">
            <h2>HTML & CSS foundations</h2>
          </div>

          <div class="page-paragraph">
            <p>
              These languages are the backbone of every <br />
              website, defining structure, content, and <br />
              presentation.
            </p>
          </div>

          <div class="prof-image">
            <img src="./assets/images/image-avatar.webp" alt="Hooper" />
            <p>Greg Hooper</p>
          </div>
        </main>
```
```css
.container{
   width: 100%;
   height: 100vh;
   display: flex;
   justify-content: center;
   align-items: center;
}

.container .card-container main{
display: flex;
flex-direction: column;
gap: 20px;
font-family: figtree;


}
.container .card-container main .intro-text{
   width: 30%;
   background-color: var(--card-background);

}

.container .card-container main .intro-text p{
   text-align: center;
   color: black;
   background-color: var(--bg-color);
   font-size: 16px;
   font-weight: 900;
   border-radius: 5px;
   padding-block: 5px;
}

.container .card-container main .date{
   font-size: 16px;
   color: var(--gray-second);
   font-weight: bold;
   display: flex;
   flex-direction: column;

}



```


### Continued development

In subsequent challenges, I will move forward to using CSS grid and tailwind css. This one is just a refresher. 



