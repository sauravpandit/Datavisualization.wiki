D3 use basic javascript like selector to select element from DOM.
We can make use original javascript DOM selector methods like getElementById, getElementByName and document.queryselector() method to get element from DOM. D3 also has it's native method for selecting DOM element.
It is possible to use library like jquery for selecting DOM element with more complex expression. 

[d3-selection](https://github.com/d3/d3/blob/master/API.md#selections-d3-selection)

The benefit of using d3 selector is that is gives us a D3 object, which we can use later in our code to change the document's behavior.

D3 selection accept [W3 standard selection string](https://www.w3.org/TR/selectors-api/). I will not go in details of selection method here. We can always find them in d3 reference document.
D3 selection return an array of selected element(DOM Node) wrapped with D3 object. It has mostly two types of selector, one is select() and  another is selectall(). First one return the only first matched dom node and former returns list of matched dom node. If we look from operation perspective then we will found two types of node available. The selec/selectall method select element by traversing the DOM object on the other hand subselection methods like selections.* worked on selected elements.

D3 selection is subclass of array. It provides you basic array methods with D3's own method.

Only selectAll has special behavior regarding grouping; select preserves the existing grouping. The select method differs because there is exactly one element in the new selection for each element in the old selection. Thus, select also propagates data from parent to child, whereas selectAll does not (hence the need for a data-join)!
The **append** and **insert** methods are wrappers on top of select, so they also preserve grouping and propagate data

Perhaps surprisingly, data is not a property of the selection, but a property of its elements. This means that when you bind data to a selection, the data is stored in the DOM rather than in the selection: data is assigned to the __data__ property of each element. If an element lacks this property, the associated datum is undefined. Data is therefore persistent while selections can be considered transient: you can reselect elements from the DOM and they will retain whatever data was previously bound to them. 

## D3 Chain Syntax 
D3 support chaining like jquery. 

`d3.select('.navbar').style('background-color','#757c81')`

[How Selections Work](https://bost.ocks.org/mike/selection/)
 
[D3 select basic](https://bost.ocks.org/mike/d3/workshop/#2)