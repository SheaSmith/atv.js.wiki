An image header with buttons is a header that contains a background image, a title and a subtitle and that also has an option to add buttons.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |
| [`accessibilityLabel`](accessibilityLabel) | An accessibility label for this element | No | `null` | N/A |
| [`horizontalAlignment`](#horizontal-alignment) | The alignment of the image | No | `center` | N/A |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| `image` | The image for this header. | **Yes** | [`imageTypeWithInsets`](imageTypeWithInsets) | 1|
| [`title`](title) | The title for this header. | No | N/A | 1|
| [`subtitle`](subtitle) | The subtitle for this header. | No | N/A | 1|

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