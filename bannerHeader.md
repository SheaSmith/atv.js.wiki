A banner header is intended for a specific media item, allowing photos, badges, ratings and buttons to be displayed.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |
| [`accessibilityLabel`](accessibilityLabel) | An accessibility label for this element | No | `null` | N/A |
| [`horizontalAlignment`](#horizontal-alignment) | The alignment of the title | No | `left` | N/A |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| `backgroundImage` | The background image for this header. | No | [`imageTypeWithInsets`](imageTypeWithInsets) | 1 |
| `image` | The image for this header. | No | [`imageType`](imageType) | 1 |
| [`title`](title) | The title for this header. | No | N/A | 1 |
| [`subtitle`](subtitle) | The subtitle for this header. | No | N/A | 1 |
| `decoratorImage` | An additional image that can be displayed. | No | [`imageType`](imageType) | 1 |
| `footer` | A footer that displays towards the bottom of the banner. | No | String | 1 |
| [`rating`](rating) | The content rating for this particular media item. | No | N/A | 1 |
| [`mediaBadges`](mediaBadges) | The media badges for this item. | No | N/A | 1 |
| `footer` | A summary of the media item. | No | String | 1 |
| [`buttons`](#buttons) | The buttons to display towards the bottom of the header. | No | N/A | 1 |

# Composition
