The image type is the standard type for most images used across the Apple TV SDK. It allows the fetching of remote images, and in same cases local images from the provided [resources](resources).

**Base Type:** [`imageURLType`](imageURLType)

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| `required` | Whether the image must be loaded from a remote server. In some cases, when this is set to false, then the image will not load unless it is a resource or cached. Therefore it is recommended to set this to `true` whenever you are loading a remote image. | No | `false` | Boolean |
| `src1080` | The image to use on 1080p screens. | No | `null` | URI |
| `src720` | The image to use on 720p screens. | No | `null` | URI |
| `src` | This seems to function the same as providing a URI content, providing an image for all screen sizes. | No | `null` | URI |
| [`id`](id) | The ID of this tag | No | `null` | N/A |
| [`accessibilityLabel`](accessibilityLabel) | An accessibility label for this element | No | `null` | N/A |