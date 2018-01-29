# Welcome to the _Launch_ wiki!

This wiki will outline the project _Launch_, a Chrome Extension.

## Table of Contents

### About

### Backgrounds


***


## About

_Launch_ is an extension designed to replace the New Tab Page of Google Chrome. It is based off _Momentum_, another New Tab alternative. Launch, however, is made specifically for students of Sir John A. Macdonald Public School in Waterloo. _Launch_ was created by Matthews Ma and Rohan Shetty, students of the school, who wanted an easy way to access helpful online resources and school information, as well as having a simple page that looks great. This is where _Launch_ comes in. In this wiki, the coding behind this helpful tool will be described in detail.

***

![Screenshot_1](https://image.ibb.co/cbHOjG/Screenshot_2018_01_22_at_5_34_51_PM.png)


***

## Backgrounds

The backgrounds in _Launch_ are from both Creative Commons as well as the developer's own photos (the images may be changed or removed later). Relaxing yet vibrant images are used, calming the user. The high-definition wallpaper used in the project is randomized, giving the user a different experience with every Launch. Examples of backgrounds can be found using the extension.

### Coding

The randomizing of the backgrounds is done using simple CSS and JavaScript. The CSS is outlined as follows:

`html {background-image: none;}` _(Makes the background image nothing for now to be set later)_

Mostly, the code runs in JavaScript.

`function background() {`
  
  `var backgroundImages = [`
    `"/backgrounds/background_01.jpeg",`
    `"/backgrounds/background_02.jpeg",`
    `"/backgrounds/background_03.jpeg",`
    `"/backgrounds/background_04.jpeg",`
    `"/backgrounds/background_05.jpeg",`
    `"/backgrounds/background_06.jpeg",`
    `"/backgrounds/background_07.jpeg"`
    `];`
    
  `var random = Math.floor(Math.random() * backgroundImages.length);`
  
  `image = "url(" + backgroundImages[random] + ")";`
  `document.body.style.backgroundImage = image;`
`}`

Backgrounds are in a local file titled _backgrounds_. They are in numerical order, and put into a list. Following this, the function picks a random item from the list and makes it the background of the body, successfully completing the randomizer.

### Future Steps

Some future ideas for the background:

* Add more backgrounds
* Adjust the load effect so the image will always load with the page content instead of after