A `SirTrevor.Editor` accepts the following options:

``` javascript  
{
  baseCSSClass: "sir-trevor",
  defaultType: "Text",
  spinner: {
    className: 'spinner',
    lines: 9, 
    length: 6, 
    width: 2, 
    radius: 5, 
    color: '#000', 
    speed: 1.4, 
    trail: 57, 
    shadow: false
  },
  marker: {
    baseCSSClass: "marker",
    buttonClass: "button",
    addText: "Click to add:",
    dropText: "Drop to place content"
  },
  formatBar: {
    baseCSSClass: "formatting-control"
  },
  blockLimit: 0,
  blockTypeLimits: {},
  uploadUrl: '/attachments',
  baseImageUrl: '/sir-trevor-uploads/'
}
```

Changing the `baseCSSClass` will break **all** the default CSS. Be careful.