A simple header is a header consisting of a title, a subtitle and an image.

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| [`id`](id) | The ID of this tag | No | `null` | N/A |
| [`accessibilityLabel`](accessibilityLabel) | An accessibility label for this element | No | `null` | N/A |
| [`horizontalAlignment`](#horizontal-alignment) | The alignment of the image | No | `right` if text present, `center` otherwise. | N/A |

# Child Elements
| Element | Description | Required | Type | Max Occurrences |
| --- | --- | --- | --- | --- |
| [`title`](title) | The title for this header. | No | N/A | 1|
| `image` | The image for this header. | No | [`imageType`](imageType) | 1|
| [`subtitle`](subtitle) | The subtitle for this header. | No | N/A | 1|

# Horizontal Alignment
Horizontal alignment has three possible variables:
* left
* center
* right

Horizontal alignment only changes the position of the image, as shown in the examples below:

## Left
![image](https://user-images.githubusercontent.com/51303984/169254761-400b3aa7-31a8-4956-8b14-1c99c1cc0a8e.png)
```xml
<simpleHeader horizontalAlignment="left">
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
    <image src="https://samples-appletv.shea.nz/img/720.png" required="true" />
</simpleHeader>
```

## Center
In this example, the image overlaps the subtitle and the image and the title together and centred. Therefore, in this scenario it is recommended to only use the image, not the text and subtitle.
![image](https://user-images.githubusercontent.com/51303984/169254842-a54a0f7e-6083-44ac-a143-07ea0c4157ac.png)
```xml
<simpleHeader horizontalAlignment="center">
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
    <image src="https://samples-appletv.shea.nz/img/720.png" required="true" />
</simpleHeader>
```

## Right
![right](https://user-images.githubusercontent.com/51303984/169254239-dd9d66a1-56c5-4724-88fa-60124d46268d.png)
```xml
<simpleHeader horizontalAlignment="right">
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
    <image src="https://samples-appletv.shea.nz/img/720.png" required="true" />
</simpleHeader>
```

# Possible Permutations
For reference, here is a visual guide to some of the possible permutations of this layout.

## Title & Subtitle Only
![image](https://user-images.githubusercontent.com/51303984/169256411-ec44489b-a152-406f-81d6-8b5b2ad89f54.png)
```xml
<simpleHeader>
    <title>Title</title>
    <subtitle>Subtitle</subtitle>
</simpleHeader>
```

## Title Only
![image](https://user-images.githubusercontent.com/51303984/169256491-9d9a4763-dc2f-4617-b5ca-9983be3004c4.png)
```xml
<simpleHeader>
    <title>Title</title>
</simpleHeader>
```

## Subtitle Only
![image](https://user-images.githubusercontent.com/51303984/169256569-7cb002d4-09da-4f40-a43f-191a36fc15ed.png)
```xml
<simpleHeader>
    <subtitle>Subtitle</subtitle>
</simpleHeader>
```

## Image Only
![image](https://user-images.githubusercontent.com/51303984/169256676-63486b43-93fe-4ab9-a69e-eb91e3126312.png)
```xml
<simpleHeader>
    <image src="https://samples-appletv.shea.nz/img/720.png" required="true" />
</simpleHeader>
```
