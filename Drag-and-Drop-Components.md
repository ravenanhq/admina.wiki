The Drag and Drop components provide an interactive way to reorder items using a simple drag-and-drop interface. These components enhance user experience by allowing smooth movement of cards and lists.

## Features
- Uses `@hello-pangea/dnd` for drag-and-drop functionality.
- Supports horizontal and vertical dragging for flexible layouts.
- Enables smooth reordering of elements in lists and grids.
- Fully responsive and adaptable to different screen sizes.
- Provides customizable styles and behavior options.

## API

### `<DragAndDropComponent>`
| Prop      | Type      | Default     | Description |
|-----------|----------|-------------|-------------|
| `items`   | `array`  | `[]`        | List of draggable elements. |
| `onDragEnd` | `function` | `() => {}` | Handles drag-and-drop reordering logic. |
| `direction` | `string` | `"vertical"` | Dragging direction (`"vertical"` or `"horizontal"`). |

## Component Types

| Component Type     | Description |
|-------------------|-------------|
| **Draggable Card** | Allows individual cards to be dragged and repositioned within a layout. |
| **Draggable List** | Enables drag-and-drop functionality for list items. |
| **Sortable List**  | Provides a structured way to sort and reorder a list of items. |