A shelf is a horizontally scrollable list of elements.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | **Yes** | `null` | N/A |
| [`columnCount`](columnCount) | The number of columns that should be shown on the screen at any one time. | No | 7 | Positive Integer |
| `center` | Whether the items in the shelf should be centred or not. | No | `true` | Boolean |
| [`onItemFocused`](onItemFocused) | The JS callback for when any item in this shelf is focused | No | `null` | N/A |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| `sections` | The separate parts of this shelf that actually contain the content | Yes | [`shelfSectionsType`](shelfSectionsType) | Unlimited |
| [`stash`](stash) | A tag that can contain any valid XML, e.g. for metadata. | No | N/A | Unlimited |