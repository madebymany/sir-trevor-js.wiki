## Flow

### Loading data:

- Parse JSON
- Create new blocks from the JSON representation
- `render` each new block
- Call the `loadData` function on each block
- Call the `onBlockRender` method after render

### Submission of form

For each block within each `SirTrevor.Editor` instance:

- Run validation (calls default or overwritten `validate` function)
- If the validation passes, run the `toData` function (default or overwritten). `toData` will save the state of the block onto itself. 

Once all blocks have run through this sequence the complete JSON state is serialised onto the instances `$el`.  
