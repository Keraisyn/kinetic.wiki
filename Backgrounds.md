# Backgrounds

The backgrounds in _Kinetic_ are from both Creative Commons as well as the developer's own photos (the images may be changed or removed later). Relaxing yet vibrant images are used, calming the user. The high-definition wallpaper used in the project is randomized, giving the user a different experience with every Launch. Examples of backgrounds can be found using the extension.

## Code

The randomizing of the backgrounds is done using simple CSS and JavaScript. The CSS is outlined as follows:

`html {background-image: none;}` _(Makes the background image nothing for now to be set later)_

Mostly, the code runs in JavaScript.
```
function background() {
  
  var backgroundImages = [
    "/backgrounds/background_01.jpeg",
    "/backgrounds/background_02.jpeg",
    "/backgrounds/background_03.jpeg",
    "/backgrounds/background_04.jpeg",
    "/backgrounds/background_05.jpeg",
    "/backgrounds/background_06.jpeg",
    "/backgrounds/background_07.jpeg"
    ];`
    
  var random = Math.floor(Math.random() * backgroundImages.length);
  
  image = "url(" + backgroundImages[random] + ")";
  document.body.style.backgroundImage = image;
}
```
Backgrounds are in a local folder titled _backgrounds_. They are in numerical order, and put into a list. Following this, the function picks a random item from the list and makes it the background of the body, successfully completing the randomizer.