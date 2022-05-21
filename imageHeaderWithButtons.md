An image header with buttons is a header that contains a background image, a title and a subtitle and that also has an option to add buttons.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |
| [`accessibilityLabel`](accessibilityLabel) | An accessibility label for this element | No | `null` | N/A |
| [`horizontalAlignment`](#horizontal-alignment) | The alignment of the titles. | No | `center` | N/A |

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
![image](https://user-images.githubusercontent.com/51303984/169637102-33c4d642-5e1c-497d-9d0c-221b95cb95e2.png)

## Center
![image](https://user-images.githubusercontent.com/51303984/169637111-70373700-3455-42af-8f67-1f765b2e23f9.png)

## Right
![image](https://user-images.githubusercontent.com/51303984/169637123-276d333d-0643-485f-9c16-d1fed392ecc9.png)