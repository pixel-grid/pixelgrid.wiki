- [Grid](#grid)
- [Columns (stretch)](#columns-stretch)
- [Columns (center)](#columns-center)
- [Columns (left)](#columns-left)
- [Columns (right)](#columns-right)
- [Rows (stretch)](#rows-stretch)
- [Rows (center)](#rows-center)
- [Rows (top)](#rows-top)
- [Rows (bottom)](#rows-bottom)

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

![image](https://user-images.githubusercontent.com/800755/66798280-e7e74580-ef26-11e9-91c9-5031301def04.png)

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
    gutter: 16,
    margin: 16
} as IColumnsStretchGrid;

initializeGrid([{ grids: [grid] }]);
```

![image](https://user-images.githubusercontent.com/800755/66798452-722fa980-ef27-11e9-965e-3ec1f2759720.png)

# Columns (center)

Centered columns grid.

| Property | Default Value | Description |
| -------- | ------------- | ----------- |
| `count`  | `(no)`        | Count of columns. |
| `gutter` | `(no)`        | Space between columns in pixels. |
| `width`  | `(no)`        | Coulmn width in pixels. |
| `color`  | `(no)`        | Color code for grid lines. |
| `opacity`| `1`           | Opacity of the grid line _(0 - 0%, 0.5 - 50%, 1 - 100%, etc)_ |

Use `IColumnsCenterGrid` type to define this type of grid:

```typescript
import { IColumnsCenterGrid, initializeGrid } from '@sergeyzwezdin/pixelgrid';

const grid = {
    type: 'columns-center',
    color: '#78909C',
    opacity: 1,
    count: 8,
    gutter: 32,
    width: 64
} as IColumnsCenterGrid;

initializeGrid([{ grids: [grid] }]);
```

![image](https://user-images.githubusercontent.com/800755/66798564-d94d5e00-ef27-11e9-9878-e1e09d826d70.png)

# Columns (left)

Columns grid aligned to the left.

| Property | Default Value | Description |
| -------- | ------------- | ----------- |
| `count`  | `auto`        | Count of columns. If not defined, the grid will fulfill all available space. |
| `gutter` | `(no)`        | Space between columns in pixels. |
| `offset` | `(no)`        | Offset of grid from the left in pixels. |
| `width`  | `(no)`        | Coulmn width in pixels. |
| `color`  | `(no)`        | Color code for grid lines. |
| `opacity`| `1`           | Opacity of the grid line _(0 - 0%, 0.5 - 50%, 1 - 100%, etc)_ |

Use `IColumnsLeftGrid` type to define this type of grid:

```typescript
import { IColumnsLeftGrid, initializeGrid } from '@sergeyzwezdin/pixelgrid';

const grid = {
    type: 'columns-left',
    color: '#78909C',
    opacity: 1,
    count: 8,
    gutter: 32,
    offset: 16,
    width: 64
} as IColumnsLeftGrid;

initializeGrid([{ grids: [grid] }]);
```

![image](https://user-images.githubusercontent.com/800755/66798624-1154a100-ef28-11e9-90a5-09b29993855f.png)

# Columns (right)

Columns grid aligned to the right.

| Property | Default Value | Description |
| -------- | ------------- | ----------- |
| `count`  | `auto`        | Count of columns. If not defined, the grid will fulfill all available space. |
| `gutter` | `(no)`        | Space between columns in pixels. |
| `offset` | `(no)`        | Offset of grid from the right in pixels. |
| `width`  | `(no)`        | Coulmn width in pixels. |
| `color`  | `(no)`        | Color code for grid lines. |
| `opacity`| `1`           | Opacity of the grid line _(0 - 0%, 0.5 - 50%, 1 - 100%, etc)_ |

Use `IColumnsRightGrid` type to define this type of grid:

```typescript
import { IColumnsRightGrid, initializeGrid } from '@sergeyzwezdin/pixelgrid';

const grid = {
    type: 'columns-right',
    color: '#78909C',
    opacity: 1,
    count: 8,
    gutter: 32,
    offset: 16,
    width: 64
} as IColumnsRightGrid;

initializeGrid([{ grids: [grid] }]);
```

![image](https://user-images.githubusercontent.com/800755/66798691-4bbe3e00-ef28-11e9-8fdb-0545d690f6a8.png)

# Rows (stretch)

Rows grid stretched to 100% height.

| Property | Default Value | Description |
| -------- | ------------- | ----------- |
| `count`  | `(no)`        | Count of rows. |
| `gutter` | `(no)`        | Space between rows in pixels. |
| `margin` | `(no)`        | Top/bottom margin of grid in pixels. |
| `color`  | `(no)`        | Color code for grid lines. |
| `opacity`| `1`           | Opacity of the grid line _(0 - 0%, 0.5 - 50%, 1 - 100%, etc)_ |

Use `IRowsStretchGrid` type to define this type of grid:

```typescript
import { IRowsStretchGrid, initializeGrid } from '@sergeyzwezdin/pixelgrid';

const grid = {
    type: 'rows-stretch',
    color: '#78909C',
    opacity: 1,
    count: 8,
    gutter: 32,
    margin: 16
} as IRowsStretchGrid;

initializeGrid([{ grids: [grid] }]);
```

![image](https://user-images.githubusercontent.com/800755/66798775-86c07180-ef28-11e9-9b9a-c60fa1b867e3.png)

# Rows (center)

Centered rows grid.

| Property | Default Value | Description |
| -------- | ------------- | ----------- |
| `count`  | `(no)`        | Count of rows. |
| `gutter` | `(no)`        | Space between rows in pixels. |
| `height` | `(no)`        | Row height in pixels. |
| `color`  | `(no)`        | Color code for grid lines. |
| `opacity`| `1`           | Opacity of the grid line _(0 - 0%, 0.5 - 50%, 1 - 100%, etc)_ |

Use `IRowsCenterGrid` type to define this type of grid:

```typescript
import { IRowsCenterGrid, initializeGrid } from '@sergeyzwezdin/pixelgrid';

const grid = {
    type: 'rows-center',
    color: '#78909C',
    opacity: 1,
    count: 8,
    gutter: 16,
    height: 32
} as IRowsCenterGrid;

initializeGrid([{ grids: [grid] }]);
```

![image](https://user-images.githubusercontent.com/800755/66798928-d4d57500-ef28-11e9-9608-be0eeaa5f581.png)

# Rows (top)

Rows grid aligned to the top.

| Property | Default Value | Description |
| -------- | ------------- | ----------- |
| `count`  | `auto`        | Count of rows. If not defined, the grid will fulfill all available space. |
| `gutter` | `(no)`        | Space between rows in pixels. |
| `offset` | `(no)`        | Offset of grid from the top in pixels. |
| `height` | `(no)`        | Row height in pixels. |
| `color`  | `(no)`        | Color code for grid lines. |
| `opacity`| `1`           | Opacity of the grid line _(0 - 0%, 0.5 - 50%, 1 - 100%, etc)_ |

Use `IRowsTopGrid` type to define this type of grid:

```typescript
import { IRowsTopGrid, initializeGrid } from '@sergeyzwezdin/pixelgrid';

const grid = {
    type: 'rows-top',
    color: '#78909C',
    opacity: 1,
    count: 8,
    gutter: 16,
    offset: 16,
    height: 32
} as IRowsTopGrid;

initializeGrid([{ grids: [grid] }]);
```

![image](https://user-images.githubusercontent.com/800755/66799039-06e6d700-ef29-11e9-8297-972ca110e759.png)

# Rows (bottom)

Rows grid aligned to the bottom.

| Property | Default Value | Description |
| -------- | ------------- | ----------- |
| `count`  | `auto`        | Count of rows. If not defined, the grid will fulfill all available space. |
| `gutter` | `(no)`        | Space between rows in pixels. |
| `offset` | `(no)`        | Offset of grid from the bottom in pixels. |
| `height` | `(no)`        | Row height in pixels. |
| `color`  | `(no)`        | Color code for grid lines. |
| `opacity`| `1`           | Opacity of the grid line _(0 - 0%, 0.5 - 50%, 1 - 100%, etc)_ |

Use `IRowsBottomGrid` type to define this type of grid:

```typescript
import { IRowsBottomGrid, initializeGrid } from '@sergeyzwezdin/pixelgrid';

const grid = {
    type: 'rows-bottom',
    color: '#78909C',
    opacity: 1,
    count: 8,
    gutter: 16,
    offset: 16,
    height: 32
} as IRowsBottomGrid;

initializeGrid([{ grids: [grid] }]);
```

![image](https://user-images.githubusercontent.com/800755/66799097-35fd4880-ef29-11e9-9fc9-9934f37933ef.png)
