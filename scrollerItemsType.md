Scroller items is a collection that allows for an unlimited list of different modules to be added to a scroller.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| [`shelf`](shelf) | A shelf is a horizontally scrollable list of items. | No | N/A | Unlimited |
| [`adornedShelf`](adornedShelf) | Similar to a shelf, but allows for some decoration to be added (e.g. a background image) | No | N/A | Unlimited |
| [`grid`](grid) | A grid of elements. | No | N/A | Unlimited |
| [`pagedGrid`](pagedGrid) | A grid of elements with paging. | No | N/A | Unlimited |
| [`showcase`](showcase) | Large format posters that scroll horizontally. | No | N/A | Unlimited |
| [`superShowcase`](superShowcase) | Ultra-large format posters that scroll horizontally. | No | N/A | Unlimited |
| `collectionDivider` | A divider that allows parts of the shelf to be broken up. | No | [`dividerType`](dividerType) | Unlimited |
| [`itemDetail`](itemDetail) | An element that shows details about a particular media item, along with specific actions. | No | N/A | Unlimited |
| [`itemDetailWithImageHeader`](itemDetailWithImageHeader) | Similar to an item detail, except with the addition of an image header. | No | N/A | Unlimited |
| [`textDetail`](textDetail) | An element that allows column based text information. | No | N/A | Unlimited |