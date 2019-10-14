# Grid

Grid cells with fixed `width`/`height`.

| Property | Default Value | Description |
| -------- | ------------- | ----------- |
| `size`   | `(no)`        | Size (in pixel) of grid cell. |
| `color`  | `(no)`        | Color code for grid lines. |
| `opacity`| `1`           | Opacity of the grid line _(0 - 0%, 0.5 - 50%, 1 - 100%, etc)_ |


Use `IGrid` type to define this type of grid:

```typescript
import { IGrid, initializeGrid } from '@sergeyzwezdin/pixelgrid';

const grid = {
    type: 'grid',
    color: '#78909C',
    opacity: 1,
    size: 24
} as IGrid;

initializeGrid([{ grids: [grid] }]);
```

![image](https://user-images.githubusercontent.com/800755/66729556-962ab680-ee65-11e9-9fb8-8c4d3294d689.png)

# Columns (stretch)

Columns grid stretched to 100% width.

| Property | Default Value | Description |
| -------- | ------------- | ----------- |
| `count`  | `(no)`        | Count of columns. |
| `gutter` | `(no)`        | Space between columns in pixels. |
| `margin` | `(no)`        | Left/right margin of grid in pixels. |
| `color`  | `(no)`        | Color code for grid lines. |
| `opacity`| `1`           | Opacity of the grid line _(0 - 0%, 0.5 - 50%, 1 - 100%, etc)_ |

Use `IColumnsStretchGrid` type to define this type of grid:

```typescript
import { IColumnsStretchGrid, initializeGrid } from '@sergeyzwezdin/pixelgrid';

const grid = {
    type: 'columns-stretch',
    color: '#78909C',
    opacity: 1,
    count: 8,
    gutter: 32,
    margin: 48
} as IColumnsStretchGrid;

initializeGrid([{ grids: [grid] }]);
```

![image](https://user-images.githubusercontent.com/800755/66729857-84e2a980-ee67-11e9-85ac-30fc338fcebf.png)
