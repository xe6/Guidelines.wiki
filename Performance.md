# Performance

_Performance sections can be divided into 3 parts_

- Frontend
- Resource Transport
- Backend

## Transport Part

1. Shrink files
- Minimize HTML, CSS, JS (uglify.js, etc.)
- Minimize & Compress Images (TinyPNG, etc.)

Image extensions:

###### JPG
Photos, Images, things with many colors
_Downside: No Transperancy_

###### PNG
Logos, small images, etc.
_Pros: Smaller, can use transperancy_
_Cons: Lesser color_

#### Minimize Images
- If you want transperancy: use a PNG
- If you want animations: use a GIF
- If you want colourful images: use a JPG
- If you want simple icons, logos, illustrations: use SVG
- Reduce PNG with TinyPNG
- Reduce JPG with JPEG-optimizer
- Try to choose simple illustrations over highly detailed photographs
- Always lower JPEG image quality (30-60%)
- Resize image based on size it will be displayed
- Display different sized images for different backgrounds
- Use CDNs like imigx
- Remove image metadata (verexif.com)

#### Other tips
- Less files
- Lesser JS libraries
- Less trips (requests) ===> Combine all CSS to one, combine all JS to one, etc.

-----

## Critical Render Path
CSS Tips:
- Load style tags in HEAD tag
- Load script tags right before BODY closing tag
- Load only what is needed
- Above the fold loading
- Media attributes
- Less specificity

JS Load Tips:
- Anything that doesn`t affect the DOM or CSS Object Model (all external scripts) load with *ASYNC*
Async loading of the script implies:
*Script will be loaded as a parallel thread without blocking the HTML render*
*Script will be executed once it has been loaded as a main thread (blocking the HTML render while executing)*

- Anything that does affect DOM or CSSOM yet still not necessary, load with *DEFER*
Defer loading of the script implies:
*Script will be loaded as a parallel thread without blocking the HTML render*
*Script will be executed once the HTML is fully rendered (without blocking its parsing)*

### Code Spplitting
> We can use dynamic imports via Webpack (for example in ```create-react-app```);

```javascript
const dynamicImport = (param) => {
  import('./requiredHere/stuff').then((imported) => {
    imported.default.doStuff(param); 
    /* defaullt obj contains necessary imorted thing when
       the target file uses __export default__
    */
  })
}
```
> Dynamic import in example above returns a promise.
> Browser will need to download the required JS code to execute the code in function, which can take some time.
> Once it is loaded, in ```.then()``` callback we can interact with imported code.

###### More info available on this repo > [GitHub - aneagoie/code-splitting-exercise: Exercise for Udemy Course](https://github.com/aneagoie/code-splitting-exercise)

