This type is for an image that allows insets. This generally allows content to be moved around in image backgrounds. It's super unclear how these work, so basically it's a matter of trying to find a magic value that suits your needs.

The inset value appears to be four integers, separated by spaces. For example, `0 0 0 0`. It seems that the first and third values are in the y-axis and the second and last values are for the x-axis.

**Base Type:** [`imageType`](imageType)

# Attributes
| Attribute | Description | Required | Default Value | Type |
| --- | --- | --- | --- | --- |
| `insets` | The general insets to use. | No | `null` | String |
| `insets1080` | The insets to use for 1080p screens. | No | `null` | String |
| `insets720` | The insets to use for 720p screens. | No | `null` | String |