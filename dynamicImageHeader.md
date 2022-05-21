An dynamic image header is similar to an image header, except that it can optionally take content from a shelf, from any poster. More information about how to set the dynamic image is provided in the [`posterType`](posterType) documentation.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |
| [`accessibilityLabel`](accessibilityLabel) | An accessibility label for this element | No | `null` | N/A |
| [`horizontalAlignment`](#horizontal-alignment) | Theoretically the alignment of the titles, but in practice it does nothing. | No | `center` | N/A |
| `uberImageSourceId` | The ID of the shelf that contains the images that will modify the header. | No | `null` | String |
| `gradientVerticalOffset` | The amount the gradient should be offset from the bottom of the header. | No | `0` | String, but in practice it should be an number |
| `uberImageCrossfadeDuration` | The amount of time the crossfade animation should take in seconds. Please note that this crossfade animation does not apply to any title images that are set. | No | <0.5 seconds | String, but in practice it should be an number |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| `image` | The default image for this header. | **Yes** | [`imageTypeWithInsets`](imageTypeWithInsets) | 1 |
| [`title`](title) | The default title for this header. | No | N/A | 1|
| [`subtitle`](subtitle) | The default subtitle for this header. | No | N/A | 1|

# Horizontal Alignment
Horizontal alignment has three possible variables:
* left
* center
* right

Horizontal alignment does not change any visual display of the header.