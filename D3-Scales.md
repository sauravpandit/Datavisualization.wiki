D3 js provide many convenient function for scale. It has normal linear scale, logarithmic scale and many other type of scale. 
**[D3-scale](https://github.com/d3/d3/blob/master/API.md#scales-d3-scale)**
**can be thought of as function which map domain to range**. Here domain is the values we want to map and range refers to screen pixel. D3 use coordinate equation to map domain to range.
D3 use SVG graphics. The coordinate system used by D3 is different from the one we use as our graph paper.
In D3 coordinate (0,0) starts from top-left corner where our paper graph start at bottom-left. It is clear that scale work in reverse from graph paper's scale. D3 use method **domain()** to map the value of scale.
Now, scale is mathematical concept, in order to render scale on screen we have to use pixel. D3 has method called **range()** for mapping data in screen. In short scale is for providing a convenient option to create scale we want and range is there map scale data in screen. Now we look into code for better understanding.

`d3.scaleLinear.domain([15,90]).range([250,0])`

The above code is mapping domain value starting from 15 to 90, to a range 250 to 0. 
We have mapped 15 domain value to 250 pixel value and 90 domain value to 0 pixel value. This mapping is totally reverse of what we know as our paper graph. As we have told before that D3 coordinate start from top-left corner and Y axis grow downward. Using the above code we are creating Y axis and to provide same look and feel of our paper graph we are mapping highest domain value to lowest range value. We will get a function as return from the above code.       

 