A simple header is a header consisting of a title, a subtitle and an image.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |
| [`accessibilityLabel`](accessibilityLabel) | An accessibility label for this element | No | `null` | N/A |
| [`horizontalAlignment`](#horizontal-alignment) | The alignment of the image | No | `right` | N/A |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| [`title`](title) | The title for this header. | No | N/A | 1|
| `image` | The image for this header. | No | [`imageType`](imageType) | 1|
| [`subtitle`](subtitle) | The subtitle for this header. | No | N/A | 1|