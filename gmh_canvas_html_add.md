Allows you to add a snippet of HTML to your project, position is relative to your game's canvas.

### Syntax
> gmh_canvas_html_add(x,y,html);

Arguments:
1. x - The x position you wish to place the object
2. y - The y position you wish to place the object
3. html - The snippet of HTML you wish to insert (In quotes)

Returns: Real

### Description
Creates a new html element and positions it accordingly. The function returns an integer as an id that must be used in all other functions to access the particular html element.

### Example
> _id = gmh_canvas_html_add(100, 100, '<input type="text" name="txtExample" value="My Value">');

This will create a new HTML textbox at 100, 100 and the store its ID in the _id variable, you can then use this ID with other GMH functions to manipulate it later.