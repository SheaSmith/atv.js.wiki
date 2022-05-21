An image header is a header that contains a background image, a title and a subtitle.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |
| [`accessibilityLabel`](accessibilityLabel) | An accessibility label for this element | No | `null` | N/A |
| [`horizontalAlignment`](#horizontal-alignment) | The alignment of the titles. | No | `center` | N/A |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| `image` | The image for this header. | **Yes** | [`imageTypeWithInsets`](imageTypeWithInsets) | 1 |
| [`title`](title) | The title for this header. | No | N/A | 1|
| [`subtitle`](subtitle) | The subtitle for this header. | No | N/A | 1|
| [`buttons`](#buttons) | The buttons to display towards the bottom of the header. | No | N/A | 1 |

# Buttons
The buttons element represents a group of action buttons specific to this banner.

## Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| [`actionButton`](#action-button) | A button, generally containing some sort of action relevant to the media item. | **Yes** | N/A | 3 |

## Action Button
An action button is a button that contains an action specific to the media item. Please see the composition image above for what it looks like.

### Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`onSelect`](onSelect) | The JS callback for when the select button on the remote is pressed while this item is focused. | No | `null` | N/A |
| [`onPlay`](onPlay) | The JS callback for when the play button on the remote is pressed while this item is focused. | No | `null` | N/A |
| [`onHoldSelect`](onHoldSelect) | The JS callback for when the select button on the remote is held down while this item is focused. | No | `null` | N/A |
| [`id`](id) | The ID of this tag | **Yes** | `null` | N/A |
| [`accessibilityLabel`](accessibilityLabel) | An accessibility label for this element | No | `null` | N/A |

### Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| [`title`](title) | The title for this button. | No | N/A | 1 |

# Horizontal Alignment
Horizontal alignment has three possible variables:
* left
* center
* right

Horizontal alignment only changes the position of the titles, as shown in the examples below:

## Left
![image](https://user-images.githubusercontent.com/51303984/169636612-ec3b76a8-fd25-468e-a14c-a5839f39477f.png)

## Center
![image](https://user-images.githubusercontent.com/51303984/169636625-0ba2a977-b7af-41a3-9802-96f7d5935702.png)

## Right
![image](https://user-images.githubusercontent.com/51303984/169636645-62195d92-4b6c-43a7-933d-bed2accd979b.png)