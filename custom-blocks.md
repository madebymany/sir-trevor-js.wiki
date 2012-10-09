### Creating your own Blocks

A Block in it's simplest form is made up of some HTML markup, a function that tells it how to render from the JSON data (`loadData`) and a function that tells it how to get serialised into JSON (`toData`).  

A BlockType is defined as follows:

``` javascript
SirTrevor.Blocks.Example = SirTrevor.Block.extend({ 
  // Variables to be modfified
  
  className: 'new-block', // String; CSS class given to block
  title: 'New Block', // String; title displayed 
  limit: 0, // Integer; default block limit per editor instance
  editorHTML: '<div></div>', // String or Function; for HTML to be rendered inside the block
  dropzoneHTML: '<div class="dropzone"></div>', // String; HTML for the dropzone  
  toolbarEnabled: true, // Boolean; show this block in the new Blocks toolbar
  dropEnabled: false, // Boolean; Enable drop capabilities for this block

  loadData: function(data) {},
  toData: function(){},
  onDrop: function(transferData){},
  onContentPasted: function(ev){},
  
  onBlockRender: function(){},
  beforeBlockRender: function(){},
  
  toMarkdown: function(markdown){ return markdown; },
  toHTML: function(html){ return html; },
  
});
```
    
#### The loadData function

By default we don't provide a `loadData` method for each Block Type, this is because each block will have different requirements for how to transform the JSON data into the block to be edited. 

`loadData` has `this` bound to the block being rendered and *not* the BlockType. It gets passed `data` which is the JSON block data representation. 

An example `loadData` function is as follows:

``` javascript
loadData: function(data) {
  this.$$('input').val(data.cite); // See 'Elements' below for more on this.$$()
}
```

Remember, loadData is fired if data exists on the block when re-rendering. 

#### The toData function

`toData` is designed to take the block and all of it's inputs and save the blocks state as JSON on a data attribute on the block. By default the `toData` function will work with a variety of inputs, content editable blocks and selects. However, the `toData` function as it stands may not meet your block requirements, so it may be necessary to override this function.  

#### Saving / Retrieving data on the Block

We provide some helper methods for saving and retrieving data on the Block. 

`setData(data)` will save the data provided onto the block and update the data reference on the block
`getData()` will return you an object containing the current state of data on the block
`to_json()` will give you the blocks data and type, formatted for saving to JSON

#### Elements

When we render a block, we set quite a few element shorthands.  

``` javascript
$el       // Refers to whole block
el        // $el[0]
$editor    // The inner editor portion of the block, where your editorHTML is wrapped up
$dropzone // The dropzone HTML
``` 
    
Also, we set shorthands for a selecting elements

``` javascript
$('selector')       // equivalent to $el.find('selector')
$$('selector')      // equivalent to $editor.find('selector')
```    
