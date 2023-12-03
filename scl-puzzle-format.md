# SudokuPad - SCL Puzzle Format

- Document version: 0.1
- Date: 2023-12-03
- SudokuPad API version: 0.449.0

The SudokuPad SCL puzzle format consists of JSON formatted text.

Documentation note:  
Properties marked with [*] are proposals and not yet available in the API.  
Properties marked with [alpa] are experimental and only available on alpa.sudokupad.app.  
Properties marked with [beta] are new and only available on beta.sudokupad.app.  
Properties marked with [new] are new.  

## `id`

Required string property.
Identifies the puzzle.

Example:
```javascript
"id": "5948d1d965535b63182dfd4023150f0a"
```


## `cells`
Required array property. An array of arrays of cell definitions.  
All rows must have the same number of cell (no jagged array).

Each cell will result into an editable cell in SudokuPad.

Example for a 6x6 grid with all empty cells:
```javascript
"cells": [
  [{}, {}, {}, {}, {}, {}],
  [{}, {}, {}, {}, {}, {}],
  [{}, {}, {}, {}, {}, {}],
  [{}, {}, {}, {}, {}, {}],
  [{}, {}, {}, {}, {}, {}],
  [{}, {}, {}, {}, {}, {}]
]
```

#### `cell` definition
A cell can have the following optional properties:

| Name         | Type   |Description   
|--------------|--------|-----------|
| value        | string | Given value for cell
| given        | bool   | The value is a given
| pencilMarks  | array  | Given pencil marks
| centremarks  | array  | Given center marks
| border [*]   | bool   | Show or hide cell borders (default = true)


## `regions`
Optional array property.  
Defines all cell regions. In Sudoku these are known as 'houses'.
Each cell is referenced by its (zero based) row and column.

Full example of a 6x6 Sudoku:
```javascript
{
  "id": "demo-id",
  "cells": [
    [{"given": true, "value": 5}, {}, {}, {}, {"given": true, "value": 6}, {}],
    [{}, {"given": true, "value": 4}, {}, {"given": true, "value": 1}, {}, {"given": true, "value": 3}],
    [{"given": true, "value": 1}, {}, {"given": true, "value": 3}, {}, {"given": true, "value": 4}, {}],
    [{}, {}, {"given": true, "value": 2}, {}, {"given": true, "value": 1}, {}],
    [{}, {"given": true, "value": 1}, {"given": true, "value": 4}, {"given": true, "value": 6}, {}, {"given": true, "value": 5}],
    [{}, {"given": true, "value": 6}, {}, {"given": true, "value": 4}, {}, {}]
  ],
  "regions": [
    [[0, 0], [0, 1], [0, 2], [1, 0], [1, 1], [1, 2]],
    [[0, 3], [0, 4], [0, 5], [1, 3], [1, 4], [1, 5]],
    [[2, 0], [2, 1], [2, 2], [3, 0], [3, 1], [3, 2]],
    [[2, 3], [2, 4], [2, 5], [3, 3], [3, 4], [3, 5]],
    [[4, 0], [4, 1], [4, 2], [5, 0], [5, 1], [5, 2]],
    [[4, 3], [4, 4], [4, 5], [5, 3], [5, 4], [5, 5]]
  ]
}
```

## `underlays` and `overlays`
Optional array property.  
The specification for underlays and overlays are identical. Overlays are visually placed over underlays and lines. The following description will apply to both underlays and overlays.

Note: All positioning numbers are in 'cells-space'. E.g.:
- [0, 0] is top left corner of first cell in first row.
- [1.5, 0.5] is center of first cell in second row.
- `height:0.8` is 80% the height of one cell.

Each underlay/overlay has the following *required* properties:

| Name         | Type   | Description   
|--------------|--------|------------|
| center       | [r, c] | center position of feature
| width        | number | width of feature
| height       | number | height of feature


For underlays/overlays the following optional properties are available:

| Name            | Type   | Description 
|-----------------|--------|------------|
| rounded         | bool   | Circle v.s. rectangle shape
| backgroundColor | string | Color of shape (default = none)
| borderColor     | string | Border color around shape (default = none)
| thickness       | number | Thickness of border (default = 2)
| angle           | number | Clockwise rotation in degrees
| text            | string | Centered text
| fontSize        | number | Text size (60 is ~cellheight)
| textColor       | string | Text color
| stroke-width    | number | Text outline width
| color           | string | Text outline color

Example of XV clue with white background circle:
```javascript
"overlays": [
  {
    "center": [2, 1.5],
    "width": 0.35,
    "height": 0.35,
    "stroke": "#000000",
    "text": "X",
    "fontSize": 14,
    "rounded": true,
    "backgroundColor": "#FFFFFF"
  }
]
```



## `lines`
Optional array property.  

| Name            | Type   | Description 
|-----------------|--------|------------|
| wayPoints       | array  | Coordinate list of line ([r, c]) 
| thickness       | number | Line thickness
| color           | string | Line color

Example of a 3-cell Renban line:
```javascript
"lines": [
  {
    "wayPoints": [[2.5, 0.5], [3.5, 1.5], [3.5, 2.5]],
    "color": "#F067F0",
    "thickness": 12.8
  }
]

```

## `arrows`
Optional array property.  

| Name             | Type   | Description 
|----------------- |--------|------------|
| thickness        | number | Line thickness
| wayPoints        | array  | Coordinate list of line ([r, c]) 
| color            | string | Line color
| headLength       | number | Length of single cutting edge of arrow head
| headAngle [beta] | number | Angle of arrow tip in degrees (default = 90)
| headStyle [beta] | string | 'fill' for solid arrow head (default = 'line')
| headIndent [beta]| number | Indentation of solid arrow head (0.5 is center of tip, default = 0)

Example of a Sudoku sum-arrow with circle:
```javascript
"arrows": [
  {
    "wayPoints": [[3.217, 2.783], [2.5, 3.5], [2.5, 5.5]]
    "thickness": 5, 
    "color": "#a1a1a1",
    "headLength": 0.3,
  }
],
"overlays": [
  {
    "center": [3.5, 2.5],
    "width": 0.83,
    "height": 0.83
    "rounded": true,
    "backgroundColor": "#FFFFFF",
    "borderColor": "#a1a1a1",
    "borderSize": 5,
  }
],
```


## `cages`
Optional array property.  

| Name            | Type   | Description 
|-----------------|--------|------------|
| cells           | array  | List of cells ([row, col])
| value           | string | Killercage value text in top-left cell (default = none)
| unique          | bool   | All cells in cage must have unique values (default = false)
| fontC           | string | Color of value text
| outlineC        | string | Color of cage outline
| hidden          | bool   | Hide cage (used for metadata and board bounds)

Example of a 4-cell 'L' shaped killercage with value 18:
```javascript
"cages": [
  {
    "cells": [[1, 1], [2, 1], [3, 1], [3, 2]],
    "value": 18,
    "unique": true
  }
]
```


## `grids` [*]
Optional array property.  

When any grid area is defined then cells outside grid areas will have no cell borders.

| Name            | Type   | Description 
|-----------------|--------|------------|
| bounds          | array  | top-left and bottom-right cell of grid area (default = all cells)
| unique          | bool   | Row and columns must have unique values (default = true)
| cellBorder      | bool   | Show or hide cell borders in grid area (default = true)

Full example of a 4x4 Sudoku, centered inside 6x6 cell grid:
```javascript
{
  "id": "demo-id",
  "cells": [
    [{}, {}, {}, {}, {}, {}],
    [{}, {"given": true, "value": 2}, {}, {}, {}, {}],
    [{}, {}, {"given": true, "value": 1}, {}, {"given": true, "value": 2}, {}],
    [{}, {}, {}, {"given": true, "value": 3}, {}, {}],
    [{}, {}, {}, {}, {"given": true, "value": 4}, {}],
    [{}, {}, {}, {}, {}, {}]
  ],
  "grids": [
    {
      "bounds": [[1, 1], [4, 4]],
      "unique": true
    }
  ],
  "regions": [
    [[1, 1], [1, 2], [2, 1], [2, 2]],
    [[1, 3], [1, 4], [2, 3], [2, 4]],
    [[3, 1], [3, 2], [4, 1], [4, 2]],
    [[3, 3], [3, 4], [4, 3], [4, 4]]
  ]
}
```

Example of hiding all cell borders:
```javascript
"grids": [
  {
    "cellBorder": false
  }
]
```

## Metadata
### Title and Author

TBD

### Rules Text

TBD

### Solution

TBD

## Fog and Fog Lights

TBD

## Examples

Full example of a Gattai Sudoku with two overlapping 4x4 grids with solution check and custom message [*]:
```javascript
{
  "id": "5e2ed9e85d31c30eae0870c15fb82c10",
  "cells": [
    [{"given": true, "value": 2}, {}, {}, {}, {}, {}],
    [{}, {"given": true, "value": 1}, {}, {"given": true, "value": 2}, {}, {}],
    [{}, {}, {"given": true, "value": 3}, {}, {"given": true, "value": 4}, {}],
    [{}, {}, {}, {}, {}, {}],
    [{}, {}, {"given": true, "value": 4}, {}, {"given": true, "value": 1}, {}],
    [{}, {}, {}, {}, {}, {}]
  ],
  "grids": [
    {
      "bounds": [[0, 0], [3, 3]],
      "unique": true
    },
    {
      "bounds": [[2, 2], [5, 5]],
      "unique": true
    }
  ],
  "regions": [
    [[0, 0], [0, 1], [1, 0], [1, 1]],
    [[0, 2], [0, 3], [1, 2], [1, 3]],
    [[2, 0], [2, 1], [3, 0], [3, 1]],
    [[2, 2], [2, 3], [3, 2], [3, 3]],
    [[2, 4], [2, 5], [3, 4], [3, 5]],
    [[4, 2], [4, 3], [5, 2], [5, 3]],
    [[4, 4], [4, 5], [5, 4], [5, 5]]
  ],
  "metadata": {
    "title": "Gattai Snack",
    "author": "Mark Tekfan",
    "solution": "2413??3142??423142132431??4213??1324",
    "rules": "Normal 4x4 Gattai Sudoku rules apply.",
    "msgcorrect": "Congratulations! Hope you enjoyed this Gattai flavoured snack"
  }
}
```