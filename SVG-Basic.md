SVG is XML like language which helps us to create graphics in web. It was long time the specification was available but browser support was not much available. It helps us to draw line and curve to create image using code and also to modify existing image.

[SVG Tutorial by Mozila](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial)

SVG came about in 1999 after several competing formats had been submitted to the W3C and failed to be fully ratified. While the specification has been around for quite a while, browser adoption has been fairly slow, and so there is not a lot of SVG content being used on the web right now (as of 2009). Even the implementations that are available often are not as fast as competing technologies like [HTML5 Canvas](https://developer.mozilla.org/en-US/HTML/Canvas) or Adobe Flash as a full application interface. SVG does offer benefits over both implementations, some of which include having a [DOM interface](https://developer.mozilla.org/en-US/docs/Web/API) available for it, and not requiring third-party extensions. Whether or not to use it often depends on your specific use case 

SVG provides elements for circles, rectangles, and simple and complex curves. A simple SVG document consists of nothing more than the [\<svg\>](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/svg) root element and several basic shapes that build a graphic together. In addition there is the [\<g\>](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/g) element, which is used to group several basic shapes together.

## A Simple Example

`<svg version="1.1"`
     `baseProfile="full"`
     `width="300" height="200"`
     `xmlns="http://www.w3.org/2000/svg">`

  `<rect width="100%" height="100%" fill="red" />`

  `<circle cx="150" cy="100" r="80" fill="green" />`

  `<text x="150" y="125" font-size="60" text-anchor="middle" fill="white">SVG</text>`

`</svg>`

### Rendering Process
The basic structure of SVG is that it will start with a basic root element \<svg\> with baseprofile, xmlnamespace and version of SVG. We normally avoid setting doctype for SVG instead we use attribute to define which SVG specification code should follow.

# The grid
SVG use CSS like coordinate system to calculate position. The top left corner consider as point of origin, we go along to right side as x increase and go down as y increase.

# What are "pixels"?
In the most basic case one pixel in an SVG document maps to one pixel on the output device (a.k.a. the screen) but we can change this default behavior and that is why we call it Scalable. The following line of code will create a SVG canvas of 100x100px

`<svg width="100" height="100">`

Let us change the example a little bit

`<svg width="200" height="200" viewBox="0 0 100 100">`

In the above example we have used an attribute viewBox. This will add the special behavior to our SVG canvas.
The whole SVG canvas here is 200px by 200px in size. However, the viewBox attribute defines the portion of that canvas to display. These 200x200 pixels display an area that starts at user unit (0,0) and spans 100x100 user units to the right and to the bottom. This effectively zooms in on the 100x100 unit area and enlarges the image to double size.