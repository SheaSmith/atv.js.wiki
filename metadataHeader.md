A metadata header is a header which displays some basic information about a particular media item.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |
| [`accessibilityLabel`](accessibilityLabel) | An accessibility label for this element | No | `null` | N/A |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| [`title`](title) | The title for this header. | **Yes** | N/A | 1 |
| [`subtitle`](subtitle) | The subtitle for this header. | No | N/A | 1 |
| `image` | The image for this header. | No | [`imageType`](imageType) | 1 |
| [`rating`](rating) | The content rating for this particular media item. | No | N/A | 1 |

# Permutations
## Title, Image, Subtitle & Rating
![image](https://user-images.githubusercontent.com/51303984/169511225-2cd7441c-5c63-4055-8162-e5acef0ba3e4.png)

## Title, Image & Subtitle
![image](https://user-images.githubusercontent.com/51303984/169511282-b954e866-879a-4cf3-9fe7-8239a46271e1.png)

## Title, Image & Rating
![image](https://user-images.githubusercontent.com/51303984/169511690-10f7ea2b-5856-411d-b830-694c142d0b69.png)

## Title & Subtitle
![image](https://user-images.githubusercontent.com/51303984/169511346-d7cdab3d-955e-4417-8439-e0f7b0f198b6.png)

## Title & Image
![image](https://user-images.githubusercontent.com/51303984/169511405-78663ca7-227a-4ad2-83ea-754c33a0b01a.png)

## Title & Rating
![image](https://user-images.githubusercontent.com/51303984/169511507-cce72a95-3875-4ecd-8e91-a98113c54ba1.png)

## Title
![image](https://user-images.githubusercontent.com/51303984/169511594-33a553cd-3569-43fc-a168-b3888d07f993.png)