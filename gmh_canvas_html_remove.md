Destroys the html element, do this when you are finished using an element.

### Syntax
> gmh_canvas_html_remove(id);

Arguments:
* id - The ID of the object to destroy

Returns: N/A

### Description
Destroys a HTML element.

### Example
> gmh_canvas_html_remove(_id);

When you create an element with gmh_canvas_html_add() it will return an ID, you can use this ID in this function to destroy that element. In this instance it will destroy the element whose ID matches the integer stored in _id.