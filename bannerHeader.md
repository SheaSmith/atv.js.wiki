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
| `summary` | A summary of the media item. | No | String | 1 |
| [`buttons`](#buttons) | The buttons to display towards the bottom of the header. | No | N/A | 1 |

# Composition
![banner-header-composition](https://user-images.githubusercontent.com/51303984/169633709-a5fc6ee2-9798-4990-abb5-c30ae2c10c35.jpg)

1. Background image.
2. Image (not displayed in this example).
3. Title.
4. Subtitle.
5. The decorator image.
6. The footer.
7. The rating.
8. The media badges.
9. The summary.
10. The buttons.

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

Horizontal alignment only changes the position of the title, subtitle and the image, as shown in the examples below. Additionally, it also changes the position of the decorator image when set to right.

## Left
![image](https://user-images.githubusercontent.com/51303984/169633985-6c8c0060-db9e-4659-904b-9c10cc339bfe.png)

## Center
![image](https://user-images.githubusercontent.com/51303984/169633995-f0d6cb4f-eb77-4614-a33d-91539a369aee.png)

## Right
![image](https://user-images.githubusercontent.com/51303984/169634147-d9ec0cb0-516e-46fb-97e4-0f4903012007.png)

# Permutations
## Everything (including an image)
![image](https://user-images.githubusercontent.com/51303984/169634216-4606e4db-91ce-4594-bd06-2dfac8e48594.png)

It seems no constraints are placed on the image size, so ensure your images are a reasonable height to ensure they don't overlap with other elements. The image also seems to obscure the title and the subtitle.

## No Background
![image](https://user-images.githubusercontent.com/51303984/169634243-8de127c2-dd1c-41aa-87bb-695ec79a9ba7.png)